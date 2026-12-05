# OTCM-161322 — RMCS-I-3001: PoD for exchange lines on WP_B2C_RETURN orders (6 FSD return-flow pairs)

- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-161322
- **RICE**: RMCS-I-3001
- **Repos**: oracle-integration-cloud
- **Status** (as of 2026-12-05): PR open; final DM live + byte-verified on dev1 + TEST
- **Plan**: oracle-integration-cloud/tmp/otcm161322_review_triage_plan.yaml (repo tmp, ignored)

## Outcome

- Exchange lines on WP_B2C_RETURN orders now get PoD rows on their own new RMCS contracts. The report gated every extract arm on the four forward order types.
- The change covers the six FSD return-flow pairs: WP_B2C (delivery), WP_TAKEAWAY (fulfillment), WP_CPU (pickup-task completion), WP_PAID_EXPEDITE (first delivered exchange/buy line), WP_AI_WARRANTY (warranty forward flow on the exchange contract), WP_WARRANTY_RETURN (unchanged).
- The functional-reported gap (TRJY4X009S, zero PoD on processed exchange contracts) closes on TEST: the six provided orders plus the warranty fixtures load 29 new PoD rows.
- WP_CPU and WP_PAID_EXPEDITE ship code-complete. No WP_CPU line exists on TEST and the expedite fixture awaits delivery confirmation; both verify on functional's fixtures post-merge.

## What shipped

- PR [#1257](https://github.com/WarbyParker/oracle-integration-cloud/pull/1257) — OPEN, stacked on #1255 in stack [#1182](https://github.com/WarbyParker/oracle-integration-cloud/stack/1182). One commit: c883169e (DM `.sql` + paired `.xdm.catalog` re-export from dev1, byte-verified).
- Manual DM deploys on 2026-12-05: round-1 text → TEST (06:41); final text (100,892 B) → TEST (07:15) and dev1 (11:37) after a pristine restore. Every upload byte-verified against the repo `.sql` on its pod. Prod goes by the normal promotion.

## Decisions

### Functional clarifications (Q&A)

1. Six line types in scope (FSD table), not five — Aruna, Slack thread, 2026-12-04.
2. WP_WARRANTY_RETURN creates no contract and gets no PoD row; existing return detection stays — Aruna, same thread.
3. Warranty replacements (TRHMP8008C shape) recognize on BOTH the original contract's .3 (OTCM-161091) and the replacement's own contract lines — Aruna, same thread.
4. Paid expedite's first-delivered pool counts exchange/buy lines only, never return-side lines — Aruna, same thread.
5. A warranty line on the exchange's new contract is a brand-new warranty: own .1/.2/.3 splits, end date = exchange item PoD + 365 — Aruna, same thread.
6. Fixtures for WP_TAKEAWAY / WP_CPU / WP_PAID_EXPEDITE / warranty-on-exchange: functional creates them — Aruna, same thread.

### Design decisions (ours)

1. One mapping CTE (`return_exchange_line_rules`) pairs the three covered exchange line types with their date sources; derived rule CTEs resolve per line on return orders. Unpaired or NULL types match no rule row and never emit (fail-closed).
2. Both forward rule CTEs carry a correlated `NOT EXISTS` no-op guard so a later WP_B2C_RETURN addition to the forward rules cannot double-resolve a line.
3. The covered-family trap aborts the run (ORA-01722) when a warranty family's live members disagree on line type; canceled members are excluded from the count and the family type.
4. The QC-fail replacement pool admits a return-order carrier only when its EFF names another return order (an exchange original).
5. A MATERIALIZE hint on the covered chain was applied, then reverted on evidence: it perturbed analytic tie-breaks (same text, different rows across runs). The unhinted text is byte-stable across three runs.
6. The `.xdm.catalog` was re-exported from dev1, matching previous DM changes; both pods carried the byte-identical final text (user decision 2026-12-05).

## Evidence

- 2026-12-05, TEST, 17-order list: baseline (161091 text) 7 rows; round-1 text 36 rows (7 identical, 0 value diffs, 0 old-only, 29 new-only); final text re-run BYTE-IDENTICAL to round-1 (11.7 s / 16.3 s vs 17.4 s baseline).
- 2026-12-05, dev1, both order lists: 0 rows on pristine and final text, byte-identical, clean exits — no reachable mixed-type covered family on dev1.
- Probe suite on the final text: main arm 20 rows, covered chain 329 rows (3/3 byte-stable), warranty 8 pod + 2 U rows, expedite clean zero; trap probes: mixed → ORA-01722, NULL-mixed → ORA-01722, homogeneous → pass, incomplete → silent, canceled-mixed → pass with the live member's type.
- Master evidence file: /tmp/otcm161322_r2/evidence.md (scratch); Jira evidence comment: pending.

## Test data

- TEST exchanges: TPPPE2G0YX, TPJA2GG01P, TPRWKSG0ZM, TPPJYTG0CK, TRKDAYG0Q7, TRK6KQ00ZJ, TRK07WG11E, TR9YKZG0EB; replacements TRHMP8008C, TRJY4X009S (originals TPZFMY01GV, TRHX3FG14B); control TRJY15G05H (WP_B2C_RETURN, no exchange).
- TEST warranty fixtures: TRK0D3G1F8, TPHDA8403Q, TPTB47G0CE (WP_B2C), TPVKQ0G06R (WP_B2C expedite); expedite fixture TP46T5G015 (delivery unconfirmed).
- rmcs-test-data skill for the fixture conventions.

## Open items

- Jira QA evidence comment — gathering per the jira-qa-evidence skill; runs enter through the production endpoint (stage Lambda → TEST, ott → dev1).
- AC3 WP_CPU fixture — blocked on functional (no WP_CPU line exists on TEST).
- AC4 expedite fixture TP46T5G015 — blocked on delivery confirmation (functional).
- AC9 post-deploy order-scoped run on TEST — after merge/promotion; loads missing PoD for the six orders and any other closed WP_B2C_RETURN contracts.
- Playground cleanup: two TMP_LM* TEST catalog objects — after QA, separate confirmation.
- PR review → merge → prod promotion (stack promotes in order).

## Artifacts

- FSD: RMCS-I-3001 Proof of delivery upload in RMCS - FBDI Approach (Drive, return-flow order/line-type table, Aruna 2026-12-04).
- Stack: #1105 ← #1141 ← #1181 ← #1184 ← #1211 ← #1246 ← #1255 ← #1257 (this PR).
- Triage plan + review audit trail: oracle-integration-cloud/tmp/otcm161322_review_triage_plan.yaml (repo tmp, ignored); round-2/3 panel reports in /tmp/otcm161322_r2|_r3 (scratch).
