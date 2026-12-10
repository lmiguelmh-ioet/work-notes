---
name: RMCS-I-3001 replacement rekey
overview: "Implement OTCM-161091: re-key the RMCS-I-3001 PoD data model's replacement_dates CTE from the dead REFERENCE_LINE_ID to the two live linkage forms (document references + Original Order EFFs), ship it as one stacked PR on oracle-integration-cloud with pod pastes on dev1/TEST and a full self-built fixture suite as QA evidence."
todos:
  - id: persist-plan-branch
    content: Persist plan to monocle_integrations/.cursor/plans/, create branch off origin/OTCM-160640-..., apply dm.diff to the DM .sql, propose commit and wait
    status: completed
  - id: dev1-paste-ab
    content: "dev1: baseline report capture, write-confirm, paste v3, byte-match verify, A/B report run + elapsed, case probes"
    status: pending
  - id: test-paste-ab
    content: "TEST: same paste procedure + A/B + firing-list case-order probes (7 dated + canceled)"
    status: pending
  - id: fixtures
    content: "TEST fixtures F1-F6 via om-order-lifecycle: D1 spike (REST RMA/doc-refs), build orders, contract creation, Identify, deliver/cancel, order-scoped PoD uploads via stage Lambda, AC1-AC4/AC6/E1-E2 assertions"
    status: pending
  - id: catalog-pr
    content: Catalog re-export (user step) + byte-verify + commit; self-review; pr_description draft; pre-opening review panel; push on approval; open PR; label; gh stack link; review-request message
    status: pending
  - id: evidence-comment
    content: Draft Jira evidence comment to tickets/OTCM-161091/ per jira-qa-evidence pattern; user review; post on instruction
    status: pending
  - id: wrap-up
    content: S1 skill fix (rmcs-test-data stale note + ORA-01722 runbook line), daily-note + project-notes offers, remove /tmp/otcm161091_panels scratch
    status: pending
isProject: false
---

# OTCM-161091 — RMCS-I-3001 PoD: re-key warranty-replacement linkage

## Overview

Fix the PoD data model's `replacement_dates` CTE, which keys replacement linkage on `DOO_LINES_ALL.REFERENCE_LINE_ID` — never populated on live orders (TEST: 0 live, 38 DOO_DRAFT, 908 DOO_REFERENCE). Consequence: a DEFERRED warranty claim with a delivered replacement fires its `.3` row at contract end +365 instead of the replacement delivery. The fix re-keys linkage to the two live forms, verified on both pods: `DOO_DOCUMENT_REFERENCES` type `ORIGINAL_ORCHESTRATION_ORDER` on return lines, and `Revenue_Management_Information_Line` EFFs (`attribute_char6` Original Order #, `attribute_char5` Original Source Line Id) on replacement fulfill lines.

