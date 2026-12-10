# OTCM-161322 — RMCS-I-3001: PoD for exchange lines on WP_B2C_RETURN orders (6 FSD return-flow pairs)

- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-161322
- **RICE**: RMCS-I-3001
- **Repos**: oracle-integration-cloud
- **Status**: CLOSED 2026-12-10 — Jira Done by QA (16:09 ET). Residuals: PR #1257 stays open and merges at PROD promotion (stack #1182, in order); TR9EEC01ZF emits its PoD rows once functional completes its pickup task (external); playground TMP_LM* cleanup deferred, separate confirmation. This file is now frozen.
- **Plan**: [projects.RMCS-I-3001.OTCM-161322.plan](projects.RMCS-I-3001.OTCM-161322.plan.md) — frozen; triage audit trail at oracle-integration-cloud/tmp/otcm161322_review_triage_plan.yaml (repo tmp, ignored)

## Outcome

- Exchange lines on WP_B2C_RETURN orders now get PoD rows on their own new RMCS contracts. The report gated every extract arm on the four forward order types.
- The change covers the six FSD return-flow pairs: WP_B2C (delivery), WP_TAKEAWAY (fulfillment), WP_CPU (pickup-task completion), WP_PAID_EXPEDITE (first delivered exchange/buy line), WP_AI_WARRANTY (warranty forward flow on the exchange contract), WP_WARRANTY_RETURN (unchanged).
- The functional-reported gap (TRJY4X009S, zero PoD on processed exchange contracts) closes on TEST: the six provided orders plus the warranty fixtures load 29 new PoD rows.
- WP_PAID_EXPEDITE verified end-to-end on TEST 2026-12-05: delivery confirmed by functional, contract created order-scoped (RMCS-I-3003), 3 PoD sublines CREATE_ASE_PROCESSED on TP46T5G015 lines 3/5/9 at 2026-12-05.
- WP_CPU verified at extract level on functional's fixtures: TR87WAG1JK emits 5 PoD rows at pickup completion through the pre-existing forward (WP_B2C_CPU, PICKUP_TASK) arm; TR9EEC01ZF correctly emits 0 until its pickup task completes. The shipped (WP_B2C_RETURN, WP_CPU) rule never matches a live order — functional confirmed CPU exchanges keep the WP_B2C_CPU type.

## What shipped

