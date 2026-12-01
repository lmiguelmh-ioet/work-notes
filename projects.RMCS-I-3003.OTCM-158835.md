# OTCM-158835 — RMCS-I-3003: Oracle production values for the RMCS callback URL and contracted-loss item
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-158835
- **RICE**: RMCS-I-3003 (callback URL also feeds RMCS-I-3001/3002)
- **Repos**: monocle_integrations
- **Status** (as of 2026-12-01): In flight — item half verified done in PROD, evidence comment posted (994561); URL half blocked on the Oracle team
- **Plan**: [otcm-158835_rmcs_prod_values.plan.md](../monocle_integrations/.cursor/plans/otcm-158835_rmcs_prod_values.plan.md)

## Outcome
- Contracted-loss item half resolved before this ticket was picked up: PR #2940 (OTCM-150968, merged 2026-11-19) maps PRODUCTION → `49000008` in `_CONTRACTED_LOSS_ITEM_NUMBERS`.
- Verified 2026-12-01 against the production pod: item `49000008` "Insurance Contracted Loss" exists with the same 17-organization assignment as dev1 (`49000000`) and TEST (`49000008`).
- Callback-URL half stays open: `WP_VALI_CUST_CONT_SOUR_DATA_CALL` 01.00.0000 is not active in production OIC (anonymous probe 404). Inert until the RMCS-I-3003 production migration — no prod FBDI call exists yet.

## What shipped
- Nothing yet. Pending: one `prod.yml`-only PR setting `rmcs_job_callback_url` (blocked on the Oracle team's prod OIC deployment).

## Decisions
### Functional clarifications (Q&A)
1. Post evidence comment on the ticket? → Prepare it: value already configured and exists in prod, with evidences (user, chat, 2026-12-01; posted 2026-12-01 as comment 994561 after the user trimmed the draft to the verdict paragraph; draft `tickets/OTCM-158835/comment_draft_item_evidence.md`).
2. Who carries the OIC-deployment ask? → The user asks Gabriel directly, including whether the user can run the prod OIC deployment himself; the empty URL is inert for now since there is no prod FBDI call (user, chat, 2026-12-01; Slack ask drafted in `tickets/OTCM-158835/comment_draft_oic_promote.md`, naming `WP_VALI_CUST_CONT_SOUR_DATA_CALL` 1.0 with the 200/404 `?wsdl` probe evidence).
3. How to implement the URL half? → Single `prod.yml`-only PR after re-probing the endpoint; keep the record in the plan + projects.md (user, chat, 2026-12-01).

### Design decisions (ours)
1. Keep the item in code (`_CONTRACTED_LOSS_ITEM_NUMBERS`), not back into YAML — PR #2940 deliberately removed the setting; the ticket's "prod.yml" framing is outdated (assumption A1, unflagged).
2. Don't edit the mapping sheet's "Production # TBD"; the ticket comment hands functional the confirmed value (assumption A2, unflagged).
3. No verification panel or PR split — one externally-supplied config value, no design decision (assumption A3, unflagged).

## Evidence
- 2026-12-01, PROD pod (`fa-evdi-saasfaprod1`, GLOBAL_NAME `IADLSR_F`; TEST `USANRCAN_F`, dev1 `USAHFQKJ_F`), read-only, principal `WP_SCP_INTEGRATION_USER`:
  - `49000008` "Insurance Contracted Loss", `INVENTORY_ITEM_ID` 100000196361033, 17 orgs; org-name list identical across the three pods.
  - OIC runtime probe: stage `?wsdl` → 200; prod → 404 (integration not active).
- Jira evidence comment 994561, posted 2026-12-01 (`tickets/OTCM-158835/comment_draft_item_evidence.md`; the user trimmed it to the verdict paragraph before posting).

## Test data
- None — master-data lookups only (items 49000000/49000008 across pods). Reproduction SQL in the plan and the comment draft.

## Open items
- Production callback URL: blocked on the Oracle team deploying + activating `WP_VALI_CUST_CONT_SOUR_DATA_CALL` 01.00.0000 in production OIC. Gate 3 is 2026-12-10 (Roosevelt M15).
- Promotion: PR [#1047](https://github.com/WarbyParker/oracle-integration-cloud/pull/1047) author rebased it 2026-12-01 (RMCS row moved to `OIC/Lookups/prod/` after main's per-env lookup split) and asks for an approval; his sequence: promote + update lookup, configure the `Generic SOAP Trigger for RMCS` connection in prod, then set `rmcs_job_callback_url`. Post-rebase checks: .iar unchanged (flow still identical to live stage), CSV row well-formed, PR mergeable.
- Promotion prerequisites inside prod OIC (console check): connections `GENERI_SOAP_TRIGGE_FOR_RMCS` + `WP_MONOCL_INTEGR_AWS_LAMBDA` (prod Lambda), and the PROD lookup row in `WP_CMN_INT_UTIL_LKP`. Full checklist in the plan's "Promotion path" section.
- When supplied: re-probe the endpoint, open the `prod.yml` PR, post a short follow-up comment.

## Artifacts
- Plan: `monocle_integrations/.cursor/plans/otcm-158835_rmcs_prod_values.plan.md`
- Comment draft (item evidence, posted as 994561): `tickets/OTCM-158835/comment_draft_item_evidence.md`
- Slack message draft (OIC promote ask to Gabriel): `tickets/OTCM-158835/comment_draft_oic_promote.md`
- Roosevelt findings: https://warbyparker.atlassian.net/wiki/spaces/Argon/pages/10694721540/ (V17, M15)
- Related: OTCM-150968 (Done; same two values pre-migration), PR #2940, OTCM-129773 (OIC callback build)
