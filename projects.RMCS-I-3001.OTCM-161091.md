# OTCM-161091 — RMCS-I-3001: PoD warranty-replacement linkage re-key + contract-end EFF at replacement delivery

- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-161091
- **RICE**: RMCS-I-3001
- **Repos**: oracle-integration-cloud
- **Status** (as of 2026-12-04): PR open; amended DM live on dev1 + test
- **Plan**: none — driven by the Jira implementation-notes comment 996144

## Outcome

- The PoD report now finds warranty replacements on live orders. It was keyed on REFERENCE_LINE_ID, a draft/snapshot artifact with zero live coverage.
- The DEFERRED .3 PoD loads at the earliest replacement delivery date. The contract-end EFF on that line also moves to the replacement delivery (AC7, functional decision 2026-12-04).
- Burned contracts are not healed by the fix. TPZFMY01GV's .3 stays at 2027-11-04 behind the dedup guard. Remediation is a functional/RMCS decision.

## What shipped

- PR [#1255](https://github.com/WarbyParker/oracle-integration-cloud/pull/1255) — OPEN, stacked on #1246 in stack #1182. Six commits: d65b98a3 (re-key + AC7), 112a80fa (exclusion hoist + comment tightening), a73faca4 (rationale comment restorations), 324753e1 (paired catalog re-export), e9ced943 (comment trims from a two-agent superfluity audit), 8e5a1ac1 (paired catalog re-export).
- Manual DM deploys to dev1 + test on 2026-12-04: v9 first, then the amended text (94,788B), then the comment-trimmed text (94,572B) — each byte-verified on both pods. Prod goes by the normal promotion, not by these uploads.

## Decisions

### Functional clarifications (Q&A)

1. Contract-end EFF for a fulfilled replacement/claim moves to the replacement delivery date — Aruna Bhairapuneni, Slack thread, 2026-12-04, Jira comment 996702.
2. One claim per warranty. Claim and refund are mutually exclusive; each closes the other path — Aruna, same thread.
3. E2E on TEST post-deploy: functional creates a fresh warranty order + replacement. Aruna holds the orders until the deploy — Jira comment 996144.

### Design decisions (ours)

1. Linkage re-keyed off REFERENCE_LINE_ID onto a union of document references (return lines) and Original Order EFFs (char6/char5 on replacement lines). Earliest replacement delivery wins.
2. replacement_chain_hop kept for second-generation RMAs. Live probe: 78 gen-2 carriers / 21 orders on test — dropping it would silently mis-date those.
3. ORA_RETURN not added to the return line types. One dormant line exists on test; user decision 2026-12-04.
4. Return-side exclusion hoisted into one CTE (replacement_date_side_lines) shared by both arms. The deeper linkage-arms rewrite is a separate follow-up PR.

## Evidence

- 2026-12-04, test, order-numbers (TRHX3FG14B, TRJY4X009S): v8 = 1 row (burned contract's .3 "U"), v9 = 0 rows, amended = byte-identical to v9.
- 2026-12-04, test, window Dec 1-5: v9 = 174 rows clean (no ORA-01722). Amended = BYTE-IDENTICAL (differ 174/174, 0 value diffs).
- 2026-12-04, dev1, window: 0 rows. The 9 dev1 case orders no longer exist (pod refreshed; 7 headers/30d).
- Jira evidence comment: draft at tickets/OTCM-161091/comment_draft_replacement_linkage_evidence.md — not yet posted.

## Test data

- Case orders on test: TPZFMY01GV (burned original), TRHMP8008C (replacement, delivered 2026-12-03 18:54:38), TRGGH400ZA (EFF-only linkage), TRHX3FG14B / TRJY4X009S (AC7 trigger pair).
- Exchange-gap probes (2026-12-04, test): TPPPE2G0YX, TPJA2GG01P, TPRWKSG0ZM, TPPJYTG0CK (exchanges) + TRHMP8008C, TRJY4X009S (replacements). All WP_B2C_RETURN with WP_RETURN_ONLY + WP_B2C lines; contracts and deliveries present, pod_rows=0.
- rmcs-test-data skill for the fixture conventions.

## Open items

- Jira evidence comment — draft ready; posting needs the user's word.
- E2E on TEST (AC6) — blocked on functional creating the fresh warranty order + replacement (Aruna).
- TPZFMY01GV burned .3 remediation — functional/RMCS decision (Aruna).
- Exchange-order PoD gap (new FSD scope, Aruna's return-flow table 2026-12-04): exchange lines on WP_B2C_RETURN orders create their own contracts but get no PoD. Root cause verified on TEST 2026-12-04: the DM gates every arm on order_type_rules (4 forward types only). TRHMP8008C-type warranty replacements would recognize on both the original .3 (this fix) and their own contract — pending Aruna confirm. 8-question functional set drafted 2026-12-04 (scope 5-vs-6 line types, double recognition, expedite first-delivered population, warranty-on-exchange, WP_B2B_RETURN, test data, backfill). Needs its own Jira ticket once answered.
- Prod reconciliation diagnostic (future-dated .3 x earlier replacement deliveries) pre/post prod deploy. TEST reference: 11 future-dated loads, all traced to manual order-scoped runs.
- Deeper linkage-arms rewrite — follow-up PR (user decision 2026-12-04).
- _5 one-claim-per-RMA functional follow-up; recovery-sweep + burned-inventory runbook lines; ref-less WP_B2C functional confirmation.

## Artifacts

- FSD: RMCS-I-3001 Proof of delivery upload in RMCS - FBDI Approach (Drive, synced 2026-12-04) — warranty DEFERRED bullet + return-flow order/line-type table (Aruna 2026-12-04, exchange scope).
- Stack: #1105 ← #1141 ← #1181 ← #1184 ← #1211 ← #1246 ← #1255 (this PR).
- Review scratch: /tmp/pr1255_review/ and /tmp/otcm161091_review/ — pending wrap-up deletion.
- Triage audit trail: oracle-integration-cloud/tmp/pr1255_review/triage_plan.yaml (repo tmp, ignored).
