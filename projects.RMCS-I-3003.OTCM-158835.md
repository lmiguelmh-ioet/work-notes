# OTCM-158835 — RMCS-I-3003: Oracle production values for the RMCS callback URL and contracted-loss item
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-158835
- **RICE**: RMCS-I-3003 (callback URL also feeds RMCS-I-3001/3002)
- **Repos**: monocle_integrations
- **Status** (as of 2026-12-02): Done — QA moved the ticket 2026-12-02. Both halves evidenced (comments 994561, 995074); URL value merged on `main`, prod runtime effect pending the next prod tag deploy; end-to-end ESS POST bounded to Gate 3 (2026-12-10)
- **Plan**: [otcm-158835_rmcs_prod_values.plan.md](../monocle_integrations/.cursor/plans/otcm-158835_rmcs_prod_values.plan.md)

## Outcome
- Contracted-loss item half resolved before this ticket was picked up: PR #2940 (OTCM-150968, merged 2026-11-19) maps PRODUCTION → `49000008` in `_CONTRACTED_LOSS_ITEM_NUMBERS`.
- Verified 2026-12-01 against the production pod: item `49000008` "Insurance Contracted Loss" exists with the same 17-organization assignment as dev1 (`49000000`) and TEST (`49000008`).
- Callback-URL half resolved 2026-12-02: the integration was promoted and activated in prod OIC on 2026-12-01, the prod value merged in PR #3009, and anonymous probes verified the listener serves (comment 995074).
- The authenticated ESS POST path stays untested until Gate 3 (2026-12-10), owned by the Oracle functional team; QA verification belongs to the QA team.

## What shipped
- monocle PR [#3009](https://github.com/WarbyParker/monocle_integrations/pull/3009) — sets `rmcs_job_callback_url` in `_config/prod.yml` (merged 2026-12-02; prod runtime effect pending the next prod tag deploy).
- oracle-integration-cloud PR [#1242](https://github.com/WarbyParker/oracle-integration-cloud/pull/1242) — declares the callback integration active in the OIC environment files (merged 2026-12-02).
- Prod OIC promotion of `WP_VALI_CUST_CONT_SOUR_DATA_CALL` 01.00.0000 (manual, 2026-12-01) plus the prod `WP_CMN_INT_UTIL_LKP` row mapping the callback to `rmcs/job-completion-verification`.

## Decisions
### Functional clarifications (Q&A)
1. Post evidence comment on the ticket? → Prepare it: value already configured and exists in prod, with evidences (user, chat, 2026-12-01; posted 2026-12-01 as comment 994561 after the user trimmed the draft to the verdict paragraph; draft `tickets/OTCM-158835/comment_draft_item_evidence.md`).
2. Who carries the OIC-deployment ask? → The user asks Gabriel directly, including whether the user can run the prod OIC deployment himself; the empty URL is inert for now since there is no prod FBDI call (user, chat, 2026-12-01; Slack ask drafted in `tickets/OTCM-158835/comment_draft_oic_promote.md`, naming `WP_VALI_CUST_CONT_SOUR_DATA_CALL` 1.0 with the 200/404 `?wsdl` probe evidence).
3. How to implement the URL half? → Single `prod.yml`-only PR after re-probing the endpoint; keep the record in the plan + projects.md (user, chat, 2026-12-01).
4. Emulate an ESS `onJobCompletion` POST to test receipt? → No: the SAML identity cannot be substituted, and a prod POST risks a faulted instance and OEH ticket noise (user, chat, 2026-12-02).
5. Post the run-evidence comment? → Yes, prod-only evidence, with the two curl traces uploaded as ticket attachments first (user, chat, 2026-12-02; posted 2026-12-02 as comment 995074).

### Design decisions (ours)
1. Keep the item in code (`_CONTRACTED_LOSS_ITEM_NUMBERS`), not back into YAML — PR #2940 deliberately removed the setting; the ticket's "prod.yml" framing is outdated (assumption A1, unflagged).
2. Don't edit the mapping sheet's "Production # TBD"; the ticket comment hands functional the confirmed value (assumption A2, unflagged).
3. No verification panel or PR split — one externally-supplied config value, no design decision (assumption A3, unflagged).
4. Metadata-degree verification only — anonymous `?wsdl` GETs are the only read-only exercise of the listener before Gate 3; no POST attempt.

## Evidence
- 2026-12-01, PROD pod (`fa-evdi-saasfaprod1`, GLOBAL_NAME `IADLSR_F`; TEST `USANRCAN_F`, dev1 `USAHFQKJ_F`), read-only, principal `WP_SCP_INTEGRATION_USER`:
  - `49000008` "Insurance Contracted Loss", `INVENTORY_ITEM_ID` 100000196361033, 17 orgs; org-name list identical across the three pods.
  - OIC runtime probe: stage `?wsdl` → 200; prod → 404 (integration not active).
- Jira evidence comment 994561, posted 2026-12-01 (`tickets/OTCM-158835/comment_draft_item_evidence.md`; the user trimmed it to the verdict paragraph before posting).
- 2026-12-02, prod OIC (`oic-prod-axhxufzsltne-ia.integration.us-ashburn-1.ocp.oraclecloud.com`), anonymous read-only:
  - `?wsdl` on the integration URL and on the configured `_pt` URL → HTTP 200, WSDL 19,454 bytes each (14:50:30–14:50:32 UTC; UTC-stamped curl traces attached to the ticket).
  - Prod lookup row 112 `RMCS-VALIDATE-CUSTOMER-CONTRACT-SOURCE-DATA-CALLBACK` → `rmcs/job-completion-verification`; live export verified identical 2026-12-02 09:10 UTC.
  - `_config/prod.yml:24` on monocle `main` holds the prod `_pt` URL (PR #3009).
- Jira run-evidence comment 995074, posted 2026-12-02 (`tickets/OTCM-158835/comment_draft_callback_qa_evidence.md`; attachments 376759/376760).

## Test data
- None — master-data lookups only (items 49000000/49000008 across pods). Reproduction SQL in the plan and the comment draft.

## Open items
- Prod runtime effect of the merged `rmcs_job_callback_url`: waits for the next monocle prod tag deploy.
- Gate 3 (2026-12-10): the first real ESS `onJobCompletion` POST exercises the callback end-to-end (Boundary B1; owner: Oracle functional team). QA verification belongs to the QA team.

## Artifacts
- Plan: `monocle_integrations/.cursor/plans/otcm-158835_rmcs_prod_values.plan.md`
- Comment draft (item evidence, posted as 994561): `tickets/OTCM-158835/comment_draft_item_evidence.md`
- Slack message draft (OIC promote ask to Gabriel): `tickets/OTCM-158835/comment_draft_oic_promote.md`
- Comment draft (callback run evidence, posted as 995074): `tickets/OTCM-158835/comment_draft_callback_qa_evidence.md`
- Evidence pack (curl traces, also attached to the ticket): `tickets/OTCM-158835/evidence_pack_callback/`
- PRs: monocle [#3009](https://github.com/WarbyParker/monocle_integrations/pull/3009), oracle-integration-cloud [#1242](https://github.com/WarbyParker/oracle-integration-cloud/pull/1242) and [#1047](https://github.com/WarbyParker/oracle-integration-cloud/pull/1047)
- Roosevelt findings: https://warbyparker.atlassian.net/wiki/spaces/Argon/pages/10694721540/ (V17, M15)
- Related: OTCM-150968 (Done; same two values pre-migration), PR #2940, OTCM-129773 (OIC callback build)
