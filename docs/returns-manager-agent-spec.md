# Turn Returns Manager into a real agent

Returns Manager (RM, SYM6.1, Dev DRI Harsh) works today as a photo grader. A seller or operator opens a phone link, takes 2 to 8 photos, and one vision call grades four checks: identity, completeness, condition and disposition. Rules then roll the checks into a return label. A human can override any check, open an evidence record or export a CSV. The code runs end to end and 257 offline tests pass. RM is not yet an agent, though. It has no `metadata.py`, no agent class, no chat, no evals, no posture entry and no fixture generator, and it reads no Amazon returns data at all. Before any new feature, it has to stop breaking three platform data rules. It reads `bronze_catalog` directly, including one query with no org filter. It sends unredacted photos that can show buyer names and addresses to OpenAI and Anthropic models. It seeds demo rows from the agent repo. The seller value sits after grading. Amazon now auto-reimburses most return cases. What a seller cannot get anywhere else is unit-level proof, tied to an order and LPN, of what actually came back, compared against Amazon's disposition and handed to Recovery Manager, which owns every return claim type. This spec covers four things: hardening first, then a claims-ready evidence record keyed to Amazon returns rows, then the agent harness, then returns-data reads. Each phase has a gate. Nine rulings are needed, and no accuracy number may be claimed until test A-01 runs.

**How to read this spec.** "Verified" means read in code on `origin/dev` (sydon-ai, tip `e181f6cee`) or dashboard `origin/main`, both as of 2026-11-09. "Claimed" means a ticket or data-team document says so and nobody re-ran it. **No live DB query was run.** RLS policies, grants, triggers and owners on `agents.rm_*` are known only from data-team documents. Amazon policy numbers come from an official forum post, SP-API docs or third-party blogs, and each one is marked. Treat any number not marked official as unverified until someone checks it in Seller Central.

## Unverified items to clear first