- Ticket: OTCM-161091 (https://warbyparker.atlassian.net/browse/OTCM-161091)
- Repo: `oracle-integration-cloud`; file: `BI Publisher Reports/Custom/WP Integrations/FIN/Data Model/WP_RMCS_PROOF_OF_DELIVERY_DM.sql` + paired `.xdm.catalog`
- Base: live pod text = #1246 branch text (byte-identical, sha256 `8153d5b9…`, 80,155 bytes; freshness gate passed 2026-12-04; live dev1 ≡ live stage)
- Authorized text (v3, user re-authorized "go" 2026-12-04): `/tmp/otcm161091_freshness/` — `live.sql`, `new_section.sql`, `new.sql` (85,195 bytes), `dm.diff` (205 lines)
- Stack: #1105 ← #1141 ← #1181 ← #1184 ← #1211 ← #1246 ← **this PR** (7 layers)
- Burned `.3` rows (TPZFMY01GV, `CREATE_ASE_PROCESSED`) never re-emit — O2 confirmed out of scope; forward-looking fix only

## The v3 change (already verified end-to-end)

Replaces live lines 560–617 (comment block + `replacement_dates` CTE) and adds one private CTE:

- `replacement_line_lookup_mat` — exact copy of the shared `replacement_line_lookup` plus `SELECT /*+ MATERIALIZE */` (R2 HIGH fold: the shared lookup's EFF semi-join is a plan landmine inside the arm, 135–185s unhinted; hinted: case probe 1.4s, pod-wide firing list 2.4s). Shared CTE untouched — zero risk to `qc_fail_replacements`.
- `replacement_dates` = outer `MIN` per `covered_line_id` over middle `CASE`-on-`date_source` `MAX` per (covered_line_id, fulfill_line_id, date_source) over `UNION ALL` of:
  - **Arm 1 (doc-ref):** seeds from `DOO_DOCUMENT_REFERENCES` (`TO_NUMBER(ddr.doc_line_id)` fail-loud, header `NOT IN ('DOO_REFERENCE','DOO_DRAFT')`, no seed guard — R1 fold: the guard discarded 46.1% of live refs)
  - **Arm 2 (EFF):** carrier line (no status requirement) → header → `replacement_type_rules`; `COALESCE(rll.line_id, TO_NUMBER(char5))` fail-loud; NULL char5 skipped (A1); self-pointer char6 excluded
  - **Shared date side:** the RMA header's plain shippable terminal fulfill lines, excluding any line that references another order (R1 fold: return-side ship-confirms carry fulfillment dates that would poison FULFILLMENT-sourced dates — load-bearing for B2B)

```mermaid
flowchart TD
  covered["covered_family_members"] --> rd["replacement_dates: MIN per covered_line_id"]
  arm1["Arm 1: doc-ref seeds on RMA return lines"] --> dateside
  arm2["Arm 2: EFF carrier to RMA header via replacement_line_lookup_mat"] --> dateside
  dateside["RMA plain shippable terminal lines (referencing lines excluded)"] --> rd
  rd --> pod[".3 DEFERRED date = LEAST(contract end, replacement date)"]
```

Verification already run (TEST): case probe identical 5 rows on TPZFMY01GV at real delivery 2026-12-03 18:54:38 (v1 had 3; guard drop recovered 2); canceled TRGGH400ZA → zero rows; pod-wide firing list 2.4s — 13 orders with linkage, 7 dated (same 7 as v1, all now full-family DOC_REF+EFF); EFF-only undated orders collapse to no-row (output-neutral via `LEAST(NVL(...))`).

## PR breakdown (single PR)

- **Title:** `[OTCM-161091] Re-key the PoD warranty-replacement linkage to document references and Original Order EFFs`
- **Repo / branch:** `oracle-integration-cloud`, branch `OTCM-161091-rmcs-i-3001-pod-replacement-linkage` off `origin/OTCM-160640-rmcs-i-3001-pod-subday-window` (repo currently on `OTCM-143188-ar-i-3018-restore-lookup-row`, clean)
- **Contents:** `WP_RMCS_PROOF_OF_DELIVERY_DM.sql` (the 205-line diff) + re-exported `WP_RMCS_PROOF_OF_DELIVERY_DM.xdm.catalog`
- **Size:** ~210 changed lines + binary catalog (within the ~400-line limit)
- **Depends on:** #1246 and the stack below it; merges only after #1246 merges (bottom-up)
- **After opening:** `gh stack link` all 7 PRs bottom-to-top by number; label from `gh label list` (never guessed); PR body = Related Tickets / Description / Checklist + 7-layer stack blockquote; then the review-request message
- **Discipline:** commit and push are separate explicit approvals (show exact message + staged files); CI on this repo is `pr-title-check` + CodeQL only — the verification suite is the pod A/B + fixture evidence below

## Sequencing (pods before PR; per-paste write confirmation at execution time)

1. dev1 paste → dev1 A/B (AC5-dev1) 
2. TEST paste → TEST A/B + case-order probes + fixture suite (AC1–AC4, AC6, edge cases)
3. Catalog re-export (user's manual step, dev1 BIP UI) → verify embedded SQL byte-identical to `new.sql`
4. PR carries `.sql` + catalog
5. Prod/ott pods untouched by us; prod promotes with the stack. monocle reader unaffected (output schema unchanged; date computation only)

Each pod paste stops for an explicit oracle-write-confirmation (operation, target pod, payload, blast radius, baseline evidence) immediately before execution.

## Execution steps

1. **Persist + branch.** Copy this plan to `monocle_integrations/.cursor/plans/rmcs-i-3001_pod_replacement_rekey.plan.md` (precedent location for cross-repo RMCS plans). Create the branch, apply `dm.diff` to the `.sql` (via the verified splice: live lines 1–559 + `new_section.sql` + live 617+), diff-check against `new.sql` byte-for-byte, propose the commit (message + staged files) and wait.
2. **dev1.** Baseline report capture with the live DM (wide window, `run_bip_report.py "/Custom/WP Integrations/FIN/WP RMCS Proof of Delivery Report.xdo"` — read-only) → write-confirm → paste v3 (`xdm_set_sql` + `catalog_upload`) → re-download and byte-match (85,195 B) → new report run → full-output diff (expect only replacement-arm `.3` additions) + elapsed-time comparison → scoped case probes.
3. **TEST (stage pod).** Same paste procedure → A/B + elapsed → case-order probes on the firing list: 7 dated (TPZFMY01GV — burned, report-only; TRDQVSG2F9, TRDQX4G0PQ, TRDR4200W4, TRF9PC02BE, TRGAX2G0PY, TRHJMH01BH — 12-01…12-03 deliveries) + TRGGH400ZA (canceled → no date).
4. **TEST own fixtures (evidence of record).** Spike D1 (below), then build F1–F6 via the `om-order-lifecycle` skill (template carries RM gate EFFs; warranty item 49000007 only; warranty line needs `RequestedFulfillmentOrganizationCode`, e.g. 3FED; EFF linkage char5/char6 via REST `additionalInformation` — proven on QC-fail fixtures). Per fixture: contract creation (RMCS-I-3003 through the stage Lambda) → Identify → deliver/cancel per scenario → order-scoped PoD upload via the stage Lambda (`POST /rmcs/proof-of-delivery-upload`, `{"sales_order_numbers": "<ORDER>"}`) → assertions per the QA matrix. Dedup-burn discipline: order-scope only fixtures whose `.3` value is final (replacement already delivered → date in the past); never order-scope with a pending return; fresh fixtures only.
5. **Catalog + PR.** User re-exports the catalog from the dev1 BIP UI → verify embedded SQL byte-identical to `new.sql` → commit both files → `self-review` skill → draft `tmp/pr_description.md` → user review → `pr-review` pre-opening panel (independent agents) → apply fixes → push on explicit approval → open PR → label → `gh stack link` → review-request message.
6. **Evidence.** Draft the Jira evidence comment to `tickets/OTCM-161091/comment_draft_replacement_linkage_evidence.md` following the `jira-qa-evidence` pattern (`tickets/OTCM-160640/comment_draft_subday_window_evidence.md`): requirements matrix, run metadata, scenario results, logs + Oracle evidence, provenance. User reviews the file; posting only on user instruction.
7. **Wrap-up (after PR, user approval each):** S1 — fix the stale "Replacement trigger" note in the `rmcs-test-data` skill (`WP_B2C_RETURN` ignored / `reference_line_id` keys the linkage — both wrong now) + add the runbook line mapping ORA-01722 in this DM to "bad replacement linkage data on a return order"; daily-note and project-notes offers; remove `/tmp/otcm161091_panels/` scratch (round briefs already deleted; key numbers recorded here).

## QA test-scenario matrix (we execute, QA validates)

Requirement-traceable scenarios; production-path runs (stage Lambda) are the evidence of record, `run_bip_report.py` runs are A/B and diagnosis (named as such in the evidence).

- **AC1 — doc-ref linkage dates the claim.** Fixture F1: own warranty original + RMA created against it (doc refs), replacement delivered. Assert `.3` = replacement delivery on every covered family member. *Open discovery D1:* doc refs are set by OM when a return is created against the original line — whether REST order creation can produce them is unverified; spike first, fallback = functional creates the RMA, second fallback = order-scoped runs on the live dated orders.
- **AC2 — EFF-only linkage dates the claim.** Fixture F2: own original + manual replacement carrying Original Order EFFs (char6/char5), no doc refs; delivered. Assert `.3` = replacement delivery. (Closes the pre-fixture gap: all 9 live EFF-only orders are undated.)
- **AC3 — canceled replacement produces no replacement date.** Fixture F3: replacement canceled before delivery; assert `.3` does not take a replacement date. Probe precedent: TRGGH400ZA → zero rows.
- **AC4 — both linkage forms produce exactly one `.3` per contract line.** Fixture F4: RMA with doc refs AND EFFs on the replacement; assert a single `.3` row per covered member at the earliest replacement delivery (family-MIN + emission dedup). Live corroboration: all 7 dated firing orders are DOC_REF+EFF with 5 members each.
- **AC5 — A/B regression.** Report-run old-vs-new on dev1 and TEST over a wide window; full-output diff — zero diffs outside the replacement arm; elapsed-time gate (MATERIALIZE verification at report scale; reference: pod-wide CTE probe 2.4s vs >170s unhinted).
- **AC6 — end-to-end on TEST through the production path, incl. B2B.** Fixture F5 (B2B): warranty original + RMA; return leg ship-confirms (fulfillment date) BEFORE the replacement delivers; assert `.3` = replacement's date per source rules, never the return leg's (exercises the date-side NOT EXISTS — both R2 seats: zero live B2B coverage, this fixture is mandatory).

Edge cases:

- **E1** = AC6's core assertion (doc-ref B2B return-leg exclusion).
- **E2 — EFF-only B2B poison probe (post-panel catch).** Fixture F6: EFF-only B2B RMA — the return leg carries no refs, so the NOT EXISTS guard does not exclude it; if `.3` fires at the return leg, decide then whether to add a line-type exclusion (`WP_RETURN_ONLY`/`WP_RETURN_CREDIT`/`WP_CREDIT_ONLY`) and fold it into this same PR before it opens (all evidence is gathered pre-PR).
- **E3 — multi-original RMA cross-attribution:** dormant, verified output-neutral (9 multi-original + 29 mixed headers); A/B diff review covers revival; no fixture.
- **E4 — whole-order replacement (NULL char5):** skipped by design (A1); zero live rows exist; no fixture.
- **E5 — malformed char5/doc_line_id:** fail-loud ORA-01722 by design (A3); documented via S1 runbook line; no fixture (would break the pod-wide run).
- **E6 — replacement terminal but undelivered:** `.3` holds; demonstrated by live undated firing rows; no fixture.
- **E7 — performance:** elapsed comparison old vs new on both pods, executed inside AC5.

## QA / functional back-and-forth (post-implementation)

Dated log, one entry per exchange: verbatim ask, verbatim reply, exact run scope (pod, window/orders, entry point). Seed entries to fill during execution: (a) if D1 fails — ask functional to create the AC1/AC4 RMAs; (b) B2B fixture account/bill-to setup if REST creation cannot; (c) E2 outcome if the line-type exclusion becomes necessary.

## Questions — exact texts and response history

Later rounds continue numbering (Q3, Q4, …) in the persisted plan file; numbering never restarts.

### Q1 — Authorize the exact `replacement_dates` rewrite text

- **Context:** `REFERENCE_LINE_ID` is never populated on live orders (TEST: 0 live, 38 DOO_DRAFT, 908 DOO_REFERENCE — a draft/snapshot artifact). Live linkage exists in two verified forms: `DOO_DOCUMENT_REFERENCES` type `ORIGINAL_ORCHESTRATION_ORDER` on return lines (146/147 TEST orders) and `Revenue_Management_Information_Line` EFFs on replacement ship lines (55/147, the only linkage on current-flow orders). The drafted replacement CTE (union of a doc-ref arm with sibling hop and an EFF arm resolving through the existing `replacement_line_lookup`, dropping `REFERENCE_LINE_ID`, keeping all existing gates and the family-level dedup) was run **verbatim** against TEST: TPZFMY01GV's three covered members all resolve to 2026-12-03 18:54:38 (the actual replacement delivery); canceled TRGGH400ZA produces zero rows (AC3). The exact text is the 165-line diff at `/tmp/otcm161091_freshness/dm.diff` (replaces live lines 560–617; full proposed query at `new.sql`, verified byte-identical base against live dev1+stage).
- **Question:** Do you authorize this exact SQL text as the change — to be pasted into dev1 and TEST and committed as the paired `.sql`?
- **Why it matters:** This is the entire functional change; once authorized and pasted it becomes the base for all A/B evidence, and any later text change invalidates the probes already run.
- **Proposed answer:** Approve as drafted.
- **Response (2026-12-04): "OK"** — superseded by the v3 re-authorization below.

### Q2 — QA evidence scope for AC1–AC6

- **Context:** AC5 demands a dev1 A/B regression with zero diffs outside the replacement arm; AC6 is functional-driven e2e on TEST post-deploy (Aruna holding fresh orders). Report runs are read-only; the burn hazard applies only to Lambda FBDI uploads. On TEST today: AC1 (doc-ref path) and AC4 (dedup when both forms exist) have 7 delivered live fixtures; AC3 (canceled replacement → no date) is probe-confirmed on TRGGH400ZA; **AC2 (EFF-only delivered) has no live fixture** — the 9 EFF-only orders are all undated.
- **Question:** Is this evidence scope right? (a) report-run A/B old-vs-new on dev1 and TEST with full-output diff (AC5); (b) TEST case-order evidence from the firing list — TPZFMY01GV for AC1/AC4, TRGGH400ZA for AC3; (c) AC2 rests on the dev1 A/B if a delivered EFF-only order exists there, otherwise on functional's fresh AC6 orders; (d) **no** order-scoped Lambda FBDI upload on TEST unless functional explicitly requests production-path evidence, since uploads burn `.3` rows irreversibly and the report output alone proves the DM change.
- **Why it matters:** It defines which executions we run as the testers and what QA validates — and avoids unnecessary irreversible burns on TEST contracts.
- **Proposed answer:** Scope as above.
- **Response (2026-12-04): "All ACs, we should create our own orders if possible"** — full end-to-end coverage on TEST with our own fixtures; resolves O1 and adds the fixtures F1–F6 above.

### Assumptions (blanket-confirmed 2026-12-04: "ok to all others")

- **A1** — EFF rows with NULL `attribute_char5` (Original Source Line Id, i.e. whole-order replacements) are skipped: no covered line can be resolved. Documented in the CTE comment. (Panel: zero such rows exist live.)
- **A2** — *Superseded by the panel.* Originally: arm 1 keeps the sibling hop with a seed guard. Folded to: header-wide date side from the RMA's plain shippable terminal lines, no seed guard (guard discarded 1,723/3,737 = 46.1% of live refs).
- **A3** — Fail-loud `TO_NUMBER` on `doc_line_id` / `char5`, matching the `warranty_returns` / `qc_fail_replacements` convention — malformed ids raise rather than silently NULL.
- **A4** — No changes to mapping templates, monocle_integrations, or OIC artifacts: DM query only, plus its paired `.xdm.catalog` re-export. (Post-panel: includes one private CTE, still DM-query-only.)
- **A5** — Deploy order: dev1 paste → TEST paste (A/B at each) → PR carries `.sql` + re-exported `.xdm.catalog`; prod untouched until the stack promotes. The `.xdm.catalog` re-export from the dev1 BIP UI is the user's manual step.
- **A6 (added post-panel, same blanket confirm)** — Header-wide dating = "earliest replacement delivery on the RMA dates the claim" (the documented family-MIN semantic); dormant cross-attribution shapes (9 multi-original, 29 mixed) verified output-neutral today; A/B diff review + post-deploy monitoring cover revival.

### Suggestions

- **S1** — At wrap-up, fix the now-stale "Replacement trigger" note in the `rmcs-test-data` skill (it says `WP_B2C_RETURN` is ignored and that `reference_line_id` keys the linkage — both wrong after this change). **Extended post-panel:** also add the runbook line mapping ORA-01722 in this DM to "bad replacement linkage data on a return order". Blanket-confirmed 2026-12-04.

### Objections

- **O1** — Residual evidence risk on AC2 (no delivered EFF-only live fixture). **Resolved 2026-12-04 by the Q2 answer** — we build our own fixtures.
- **O2 (raised post-panel, from R2 seat 1)** — Already-burned `.3` rows (TPZFMY01GV's is `CREATE_ASE_PROCESSED`) can never re-emit: the fix is forward-looking only; a paired RMCS cleanup/reversal would be a separate functional task. **Confirmed out of scope 2026-12-04 ("go").**

### Phase 2.5 verification panel — outcome record (re-authorization)

Two rounds per the `task-subagent-launch` rule (briefs deleted after each round; reports under `/tmp/otcm161091_panels/` until the plan persists). R1: 3/3 convergence on the two-arm UNION family; three defects caught in the Q1 text and folded (seed-guard drop; arm-2 header-wide dating; date-side return-exclusion). R2: 2/2 ADOPT WITH CHANGES; one HIGH fold (`/*+ MATERIALIZE */` private lookup copy). Rejected/parked: keeping `reference_line_id`; single-arm fixes; `ORIGINAL_SALES_ORDER` arm; fail-closed EFF resolution; hinting the shared CTE. **Re-authorization ask (2026-12-04):** "the exact text changed since your Q1 OK (guard drop, header-wide date side, DRAFT gate, hinted private lookup — diff is now 205 lines). Re-authorize the v3 text, and confirm O2 stays out of scope — then I write the plan." **Response: "go".**

## Risks / open discovery

- **D1** — REST creation of an RMA carrying doc refs is unverified (refs are OM-set on return creation). Spike during step 4; fallbacks: functional creates the RMA, or AC1/AC4 evidence rides the live dated orders.
- **D2** — B2B fixture (F5/F6) may need account/bill-to setup beyond the REST template; functional fallback.
- dev1 A/B may surface diffs from data shape differences vs TEST — investigate before TEST paste.
- Fixture delivery propagation on TEST takes hours; contract creation + Identify must precede each PoD run; a line with a loaded PoD row can never re-demonstrate — fresh fixtures only.
## Closure

- TICKET CLOSED 2026-12-10 — Jira Done by QA (16:09 ET). Run Evidence comment 999832 + 12 attachments posted. PR #1255 (stack #1182) stays open and merges at PROD promotion. Notes and plan frozen.