- PR [#1257](https://github.com/WarbyParker/oracle-integration-cloud/pull/1257) — OPEN, stacked on #1255 in stack [#1182](https://github.com/WarbyParker/oracle-integration-cloud/stack/1182). Two commits: c883169e (DM `.sql` + paired `.xdm.catalog` re-export from dev1, byte-verified) and 880d23f0 (QC-guard hardening + paired re-export, byte-verified).
- Manual DM deploys on 2026-12-05: round-1 text → TEST (06:41); final text (100,892 B) → TEST (07:15) and dev1 (11:37) after a pristine restore. Every upload byte-verified against the repo `.sql` on its pod. Hardened text (101,479 B) → dev1 and TEST on 2026-12-07, byte-verified on both. Prod goes by the normal promotion.

## Decisions

### Functional clarifications (Q&A)

1. Six line types in scope (FSD table), not five — Aruna, Slack thread, 2026-12-04.
2. WP_WARRANTY_RETURN creates no contract and gets no PoD row; existing return detection stays — Aruna, same thread.
3. Warranty replacements (TRHMP8008C shape) recognize on BOTH the original contract's .3 (OTCM-161091) and the replacement's own contract lines — Aruna, same thread.
4. Paid expedite's first-delivered pool counts exchange/buy lines only, never return-side lines — Aruna, same thread.
5. A warranty line on the exchange's new contract is a brand-new warranty: own .1/.2/.3 splits, end date = exchange item PoD + 365 — Aruna, same thread.
6. Fixtures for WP_TAKEAWAY / WP_CPU / WP_PAID_EXPEDITE / warranty-on-exchange: functional creates them — Aruna, same thread.
7. A (WP_B2C_RETURN, WP_CPU) order cannot occur: CPU exchanges keep the WP_B2C_CPU order type, so CPU pickup dating runs through the pre-existing forward arm and the shipped rule for the pair is inert by design — Aruna, Slack thread, 2026-12-05.

### Design decisions (ours)

1. One mapping CTE (`return_exchange_line_rules`) pairs the three covered exchange line types with their date sources; derived rule CTEs resolve per line on return orders. Unpaired or NULL types match no rule row and never emit (fail-closed).
2. Both forward rule CTEs carry a correlated `NOT EXISTS` no-op guard so a later WP_B2C_RETURN addition to the forward rules cannot double-resolve a line.
3. The covered-family trap aborts the run (ORA-01722) when a warranty family's live members disagree on line type; canceled members are excluded from the count and the family type.
4. The QC-fail replacement pool admits a return-order carrier only when its EFF names WP_B2C_RETURN orders exclusively (exchange originals); the same number on any live non-WP_B2C_RETURN header keeps it out.
5. A MATERIALIZE hint on the covered chain was applied, then reverted on evidence: it perturbed analytic tie-breaks (same text, different rows across runs). The unhinted text is byte-stable across three runs.
6. The `.xdm.catalog` was re-exported from dev1, matching previous DM changes; both pods carried the byte-identical final text (user decision 2026-12-05).

## Evidence

- 2026-12-05, TEST, 17-order list: baseline (161091 text) 7 rows; round-1 text 36 rows (7 identical, 0 value diffs, 0 old-only, 29 new-only); final text re-run BYTE-IDENTICAL to round-1 (11.7 s / 16.3 s vs 17.4 s baseline).
- 2026-12-05, dev1, both order lists: 0 rows on pristine and final text, byte-identical, clean exits — no reachable mixed-type covered family on dev1.
- Probe suite on the final text: main arm 20 rows, covered chain 329 rows (3/3 byte-stable), warranty 8 pod + 2 U rows, expedite clean zero; trap probes: mixed → ORA-01722, NULL-mixed → ORA-01722, homogeneous → pass, incomplete → silent, canceled-mixed → pass with the live member's type.
- 2026-12-05/06, TEST + dev1, QA runs through the production entry points: S1 (10 exchange orders) 19 sublines CREATE_ASE_PROCESSED, ESS 128324760; S2 (2 warranty fixtures) 8 sublines CREATE_ASE_PROCESSED + 2 U rows UPDATE_PROCESSED (end 2027-12-04), ESS 128327386; S3 exact re-run 0 rows (idempotent); S4 controls 0; S5 dev1 clean; CC order-scoped RMCS-I-3003 for TP46T5G015 (ESS 128327474/128327477, 6 contract lines PROCESSED); S6 expedite PoD 3 sublines CREATE_ASE_PROCESSED, ESS 128327536.
- 2026-12-07, post-hardening refresh (880d23f0, 101,479 B): collision probe zero cross-type order numbers on TEST + dev1 at verification time; guard-chain A/B (verbatim `order_type_rules`→`qc_fail_replacements`, c883169e vs hardened) TEST 14≡14 / dev1 3≡3, 0 old-only / 0 new-only / 0 value-diffs; Jira refresh comment 997050.
- Evidence pack: tickets/OTCM-161322/evidence_pack/run_20261205/ (payloads, traces, ESS jsons, q0–q18, report extracts) + otcm161322_reproduction_set.zip. Jira evidence comments: 996867 (v1, 2026-12-05) and 999857 (v2, 2026-12-10, 19 attachments).

## Test data

- TEST exchanges: TPPPE2G0YX, TPJA2GG01P, TPRWKSG0ZM, TPPJYTG0CK, TRKDAYG0Q7, TRK6KQ00ZJ, TRK07WG11E, TR9YKZG0EB; replacements TRHMP8008C, TRJY4X009S (originals TPZFMY01GV, TRHX3FG14B); control TRJY15G05H (WP_B2C_RETURN, no exchange).
- TEST warranty fixtures: TRK0D3G1F8, TPHDA8403Q, TPTB47G0CE (WP_B2C), TPVKQ0G06R (WP_B2C expedite); expedite fixture TP46T5G015 (delivery confirmed 2026-12-05; contract + PoD loaded this run).
- TEST CPU fixtures (functional-created 2026-12-05): original TR87WAG1JK (pickup completed 2026-11-26) and exchange TR9EEC01ZF (pickup NOT_STARTED), both WP_B2C_CPU.
- rmcs-test-data skill for the fixture conventions.

## Open items

All resolved or residual at closure (2026-12-10):

- QA comment v2 — RESOLVED: posted as comment 999857 with 19 attachments (2026-12-10).
- Aruna reply — drafted and adversarially reviewed (3003 done; CPU findings; her 11 orders processed 2026-12-05); user to send if still needed. QA closed the ticket on the posted evidence.
- TR9EEC01ZF — EXTERNAL: emits its PoD rows once functional completes its "Pending Customer Pick Up" task.
- Playground cleanup — DEFERRED: two TMP_LM* TEST catalog objects, separate confirmation.
- PR review → merge → prod promotion — RESIDUAL: PR #1257 open, merges at PROD promotion (stack #1182, in order).

## Artifacts

- FSD: RMCS-I-3001 Proof of delivery upload in RMCS - FBDI Approach (Drive, return-flow order/line-type table, Aruna 2026-12-04).
- Stack: #1105 ← #1141 ← #1181 ← #1184 ← #1211 ← #1246 ← #1255 ← #1257 (this PR).
- Triage plan + review audit trail: oracle-integration-cloud/tmp/otcm161322_review_triage_plan.yaml (repo tmp, ignored).