| Item | What we know | Why it is unverified |
|---|---|---|
| Customer-return manual claim window | **45 to 105 days** after refund, per Amazon's own forum announcement ([News_Amazon](https://sellercentral.amazon.com/seller-forums/discussions/t/d0fc997e-de50-4100-9803-76b7993b66df)). **60 to 120 days** per [eComEngine](https://www.ecomengine.com/blog/fba-reimbursement-policy). | The two figures conflict. Use 45 to 105 (the official post) as the default, keep it in config, and confirm it in Seller Central. |
| Reimbursement valuation | Manufacturing cost for lost or damaged items from 2025-03-31 (other sources say 2025-03-10). Customer-return claims are valued on the refund given ([eComEngine](https://www.ecomengine.com/blog/fba-reimbursement-policy); [G200213130, snippet only](https://sellercentral.amazon.com/gp/help/external/G200213130)). | The help page did not render. |
| FBM 4-day refund rule, SAFE-T 30-day window | Effective 2026-01-26 and 2026-02-16 ([EcomCrew](https://www.ecomcrew.com/amazon-fbm-refund-policy-update-2026/); [eStoreFactory](https://www.estorefactory.com/amazon-update/amazon-safe-t-claim-window-30-days-2026/)) | Trade press only |
| Returns processing fee thresholds and rates | Category thresholds disagree (Consumer Electronics is 7.7%, 8.4% or 11.2% depending on the source) ([SellerMagnet](https://blog.sellermagnet.com/post/amazon-returns-processing-fee-2026/en); [Sellerboard](https://blog.sellerboard.com/2026/08/25/what-an-amazon-return-actually-costs-you-return-processing-fee-refund-admin-and-the-unit-you-never-get-back/)) | Third party only |
| Disposition meanings (SELLABLE, CUSTOMER_DAMAGED, CARRIER_DAMAGED, DEFECTIVE) | Third-party definitions ([Sellercloud](https://help.sellercloud.com/omnichannel-ecommerce/fba-returns-and-reimbursments/)). Recovery's code mapping is marked UNVERIFIED until RCV-101 (`recovery_manager/tickets/2026-Q4-S10/RCV-109-detect-returns.md:10-20`) | Amazon glossary not retrieved |
| Amazon condition scale (5 tiers) | A code comment says it is "not independently re-verified" (`agents/returns_manager/inference.py:162-163`). This is OQ-RM-006. | Not checked against SP-API enums |
| PII retention limit | 30 days after **delivery**, but another version of the page says **shipment** ([SP-API data retention](https://developer-docs.amazon.com/sp-api/docs/protecting-amazon-api-applications-data-encryption-and-recovery)) | The two doc versions differ |
| `agents.rm_*` RLS, guard triggers, grants | RLS is on for the 4 tables. The 082 guard triggers and one index were not carried over in the cutover (REQ-024, REQ-020). | No live catalog query |
| Prod env (`RM_GRADING_VIA_NEXUS`, `RM_LINK_TOKEN*`, `RM_CAPTURE_SESSION_SECRET`, `REDIS_URL`) | Unknown | No Coolify access |
| RM-05 "real gpt-4.1 call on 3 ASINs", RM-07/08 "live-tested" | Claimed in `agents/returns_manager/TICKETSTATUS.md` | Not re-run. The live-model test and 13 RLS tests were skipped in the 2026-11-09 run. |

## 1. What exists today: the grading loop works end to end, but the agent around it does not exist

### Backend (verified in code)

The router mounts at `/api/v1/returns-manager` inside the main FastAPI service. It is unauthenticated by design on the link side (`services/query_service.py:373-377`). The dashboard side uses PropelAuth org match.

| Step | State | Evidence |
|---|---|---|
| Capture session + QR link | Real. A stateful `rm_capture_session` plus an HS256 JWT. 600s to connect, 30 min session. | `services/routers/returns_manager/tenancy.py:187-298`, `deps.py:100-118` |
| Tenancy of the link | **Single tenant.** The org comes from env `RM_LINK_TOKEN_ORGANIZATION_ID` (default label "Demo Organization"). Minting a link for any other org returns 404. The code has a TODO for an `rm_link_token` table. | `tenancy.py:14-51, 162-184` |
| Photo upload | Real. Goes through the server to MinIO `sydon-user-documents` (a bucket shared with Listing Builder) under `returns-manager/{org}/{client}/{uuid}.jpg`. JPEG/PNG only, 15 MB max, up to 8 photos. The content type is trusted and the bytes are not sniffed. | `capture_routes.py:106-153`, `deps.py:58-88` |
| Create capture | Real. Inserts `status='pending'`. **The SKU is stored but never passed to grading.** | `capture_routes.py:252-337`, `agent.py:24-38` |
| Grading dispatch | Runs in-process through BackgroundTasks. The Nexus path is coded but off and not bound in the bridge config. Stuck pending rows heal only when someone loads the dashboard (there is no cron). | `grading_queue.py:44-84`, `core/a2a/event-map.yaml:8436-8473`, `dashboard_routes.py:172-197` |
| Inference | One strict-JSON call through the LiteLLM proxy. Model chain: gpt-4.1, gpt-4o, gpt-4.1-mini, claude-sonnet-4-6, gpt-4o-mini, with a 45s timeout per model (worst case 225s). Returned-unit photos are inlined as base64. Reference images are passed as Amazon CDN URLs. | `inference.py:194-268, 588-804` |
| Consistency rules | Deterministic downgrades: `New` with defects becomes uncertain, resell with a failed check becomes needs_manual_review, and so on. Label codes are only transcribed by the model and matched by code. A match can downgrade a verdict but never upgrade one. | `inference.py:936-1103` |
| Completeness | **No parts-list source.** Expected items come from the title, bullets and description. | `reference_data.py:94-105` |
| Return label | `genuine_return / wrong_item / missing_parts / damaged / uncertain`. `claim_worthy` is true only for wrong_item and missing_parts. Damaged waits on OQ-RM-015. | `return_status.py:24-90` |
| Overrides | Append-only rows with a reason. They change the verdict only. **There is no field to correct the grade or the action.** Overrides are not tied to a grading version, so an old override can mask a re-grade. | `override_routes.py:62-199`, `sql.py:301-352` |
| Evidence + CSV | The evidence payload holds the hash, label, checks and overrides. **The CSV has no return_status, claim_worthy, hash, overrides or evidence.** | `evidence_routes.py:42-133`, `sql.py:372-395` |
| Fail open | No images, no proxy, or every model failing gives `status='error'` with no check rows. The capture itself is kept. | `inference.py:1120-1166`, `agent.py:141-146` |
| Tests | 257 pass and 14 are skipped (live model, 13 RLS). The router tests match SQL as strings and never run real SQL. | `sql.py:12-16`. Run on 2026-11-09. |

### Database (code verified; live state claimed)

The code reads and writes `agents.rm_capture`, `agents.rm_capture_session`, `agents.rm_check_result` and `agents.rm_override` (`sql.py:27-389`). Every migration in the repo (081, 082, 086, 087, 088, 090, 092) still creates `public.rm_*`. The schema cutover on 10-13 moved the tables outside these migrations. Data-team documents say RLS is on for all four `agents.rm_*` tables. They also say the **082 org-match guard triggers were not carried over**, and that the old guard function reads the retired `public.rm_capture`, so restoring it as it was "would refuse every new return" (REQ-024 FEEDBACK.md:5, status `needs_info`). `agents.rm_capture_session` also lost its index (REQ-020:75). `test_rls_cross_org.py` applies the `public` migrations to a fresh database, so even when it runs it proves the old design, not the live tables. About 88 check rows exist (planner estimate, REQ-024 B5).

### Frontend (verified on dashboard `origin/main`)

Two surfaces are merged. The first is the phone capture flow at `/capture/[token]`: guided shots, SKU search, a decision screen with a one-tap override per check, and an evidence record that can be shared by its link-token URL. The second is the console at `/agent/returns-manager`: KPIs, filters, list, CSV, capture detail with override and re-grade, Start on Phone/QR, and an agreement panel that shows counts and never percentages. Both have component tests. The page has been **hidden from the menu since 2026-10-17** and comes back in the same PR as Recovery Manager (`src/constants/agentSolutions.ts:259-279`). Demo fixtures load only in non-production builds and carry a "Demo data" pill. The Amazon-connect screen says "It reads your returns so each one can be graded and dispositioned." (`src/constants/amazonConnection.ts:56`). **That copy is false.** No returns ingestion exists.

### Tickets and plan

There are 40 RM tickets: 24 done and 16 drafted. Every open ticket was migrated on 2026-10-25 with no DRI approval, no tests and no sprint (`sydon-program/sprints/tickets/returns_manager/`). Story RM-801 (capture, decide, override, evidence) is in sprint Q4S7 for Harsh. RM-04/07/08 wait only on a recorded iPhone and Android pass. RM-12 (seed) waits on the user's OK because it writes to prod. Chat (RM-15 to RM-17) waits on Murali's OQ-RM-011/012/013 rulings, pending since 2026-09-21. Eval (RM-18 to RM-22) waits on chat and on rulings OQ-RM-002/003. A-01 (RM-23) and A-05 (RM-24) have **no named owner**. RM-26 (SP-API registration) has not started. The milestone date DEC-02 is open, and Harsh decides it.

## 2. What sellers need: grading is one step in a money loop that RM shares with Recovery

### Seller needs from the Amazon returns domain

An FBA return goes through refund, receipt at the fulfillment center, a disposition code, and then automatic or manual reimbursement. Amazon says "almost all warehouse lost/damaged and customer returns cases will now be proactively reimbursed" from January 2025 ([News_Amazon](https://sellercentral.amazon.com/seller-forums/discussions/t/d0fc997e-de50-4100-9803-76b7993b66df)). The work left for the seller is therefore **reconciliation and dispute**, not blind filing. The FBA returns report carries `order-id`, `fnsku`, `detailed-disposition`, `reason`, `license-plate-number` and `customer-comments`, and updates daily ([SP-API FBA reports](https://developer-docs.amazon/sp-api/docs/report-type-values-fba)). The same official page says these reports need only the Amazon Fulfillment role and are not restricted. FBM returns reports need the **restricted** Direct to Consumer Shipping role and cover only 60 days per report ([SP-API returns reports](https://developer-docs.amazon/sp-api/docs/report-type-values-returns)). The sharpest seller pain is wrong or swapped items and units Amazon marked CUSTOMER_DAMAGED, which is generally not reimbursable. A wrong-item return is a separate path for a claim ([Seller Forums](https://sellercentral.amazon.com/seller-forums/discussions/t/588390408669ce78defa82c839402b2c); [SellerBites](https://sellerbites.com/wrong-fba-returns-are-increasing-is-this-a-scam-or-mere-sloppiness)). Sellers attach photos of the label, packing slip, LPN sticker and product to wrong-item cases. That is exactly what RM's capture produces. Existing tools are recovery services such as GETIDA, which takes about 25% of recoveries ([RevenueGeeks](https://revenuegeeks.com/getida-pricing/)). None of the tools reviewed combines unit-level photo inspection with Amazon's disposition and the claim clock.

### Gaps against today

| Seller need | RM today | Gap | Owner |
|---|---|---|---|
| Know which returns came back and what Amazon said | Nothing. The operator types an ASIN. | No order id or LPN key on a capture, and no read of `FBACustomerReturns` | **RM** (P1, P3) |
| Proof of a wrong item, missing parts or an empty box | Photos, verdicts, hash, overrides | Not keyed to an order or LPN. The CSV is not claims-ready. Grade and action cannot be corrected. | **RM** (P1) |
| Flag when the seller's grade disagrees with Amazon's disposition | None | Needs a mapping from RM verdicts to Amazon's disposition vocabulary, plus a read of `detailed_disposition` | **RM** flags it. **Recovery** decides whether to claim (needs a ruling) |
| Claim window clock and filing | None | Recovery owns `return_not_returned` and `return_damaged_by_amazon` | **Recovery** (ruled 11-06) |
| Disposition lever with money attached (resell, Grade and Resell, liquidate, remove) | A recommended action label with no money | No COGS, fees or used price. Amazon's Grade and Resell program details are unverified ([SPS Commerce](https://www.spscommerce.com/community/articles/fba-grade-and-resell-program)) | RM recommends. Who owns the money and the stock write-back is **not defined** (needs a ruling) |
| Return rate and fee exposure by ASIN | None | PI owns `return_rate`. AG has return-reason and fee tools. | **PI / AG**. Out of RM scope. |
| FBM refund deadline and SAFE-T evidence | None | Needs the restricted role (RM-26). SAFE-T is "Recovery's, later" per the registry. | **Recovery** later. RM supplies evidence. |
| Missing parts checked against a real parts list | Catalog text only | No parts-list source (OQ-RM-007) | RM, through a data ask |

### Scope boundaries (registry is canon)

| Agent | Owns | Does not own | Source |
|---|---|---|---|
| **Returns Manager** (SYM6.1) | Per-unit physical grade (identity, completeness, condition), disposition recommendation, return label, `claim_worthy` as **evidence**, operator overrides, custody hop 11 "Returned to site" | Filing or valuing claims, return rate, ingesting data | `sydon-design/core/registry/agent-registry.md:191`; `core/contracts/HANDOVER.md:60-62` |
| **Recovery Manager** (SYM6.2) | All 8 claim types, including `return_not_returned` and `return_damaged_by_amazon`, read from Cube returns and settlement data. The seller approves and a Commerce Engineer files. | Grading returned units ("mismatch is grading/Returns Manager territory") | `agent-registry.md:192`; `recovery_manager/docs/context/06-decisions.md:58`; `02-product.md:27-44` |
| **Receiving** (SYM4.3) | Supplier deliveries against PO lines | "Returned units (Returns Manager)" | `receiving_manager/tickets/RECV-100-v1-epic.md:59-63` |
| **Prep & Pack** (SYM4.4) | Outbound prep evidence. A separate agent. Returns ship first (ruled). | Returns grading | `returns-manager-6hr-build-brief.md:37`; `background/README.md:36` |
| **Profit Intelligence** (SYM8.1) | `return_rate`, refund money, payout tie-out. Reads "owed" from Recovery. | Unit grading | `profit_intelligence/TICKETSTATUS.md:146-154`; `agent-registry.md:210` |
| IO, OM, RI, AG, BM | Already read the customer-returns stream for forecasts, order scores, review checks, health and A-to-z | Grading | `inventory_oracle/demand_forecast/forecasting.py:4922-4944`; `account_guardian/action_binding.py:98-144` |

RM and Recovery go live together (RCV-122, `recovery_manager/EXECUTION-PLAN.md:51, 92`). The registry lists RM as **In Build**, while RCV-122 calls it "Live (hidden)". The registry wins.

## 3. Data rules end to end: RM follows its own rules but breaks three platform rules

Labels: **P** = platform rule, **R** = RM ruling (fixed), **N** = needs a ruling.

| # | Stage | Rule | Label | Source | RM today |
|---|---|---|---|---|---|
| 1 | Source | Amazon report ingestion is data-team work, requested through `dt.py new` into `sydon-program/data-team/inbox/`. Agents never ingest. | P | `sydon-data-engineering/CLAUDE.md:71-73` (DES) | N/A. No RM ask exists. |
| 2 | Source | One fact has one home. Reuse Recovery's open asks (LPN, removals) rather than duplicating them. | P | DES-03/04, `DE-STANDARDS.md:20-21` | Complies. Reference data is not persisted. |
| 3 | Source | Never invent a source. A field without a verified table, cube or tool is a GAP with a ticket. | P | `Sydon agent build playbook.md:30`; DES-10 | Complies in form. Gaps are tracked as OQ rows, not data tickets. |
| 4 | Storage | Agent-written state lives in `agents.*`, and every table is schema-qualified | P | DES-01, DES-11 | Complies (`sql.py`). Repo migrations still say `public`. |
| 5 | Storage | ENABLE + FORCE RLS with an org policy at creation | R | `agents/returns_manager/CLAUDE.md:35-39` | Complied on `public`. **Live `agents.*` guard triggers are missing** (REQ-024). Needs a live check. |
| 6 | Storage | Always write `WHERE organization_id = :org` | P | DES-12 | **Violated.** The product-images join has no org filter (`reference_data.py:117-126`, OQ-RM-008). |
| 7 | Storage | Agent DB role writes `agents.*` and is read-only elsewhere | P | `sydon-ai/CLAUDE.md:40-70` | Complies by default. Whether `sydon_agent` has BYPASSRLS is unverified (REQ-024). |
| 8 | Storage | Photo retention period and deletion job | N | none found | **No policy, no lifecycle, no deletion path** |
| 9 | Storage | PII-bearing photos in a bucket shared with Listing Builder | N | `deps.py:68-71` | Shared today |
| 10 | Read | Agents never read bronze or silver. Read `agents.*`, gold or Cube. | P | DES-02 (adopted), DES-33 | **Violated in 3 places**: `reference_data.py:111-203`, `sql.py:210-237`, and the domain yaml declares bronze as its source (`domain.yaml:114-124`) |
| 11 | Read | RM CLAUDE.md says Cube is "out of scope for the demo build" | R, superseded | `CLAUDE.md:61` | **Conflicts with rule 10.** This spec supersedes it; a ruling must record that. |
| 12 | Read | Only Smart Savings Supply is real. Select it by id. All other data is synthetic. | P | `sydon-ai/CLAUDE.md:30-38` | Applies to every eval and demo claim |
| 13 | Write | Overrides are append-only data (original, new, reason) | R | `CLAUDE.md:45` | Complies. The phone route's `overridden_by` is a session id, not a person (OQ-RM-009). There are no grade/action fields and no version link. |
| 14 | Write | Synthetic data is seeded by DE under the synthetic org, never from an agent repo | P | DES-34 (adopted) | **Violated.** `scripts/seed_rm12_demo_records.py:100-119` inserts into `agents.rm_*`. |
| 15 | Write | Recommend only. Nothing is sent to Amazon or a customer. | R | D-RM-006, `domain.yaml:766-774` | Holds, but `not_enforced`. No test covers it. |
| 16 | Write | Any external submit needs a human approval | P | `dmf_framework/CLAUDE.md:106-108` | N/A until the Recovery handoff |
| 17 | Model | One batched call per capture | R | `CLAUDE.md:41` | Complies per attempt. Fallback can mean up to 5 calls. |
| 18 | Model | Fail open | R | `CLAUDE.md` hard rules | Complies (the capture is kept and shown as error) |
| 19 | Model | **No buyer PII to an external model unredacted** | P | DES-53 (adopted); SC-08, `agent-harness/BUILD-HARNESS-PLAN.md:464` | **Violated.** Photos "can show shipping labels, names and addresses" (`domain.yaml:146-148`) and are sent to OpenAI and Anthropic (`inference.py:593-623`). |
| 20 | Model | No model-id strings in code | P | MODEL-SELECTION, OQ-RM-014 | Partial. The list is kept in the agent, and the env override is unchecked. |
| 21 | Model | Vision pattern: "model observes, rules decide, model confidence never used" (Receiving, Prep) | N | `receiving_manager/CLAUDE.md:11-13` | RM lets the model return verdicts with confidence gating. Adopt the pattern or record why not. |
| 22 | Model | Buyer free text (`customer_comments`) in prompts must be fenced as untrusted and kept out of exposed fields | P | DES-50, DES-53; `chat_safety/untrusted.py` | N/A today. Binds in P3. |
| 23 | Output | Amazon's condition scale only | R | `CLAUDE.md:49` | Partial. Not verified (OQ-RM-006), and `grade` is not re-checked. |
| 24 | Output | No accuracy %, p95, cost per decision or "tamper-evident". Say "content hash". | R | `CLAUDE.md:65-74` | UI complies. **The Amazon-connect copy over-claims** (`amazonConnection.ts:56`). |
| 25 | Output | No file paths, code names, postures or stage names in seller text. No em dashes. | P | playbook:36; `dmf_framework/CLAUDE.md:113-114` | Not audited. The model's `detail` prose is shown raw. |
| 26 | Output | The evidence record can be shared by link token | N | `EvidenceRecordView.tsx:32` | Under multi-tenant use, anyone holding a token can read every record |
| 27 | Eval | `retain_for_training=false` until A-05 is signed | R | `CLAUDE.md:51` | Complies (structural test) |
| 28 | Eval | Do override rows count as training data under A-05? | N | `CLAUDE.md:45` vs A-05 | Not ruled |
| 29 | Eval | Only approved dataset rows count, and only Murali approves. `status: active` needs an `eval_run_id`. | P | `dmf_framework/CLAUDE.md:116-117`; `DMF-DESIGN-NOTES.md:25` | 0 QA, 0 decision and 9 draft red-team rows. No run. |
| 30 | Eval | Eval runner never points at prod. Fixtures are synthetic. Photos are cleaned of PII before commit. | P | `dmf_framework/CLAUDE.md:104-105`; `BUILD-HARNESS-PLAN.md:251` | N/A. No generator exists. |
| 31 | Eval | Jash and Sohan review DMF merges | P / N | `dmf_framework/CLAUDE.md:115`; OQ-RM-003 | Unresolved for agent folders |

## Top fixes before any new feature

| # | Fix | Why now | Path |
|---|---|---|---|
| 1 | **Replace bronze reads with Cube `ProductCatalog` / `ProductImages`**, and add an org filter to the image query | Breaks DES-02. The image join can return another org's rows for the same ASIN (OQ-RM-008). | `dt.py` ask for the missing columns `fnsku`, `model_number`, `color`, `size` (`data_lineage_map.html` VIEW_META), or the proposed `vw_rm_listing_identity`. Fix `reference_data.py:109-203` and `sql.py:210-237`. |
| 2 | **Stop sending buyer PII to external models** | Breaks DES-53 / SC-08 on every capture | Ruling first (mask labels before the model call or before storage, or use a no-retention provider tier), then build. The LiteLLM proxy's body logging is unknown and must be checked. |
| 3 | **Restore the schema, RLS and triggers after the cutover** | The guard triggers are missing on `agents.rm_*`, the old guard reads `public.rm_capture`, an index is missing, and the RLS test proves the wrong schema | Unblock REQ-024 (a new guard that reads `agents.rm_capture`) and REQ-020. Run a read-only live check of policies, grants, owner and BYPASSRLS. Point `test_rls_cross_org.py` at the `agents` layout under the agent role. |
| 4 | **Remove seed scripts that write to prod** | Breaks DES-34. RM-12 would write to production. | Move RM-12 data to a DE `seeding` request under the synthetic org (the same move Recovery made). Retire `seed_rm12_demo_records.py`, `commit_live_capture.py` and `verify_rm_persistence_rollback.py`, or point them away from prod. |
| 5 | **Replace the single-tenant link token** | Env-var org, a "Demo Organization" default, and an evidence link that exposes every record to anyone holding the token | Build the `rm_link_token` table (org, client, expiry, revocation). Give each evidence record its own share token, or require auth to view it. Make `RM_CAPTURE_SESSION_SECRET` mandatory with no `JWT_SECRET` fallback. |
| 6 | **Fix the "It reads your returns" copy** | False claim. No returns ingestion exists. | Change `amazonConnection.ts:56` to describe photo grading until P3 ships |

Stale docs to fix in the same PRs: `CLAUDE.md:57-61` (public sources, "don't touch Cube", the DMF claim), `__init__.py:9-32`, `precondition_map.py:1-40`, `docs/README.md:38` (owner blank, but the DRI is Harsh) and `FRONTEND-STRUCTURE.md` (the tree it describes is now built).

## 4. Build spec: four phases, each with a gate

### Phased plan

| Phase | Goal | Work | Depends on |
|---|---|---|---|
| **P0 Harden** | Pass every platform data rule on today's features | Top fixes 1 to 6. Add a photo retention job (period set by ruling N2). Link overrides to `grading_run_id` so re-grades are not masked. Move the vision model list into `core/model_config.py` (OQ-RM-014) and reject unknown env values. Sniff image bytes. Add a test for recommend-only (rule 15). Pass the SKU into `CaptureInput`. | REQ-024, REQ-020, rulings N1 to N3 |
| **P1 Claims-ready evidence** | Make a capture usable as Recovery evidence | Add `amazon_order_id`, `license_plate_number` and `fnsku` to the capture (scanned or typed). Add override fields for `grade` and `recommended_action`. Build a claims-ready export (label, claim_worthy, hash, overrides, photo refs, order and LPN). Map RM verdicts to Amazon's disposition vocabulary as a display field only. Publish a read API contract in `contracts/` for RCV-130 ("Recovery reads RM's API, no new event"). Finish the RM-04/07/08 device pass. | Ruling N4 (OQ-RM-015 and the disagreement rule) |
| **P2 Agent harness** | Make RM a registry Agent | `metadata.py` (`status="inactive"` until `run()` exists), `ReturnsManagerAgent`, the `ai_agents` row (OQ-RM-012), a posture catalog entry and kill switch, a governed context-graph turn, a fixture generator run by DE, `eval_api.py`, datasets (150 QA, 50 decisions with negatives, 9 red-team rows, all approved), a JEV catalogue entry (R14), and declared Entropy/Signal outputs. Chat is read-only if OQ-RM-011 rules that way. Harness `loop.shape: workflow` for grading, `react_chat` for chat. | RM-15 rulings, AH-010 keys |
| **P3 Returns-data reads** | Know which returns arrived and what Amazon said | Read `FBACustomerReturns` through a Cube tool (`cube_rm_*` or a toolbox ask that reuses `cube_io_fba_customer_returns_rows`). Build a "returns waiting for inspection" list. Match each capture to its return row. Show a disagreement flag (RM grade vs `detailed_disposition`). Exclude `customer_comments` from prompts, or fence it as untrusted. Write custody hop 11. FBM only after RM-26 and the restricted role. | LPN-in-gold ask (Recovery inbox), P1 key fields |
| **P4 Accuracy + go-live** | Earn the right to show RM to sellers | Run A-01 (RM-23) on real labelled units. That needs A-05 signed if customer photos are used. Run the DMF eval with an `eval_run_id`. Go live with Recovery (RCV-122). | Owners for A-01 and A-05 |

### Data contract

Ticket IDs marked "new" follow the playbook naming (`RM-V2-TK<nn>`) and do not exist yet.

| Field | Type | Purpose | SOURCE or GAP + ticket | Status |
|---|---|---|---|---|
| `capture.id`, `organization_id` | uuid | Identity, tenancy | SOURCE: server. The org comes from the token or session, never from the request body (`tenancy.py:121-126`). | Verified |
| `capture.client_id` | text | Prep-center client scope | SOURCE: env `RM_LINK_TOKEN_CLIENT_ID` today. GAP: `rm_link_token` table, new RM-V2-TK01. | Verified, single tenant |
| `capture.asin`, `sku` | text | What was claimed to come back | SOURCE: operator entry. SKU search reads bronze, so GAP: Cube switch, new RM-V2-TK02. | Verified. SKU is unused in grading. |
| `capture.amazon_order_id` | text | Join to the returns row and Recovery | GAP: new column + capture field, new RM-V2-TK03 (needed by RCV-130) | Not built |
| `capture.license_plate_number` | text | Unit-level join | GAP: RM column (RM-V2-TK03). Gold LPN comes from Recovery's open ask (`data-team/inbox/recovery_manager--return-lpn-and-refunded-amount-on-the-returns-cu.md`). | Not in gold |
| `capture.image_keys`, `image_labels` | text[] | Photos | SOURCE: MinIO keys (`tenancy.py:441-450`) | Verified |
| `capture.photos_redacted_at` / redaction flag | timestamp | PII control | GAP: ruling N1 then new RM-V2-TK04 | Not built |
| `capture.purge_after` | timestamp | Retention | GAP: ruling N2 then new RM-V2-TK05 | Not built |
| `capture.status` | enum pending/graded/error | Lifecycle | SOURCE: server state machine | Verified |
| `capture.return_status`, `claim_worthy` | enum, bool | Label and evidence flag | SOURCE: `return_status.py`. Damaged depends on OQ-RM-015. | Verified, one rule open |
| `capture.content_hash` | text | Integrity reference (not tamper evidence) | SOURCE: `formatting.py:57-74` | Verified |
| `capture.retain_for_training` | bool | Training gate | SOURCE: DB default false, no writer | Verified |
| `check_result.verdict`, `detail`, `confidence`, `evidence`, `model_version`, `latency_ms` | mixed | Per-check output | SOURCE: one vision call (`inference.py`) | Verified |
| `check_result.grade` | enum (Amazon scale) | Condition | SOURCE: model, but stored only in the `detail` prefix. GAP: own column + scale check, OQ-RM-006, new RM-V2-TK06. | Unverified scale |
| `check_result.recommended_action` | enum | Disposition | SOURCE: model + rules, stored in the `detail` prefix. GAP: own column (RM-V2-TK06). | Verified logic |
| `check_result.grading_run_id` | uuid | Ties overrides to a grading | GAP: new RM-V2-TK07 | Not built |
| `override.*` + `new_grade`, `new_action` | mixed | Corrected ground truth | SOURCE: operator. GAP for grade/action fields (RM-V2-TK07). Attribution: OQ-RM-009. | Partial |
| Reference: title, brand, bullets, description | text | Grading context | SOURCE today: `bronze_catalog.raw_sp_api_products` (violation). Target: Cube `ProductCatalog` / `cube_product_catalog`. | Needs switch |
| Reference: `fnsku`, `model_number`, `color`, `size` | text | Identity matching | GAP: not in `ProductCatalog`. Data ask through `dt.py`, new RM-V2-OPS1. | Not in Cube |
| Reference: listing and product images | url | Visual identity | SOURCE today: bronze, with no org filter. Target: Cube `ProductImages` / `cube_product_images`. | Needs switch |
| Reference: `parts_list` | json | Completeness | GAP: OQ-RM-007. Data or seller-upload ask, new RM-V2-OPS2. | `availability: pending` |
| Amazon: `detailed_disposition`, `reason`, `status`, `return_date` | text/date | Disagreement flag, returns list | SOURCE: Cube `FBACustomerReturns` (`sydon-data-engineering/cubejs/FBACustomerReturns.yml:1-24`). Tool reuse needs a toolbox ask, new RM-V2-OPS3. | Exists, owned by others |
| Amazon: `customer_comments` | text | Context only | SOURCE: `FBACustomerReturns`. Buyer free text, so keep it out of prompts and out of exposed fields (DES-50/53). | Exclude by default |
| Amazon: refund date, refunded amount | date, cents | Claim clock (Recovery's) | SOURCE: `FBMCustomerReturns.refunded_amount_cents`. AFN is assumed NULL. GAP: Recovery's LPN/refund ask. | Recovery owns |
| Amazon: reimbursement row | mixed | Show "already reimbursed" | SOURCE: Cube `FbaReimbursements`. Its header says "NO RLS". | Exists. Read only through Recovery or PI. |
| Removal orders and shipments | mixed | Inspect removal returns | GAP: Recovery's removal ask (`recovery_manager--removal-order-and-removal-shipment-detail-report.md`) | Not ingested |
| Unit value / COGS | cents | Lever economics | GAP: no source. Ruling N7 on ownership (PI). | Not built |
| Custody hop 11 write | event/row | "Returned to site" | GAP: the SYM4.8 ledger writer path. New RM-V2-TK08. | Designed only (`HANDOVER.md:60-62`) |

### Harness pieces

| Piece | Platform location | RM today | Phase |
|---|---|---|---|
| `metadata.py` + agent class | `core.agent_registry`; pattern `recovery_manager/metadata.py:1-40` | Missing (`agent.py` has only `run_capture`) | P2 |
| `ai_agents` row | Context Forge / MCP | Missing. OQ-RM-012. | P2 |
| Posture catalog + kill switch | `core/posture/catalog.py`, `kill_switch.py` | Missing (no grep match) | P2 |
| Context graph | `core/context_graph/decision_settings.py:183-185` | Entry exists, turn marked UNGOVERNED | P2 |
| Chat safety (turn cap, budget, untrusted fence, approvals) | `core/chat_safety/*` | None. RM-16 not started. | P2 (if chat) |
| A2A | `core/a2a/event-map.yaml` | Self-edge only, Nexus not bound | P1 contract, P3 hop 11 |
| Fixture generator | `fixtures/rm_fixture_gen.py`, DE-seeded | Missing (12 of 13 agents have one) | P2 |
| `eval_api.py` + DMF datasets | 9 agents have one | Missing. Datasets empty or draft. | P2 |
| JEV router catalogue | `commerce-model/jev/routing-catalogue.json:501` | "Not routable". JEV-E196 `not_built`. | P2 |
| Entropy / Signal / Flightpath / Ask outputs | playbook step 4 | Not declared | P2 |
| Playbook artifacts (decision record, product design, data contract + schema + fixtures, dev spec) | `Sydon agent build playbook.html:214-357` | None found under `docs/` | Before P1 |

### Open rulings

The OQ-RM items name Murali as owner. The registry now names Harsh as Dev DRI. **First confirm who rules on OQ-RM items.**

| # | Ruling needed | Conflict | Proposed owner |
|---|---|---|---|
| N1 | How to keep buyer PII away from external models: mask labels before the call, before storage, or use a no-retention provider | DES-53 vs the ruled one-batched-call design | Security owner + Harsh |
| N2 | Photo retention period, deletion job, and a bucket separate from Listing Builder | No policy exists. SP-API's 30-day PII guidance gives a reference point. | Security owner |
| N3 | Supersede `CLAUDE.md:61` ("don't touch Cube") | Conflicts with DES-02 | Harsh |
| N4 | OQ-RM-015 (damaged as claim-worthy) plus a rule for when RM's grade and Amazon's disposition disagree | Recovery R5 proposes "out of v1, v1.1". Recovery owns the claim types (ruled). | Murali or Harsh, with Chaitanya |
| N5 | Vision pattern: keep model verdicts with confidence, or adopt "model observes, rules decide" | Receiving and Prep ruled the latter. RM ruled `uncertain` as a verdict and HITL. | Harsh |
| N6 | Do overrides count as training data under A-05? | Overrides are labelled "corrected ground truth" but `retain_for_training=false` | A-05 owner (unnamed) |
| N7 | Who owns the disposition decision's money and the stock write-back (IO? PI?) | Not defined in any document | Chaitanya (pod owner) |
| N8 | OQ-RM-011/012/013 (chat read-only, `ai_agents` row, page vs chat first) and router R14 | Pending since 2026-09-21. Blocks P2. | Murali |
| N9 | Owners for A-01 (RM-23) and A-05 (RM-24). OQ-RM-002/003 (eval number vs A-01, two reviewers). DEC-02 milestone date. | No owners named | Harsh, legal |

Also re-check OQ-RM-007 and OQ-RM-010. RM-34 and RM-37 partly overtook them.

### Acceptance gates

| Gate | Pass condition |
|---|---|
| **G0 (end of P0)** | `grep bronze_` over RM code returns nothing. The live read-only check shows FORCE RLS, an org policy and a guard trigger reading `agents.rm_capture` on all 4 tables, and the cross-org test passes under the agent role. No external model call carries an unmasked label (test with a labelled-parcel fixture). The prod DB has no seed scripts pointed at it. A second test org can mint a link. The connect-screen copy is corrected. The 257 existing tests still pass. |
| **G1 (end of P1)** | Every capture can carry an order id and LPN. The claims export has label, claim_worthy, hash, overrides and photo refs. A grade or action override survives a re-grade correctly. Recovery signs the RCV-130 read contract. The iPhone and Android pass is recorded. |
| **G2 (end of P2)** | Registry Agent obligations are met (owner, spec, page, DMF model, evals, posture entry). Datasets meet the minimums and are approved. An `eval_run_id` is logged with qa ≥ 0.95, decision ≥ 0.90 and 0 invariant violations on the worst of 3 runs. These are gate thresholds, not claims. |
| **G3 (end of P3)** | Captures match return rows for Smart Savings Supply, checked by id on the real account. `customer_comments` never reaches a prompt unfenced. Hop 11 is written. Freshness and volume checks run on every new feed (DES-32). |
| **G4 (go-live)** | A-01 has run with a recorded result. Any seller-facing number has been checked on the real account. Released together with Recovery (RCV-122). Still no accuracy % in copy unless A-01 supports it. |

## Conclusion

RM's hardest engineering is already done: capture, one batched grading call, tri-state verdicts and append-only overrides. What it lacks is data discipline, a join key to Amazon's returns rows, and the harness that makes something an agent. That order matters. A grader that leaks label PII and reads bronze cannot be shown to a seller, and evidence with no order or LPN cannot help Recovery file a claim. The seller-facing product only appears once those two are fixed.

The value case has also moved. Amazon now auto-reimburses most return cases, so RM's job is not to find claims. Its job is to supply the unit-level proof that Amazon's disposition is wrong, and to hand that proof to the agent that already owns the claim. Most of the blocking work is decisions that need an owner, not code. Nine rulings, two unowned tests (A-01, A-05) and an unclear decider (Murali or Harsh) stand between today's grader and a live agent. Settle those first.
