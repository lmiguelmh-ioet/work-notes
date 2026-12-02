# OTCM-158835 — Oracle production values for the RMCS callback URL and contracted-loss item

## Context

- Ticket: https://warbyparker.atlassian.net/browse/OTCM-158835 (Story, Minor; reporter Gabriel Viera; assignee Luis Mamani; created 2026-11-12).
- Source: Roosevelt Gate 1 findings **V17** and **M15** ([Confluence](https://warbyparker.atlassian.net/wiki/spaces/Argon/pages/10694721540/)). V17 (owner: Oracle team): "Oracle PROD values for monocle: `rmcs_job_callback_url`, and `rmcs_contracted_loss_item_number`". M15 is a Gate 3 (Thu Dec 10) item.
- Sibling ticket: **OTCM-150968** (Done) tracked the same two values before the RMCS-I-3003 production migration. Its item half shipped in [PR #2940](https://github.com/WarbyParker/monocle_integrations/pull/2940) (merged 2026-11-19); its URL half was explicitly deferred ("stays empty until the production OIC callback integration is deployed").
- The OIC callback integration `WP_VALI_CUST_CONT_SOUR_DATA_CALL` (01.00.0000) was built on test OIC under OTCM-129773 (Done). It is Oracle-team-owned; it is not version-controlled in `oracle-integration-cloud`.

## Discovery findings (2026-12-01)

**Item half — already resolved; verified against the production pod.**

- The ticket's premise ("prod holds dev1's 49000000") was true on 2026-11-12. PR #2940 moved the value to `_CONTRACTED_LOSS_ITEM_NUMBERS` keyed by `Environment` in `_wp_rmcs_i_3003_contract_creation.py` (PRODUCTION → `49000008`, STAGING → `49000008`, DEVELOPMENT/OTT → `49000000`) and removed the `rmcs_contracted_loss_item_number` YAML setting.
- Verified 2026-12-01 on the production pod (`fa-evdi-saasfaprod1`, GLOBAL_NAME `IADLSR_F`; TEST = `USANRCAN_F`, dev1 = `USAHFQKJ_F`), read-only, principal `WP_SCP_INTEGRATION_USER`:
  - `49000008` "Insurance Contracted Loss" exists, `INVENTORY_ITEM_ID` 100000196361033, assigned in 17 organizations.
  - The 17 organization names are identical across PROD (49000008), TEST (49000008) and dev1 (49000000), `WARBY_ITEM_MASTER_ORG` included — OTCM-150968's AC verbatim.
- **No code change needed for this half.**

**URL half — still open, blocked on the Oracle team.**

- `monocle_integrations/_config/prod.yml` holds `rmcs_job_callback_url: ""` with the TODO.
- Anonymous runtime probe 2026-12-01: stage endpoint answers `?wsdl` **200**; the prod equivalent answers **404** ("no currently active integrations serving …/WP_VALI_CUST_CONT_SOUR_DATA_CALL/1.0/…"). The integration is **not active in production OIC** as of 2026-12-01.
- The URL exists only after the Oracle team deploys + activates the integration in production OIC. Expected shape (same path as stage, per OTCM-150968; host matches `purge_cycle_count_callback_url`): `https://oic-prod-axhxufzsltne-ia.integration.ocp.oraclecloud.com:443/ic/ws/integration/v1/flows/soap/WP_VALI_CUST_CONT_SOUR_DATA_CALL/1.0/ESSWebServiceCallback_RMCSReceiveJobCompletion_REQUEST_pt` — the Oracle team supplies the value; re-probe to confirm before writing it.
- Inert until the RMCS-I-3003 production migration: no production FBDI call exists yet, so the empty value harms nothing today (user decision 2026-12-01).

**Promotion path (discovered 2026-12-01).**

- The integration IS version-controlled after all — in open PR [oracle-integration-cloud #1047](https://github.com/WarbyParker/oracle-integration-cloud/pull/1047) (OTCM-129773, open since 2026-08-03): the `01.00.0000` .iar plus a `WP_CMN_INT_UTIL_LKP.csv` row scoped PROD → monocle endpoint `rmcs/job-completion-verification`.
- IAR comparison (PR copy vs live stage archive, 2026-12-01): the flow definition (`PROJECT-INF/project.xml`) is **byte-identical**; only the embedded lookup snapshot (live is newer) and export metadata (state, OIC 26.07→26.10) differ. Either file imports the same flow; a fresh stage export is still preferred.
- Live stage dependencies (design-time API): SOURCE `GENERI_SOAP_TRIGGE_FOR_RMCS` (generic SOAP trigger), TARGET `WP_MONOCL_INTEGR_AWS_LAMBDA` (REST → monocle Lambda; env-specific URL+auth), TARGET `PRESEEDED_COLLOCATED_CONN_1741` (preseeded common error handler), lookup `WP_CMN_INT_UTIL_LKP`. No certificates, libraries, agents, or schedule.
- The trigger connection's WSDL URL (dev1's `esswebservice?WSDL=ESSWebServiceAbstract.wsdl` on stage) is a design-time contract source — verified 2026-12-01 by a 3-investigator panel (Oracle docs, anonymous runtime probes, design model; unanimous). Runtime proof: OIC serves its own rewritten contract (renamed portType, OIC `soap:address`, XSD re-hosted on the OIC host, zero pod references) while the abstract WSDL has no service section at all; the bare endpoint rejects anonymous calls 401 naming the SAML-derived OWSM policy, so the connection's security IS runtime-enforced even though the URL is not dialed. The URL feeds only Test/Refresh-Metadata/reactivation; the persisted contract still validates inbound SOAPAction. A WSDL-upload alternative exists verbatim in the docs ("Click Upload, then click Browse") — URL-over-upload is the sane default for an Oracle-owned contract that changes with quarterly updates. Oracle's own ESS-callback recipe prescribes exactly this pattern (SAML trigger + abstract WSDL) for FBDI job-completion callbacks.
- Promotion checklist: fresh stage export → verify the two named connections + the PROD lookup row exist in prod OIC (console check; our OAuth client 401s on the prod design host) → import → activate → re-probe → the `prod.yml` PR below.
- 2026-12-01: the user asked PR #1047's author for feedback before promoting.

## Phase 0 — Questions (exact texts + response history)

### Open

(none)

### Resolved

#### Q1 — Post the status/evidence comment on OTCM-158835?

- **Presented 2026-12-01 (verbatim):** "Context: the item half is verifiably done; the URL half is blocked on a third party. Question: may I post a comment on the ticket with (a) the prod-pod evidence closing the item half (49000008, 17 identical orgs, PR #2940 reference), (b) the prod-OIC 404 probe showing the callback integration is not yet active, and (c) the ask: deploy + activate `WP_VALI_CUST_CONT_SOUR_DATA_CALL` 01.00.0000 in prod OIC and supply the production endpoint URL? I'd show you the exact comment text first. Why it matters: it converts the ticket from "waiting on values" into an explicit, evidence-backed ask — and it closes the loop on the Roosevelt V17/M15 findings. Where to ask: right here; the comment goes on OTCM-158835."
- **ANSWERED 2026-12-01 (user):** "Q1 prepare a comment indicating that the value is already configured and exist in prod including the evidences"
- Outcome: comment posted 2026-12-01 as [comment 994561](https://warbyparker.atlassian.net/browse/OTCM-158835?focusedCommentId=994561) (user trimmed the draft to the verdict paragraph before posting).

#### Q2 — Who carries the deployment ask to the Oracle team?

- **Presented 2026-12-01 (verbatim):** "Context: Gabriel Viera is the ticket reporter and raised it from the Roosevelt findings; V17 names "Oracle team" as who has to move. Johnny Coral (ioet) built the integration on test OIC (OTCM-129773). Question: tag Gabriel in the ticket comment to route it (default), or do you prefer to carry it yourself / name a specific Oracle-team contact or Slack channel? Why it matters: the URL half cannot start until the right owner sees the ask; Gate 3 is Dec 10 and M15 is a Gate 3 item."
- **ANSWERED 2026-12-01 (user):** "Q2 so what is missing is deploy the OIC integration in prod I will ask him if I can do that, will be inert for now as there is no fbdi call yet"
- Outcome: the user carries the ask to Gabriel directly (including whether the user can perform the prod OIC deployment). No comment-based ask needed. The empty URL is accepted as inert until the RMCS-I-3003 production migration. Slack ask drafted (`tickets/OTCM-158835/comment_draft_oic_promote.md`); the user then asked PR #1047's author for feedback before promoting (2026-12-01).

#### Q3 — Plan for when the URL arrives — OK?

- **Presented 2026-12-01 (verbatim):** "Context: the remaining code change is trivial. Question: single `prod.yml`-only PR on branch `OTCM-158835-...`, title `[OTCM-158835] Set the production RMCS job callback URL`, after re-probing the prod endpoint to confirm it no longer 404s. Confirm? Why it matters: keeps the ticket's implementation to one reviewed, revertable config line."
- **ANSWERED 2026-12-01 (user):** "Q3 create the plan, simple as it is, the plan and projects.md is what keep record of things we've done (dont forget to record these Qs, As)"
- Outcome: this plan + the ticket-scoped project note + the `projects.md` card.

### Standalone assumptions (presented 2026-12-01; not flagged by the user — accepted)

- **A1** — The item stays in code (`_CONTRACTED_LOSS_ITEM_NUMBERS`), not back into `prod.yml`; PR #2940 deliberately removed the YAML setting, so the ticket description's "`prod.yml`" framing is outdated.
- **A2** — We don't edit the mapping sheet's "Production # TBD" cell; the functional team owns it. The ticket comment gives them the confirmed value to fill in.
- **A3** — No verification panel or multi-PR split is warranted: there is no design decision here, just one externally-supplied config value.

### Back-and-forth log

- 2026-12-01 — Discovery: ticket + Confluence findings V17/M15 read; git history (PR #2940 / OTCM-150968); prod pod queries (identity, item, orgs); prod OIC anonymous probe (404); Slack + Jira searches (no existing prod-values discussion; OTCM-150968 landscape).
- 2026-12-01 — Q1–Q3 + A1–A3 presented; user answered same day (see above).
- 2026-12-01 — Evidence comment posted (994561); Slack ask to Gabriel drafted (`comment_draft_oic_promote.md`).
- 2026-12-01 — Stage design-time API (OAuth + redirect-follow): display name "WP Validate Customer Contract Source Data Callback", ACTIVATED; dependency inventory (2 connections + preseeded error handler + `WP_CMN_INT_UTIL_LKP`); WSDL shows the single `onJobCompletion` operation — the `?wsdl` URL is metadata only, the configured URL is the `_pt` port.
- 2026-12-01 — Found PR #1047 (the .iar + PROD lookup row); compared its .iar against a live stage archive: flow identical, snapshot/metadata only differ.
- 2026-12-01 — User asked PR #1047's author for feedback before promoting.

## Implementation

One PR, blocked until the production callback URL exists (Oracle team deploys + activates `WP_VALI_CUST_CONT_SOUR_DATA_CALL` 01.00.0000 in production OIC and supplies the endpoint).

1. Re-probe the prod endpoint anonymously (`?wsdl`); proceed only when it no longer returns 404.
2. Edit `monocle_integrations/_config/prod.yml`: set `rmcs_job_callback_url` to the supplied URL and remove the TODO comment. No other environment changes (dev/stage/ott untouched per OTCM-150968).
3. Fast checks: the settings unit tests parse every env yml (`_settings_unit_test.py`); no test pins this value. Full unit suite + coverage gate before push per `pr-workflow`.
4. Evidence: add a short follow-up comment on OTCM-158835 (probe now 200 + the PR link).

## PR breakdown (≤ ~400 changed lines each)

| PR | Repo | Contents | Est. lines | Depends on |
|---|---|---|---|---|
| `[OTCM-158835] Set the production RMCS job callback URL` | monocle_integrations | `prod.yml`: set `rmcs_job_callback_url`, drop TODO | ~2 | Oracle team deploys + activates the integration in prod OIC and supplies the URL |

Sequencing: inert until the dependency lands; no feature flag needed (the value is consumed only when an import job runs, and RMCS-I-3003 has no production FBDI call yet).

## QA test-scenario matrix (requirement-traceable)

| Scenario | Requirement (source) | Setup / run | Expected | Evidence |
|---|---|---|---|---|
| S1 — PROD master-data verification | Ticket: production contracted-loss item supplied (not dev1/stage-copied) | Read-only pod queries (2026-12-01, PROD `IADLSR_F`) | 49000008 exists in PROD, same 17 orgs as dev1/TEST | Done — verification comment on OTCM-158835 (draft `comment_draft_item_evidence.md`) |
| S2 — callback URL set | Ticket + OTCM-150968: `prod.yml` holds the production callback URL, no TODO | After Oracle-team deployment: re-probe endpoint, then config PR | Probe answers non-404; `prod.yml` holds the supplied URL | Probe output + PR link in a follow-up ticket comment |
| S3 — first prod callback (Boundary) | OTCM-150968 AC: the first production import job completion reaches the production callback integration | At the RMCS-I-3003 production migration (other ticket) | ESS completion calls the OIC callback | Owner: the RMCS-I-3003 prod migration track; out of scope here |
| S4 — config regression | House: every env yml parses into `Settings` | `make test-unit` (settings tests) pre-push | Green | PR checks |

## QA / functional back-and-forth (post-implementation)

- 2026-12-01 — PR #1047 author (answering the user's feedback ask): he rebased the PR and fixed conflicts; asks for an approval. His stated sequence: promote the integration to prod + update the lookup; configure the `Generic SOAP Trigger for RMCS` connection in prod; once the integration is active, set `rmcs_job_callback_url` in monocle `prod.yml`. Matches the promotion checklist above.
- 2026-12-01 — Post-rebase verification of #1047 (head `660896f52`, mergeState CLEAN): the .iar is byte-identical to the pre-rebase copy (sha `8d8a482…`), so the flow-identical-to-live-stage verdict stands; the RMCS row moved to `OIC/Lookups/prod/WP_CMN_INT_UTIL_LKP.csv` (main split the lookups per env — the conflict source) and is well-formed (53 fields = header).

## Risks / open items

- URL half blocked on the Oracle team (prod OIC deployment + activation). Gate 3 is 2026-12-10 (M15). Pending: PR #1047 author's feedback (asked 2026-12-01).
- Promotion prerequisites inside prod OIC (verify in the console; our OAuth client 401s on the prod design host): connections `GENERI_SOAP_TRIGGE_FOR_RMCS` and `WP_MONOCL_INTEGR_AWS_LAMBDA` (pointing at the prod Lambda), and the PROD-scoped `RMCS-VALIDATE-CUSTOMER-CONTRACT-SOURCE-DATA-CALLBACK` row in `WP_CMN_INT_UTIL_LKP`.
- If the supplied URL differs from the expected stage-path shape, verify against the OIC console before writing it.
- Authenticated prod OIC REST was not usable from our OAuth client (307 → 401 on the design host); the anonymous runtime probe is the verification path.
