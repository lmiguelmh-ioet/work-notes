# OTCM-151536 — FUSION-SCM-MCP: MCP for Oracle Fusion ERP, SCM module

- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-151536 (draft + Impediment, blocked by spike OTCM-151549; flag is Luis/Gabriel's to clear)
- **RICE**: — (MCP work, no RICE; epic OTCM-158710)
- **Repos**: WarbyParker/monocle-mcp
- **Status** (as of 2026-12-18): In flight — PRs 1–2 **merged** (#66, #72), PRs 3–6 open (#73, #76, #81, #82 — native stack #74, bases verified), PR 7 next (dev1 side unblocked), PR 8 gated on Tony's stage registration
- **Plan**: [otcm-151536_fusion_scm_mcp_3b333cb1.plan.md](/Users/luis.mamani/projects/ioet/monocle_integrations/.cursor/plans/otcm-151536_fusion_scm_mcp_3b333cb1.plan.md) (archive: projects.fusion_scm_mcp.OTCM-151536.plan.md)

## Outcome

- SCM capability ships as `scm_*` tools inside the ONE existing monocle-mcp server, mirroring how the OIC tools were built. No new app, image, canary, hostname, Access app, or CI job.
- Per-module IDCS audience separation preserved structurally: own client, scope, config section, and session store for SCM. A supply-chain session can never serve a finance tool later.
- PR 1 (config foundation) and PR 2 (Fusion client base) merged. PR 4 wires the section into the app, but registers no SCM tools, so runtime behavior is unchanged until PR 5.

## What shipped

- PR [#66](https://github.com/WarbyParker/monocle-mcp/pull/66) `[OTCM-151536] Add the fusion_scm config section with the dev1 client values` — **MERGED** 2026-12-17 (squash `f057468`, branch deleted). `IdcsConfig` Protocol, `FusionOracleConfig`, optional `Settings.fusion_scm`, `WP_FUSION_SCM_REDIRECT_URI` override, `IdcsClient` narrowed, dev.yml `fusion_scm` section. Review updates: `bec8a65` (dev callback default → port 8040) and `3e0e215` (compose tracks `MONOCLE_PORT`, Bugbot fix).
- PR [#72](https://github.com/WarbyParker/monocle-mcp/pull/72) `[OTCM-151536] Add the origin-locked Fusion bearer auth, routes and retry policy` — **MERGED** 2026-12-17 (squash `ddb6040` via the async merge API; branch auto-deleted). `common/src/clients/fusion/`: `FusionError` taxonomy, `FusionRoute`, `RetryPolicy`, `FusionBearerAuth`, `FusionStub`; mirrors `common/src/clients/oic/`. Review updates: `6ca1973` (error bodies read `o:errorDetails` first, bounded plain-text fallback) and `e89a395` (docstring).
- PR [#73](https://github.com/WarbyParker/monocle-mcp/pull/73) `[OTCM-151536] Add the GET-only Fusion client` — **OPEN** (enhancement label; auto-rebased onto main by GitHub after #72 merged — 2 commits, 8 files, diff clean; native stack; 100% coverage gate green, 1349 passed / 1 xfailed). `common/src/clients/fusion/_client.py`: `FusionClient` (GET-only, caller token to the configured origin only, token stripped after the call), declared `SUPPLIERS` / `PURCHASE_REQUISITIONS` routes under `/fscmRestApi/resources/11.13.18.05/`, `list_query` bounded paging (`onlyData`, limit cap 25, offset), plus the `FusionInvalidResponseError` bounded body snippet.
- PR [#76](https://github.com/WarbyParker/monocle-mcp/pull/76) `[OTCM-151536] Add the SCM OAuth route pair and session store to the app` — **OPEN** (enhancement label; stacked on #73, native stack; round-2 Light panel 5/5 SHIP; 1399 passed / 1 xfailed, 100%). Namespaced `/oauth/scm/login|callback` (+ `/oauth/oic/login` alias), `Clients` SCM surface with all-or-None guard, conditional app wiring with per-store sweepers, `_require_https` on token-bearing config URLs, cross-system login states answer 400, AGENTS.md OAuth routing standard. Ancestry-only merge `3d9a29d` kept the diff at its own 13 files after #73's rebase.
- PR [#81](https://github.com/WarbyParker/monocle-mcp/pull/81) `[OTCM-151536] Add the scm_auth_status tool` — **OPEN** (enhancement label; stacked on #76, native stack; 1539 passed / 1 xfailed, 100%). First SCM tool: reports the signed-in user's SCM session (email, Fusion host, seconds to expiry) or the `/oauth/scm/login` path. `SCM_TOOLS` tuple behind the `fusion_scm` gate; the no-section `tools/list` pin stays at the 8 OIC-era tools.
- PR [#82](https://github.com/WarbyParker/monocle-mcp/pull/82) `[OTCM-151536] Add the SCM supplier and purchase requisition read tools` — **OPEN** (enhancement label; stacked on #81, native stack; squash `9d2f9fd`, 8 files +685/−4; 1577 passed / 1 xfailed, 100%). `scm_list_suppliers` + `scm_list_purchase_requisitions` mirroring `oic_list_integrations.py`: trimmed snake_case rows from the wire's PascalCase, `list_query` clamp at 25 (test-pinned), offset paging, 8-entry typed Fusion error map, `FakeFusion` double, AGENTS.md rows. Round-1 panel caught a BLOCKER (invented requisition wire names, verified against the live dev1 describe); fixed and round-2 panel 5/5 clean (triage record at `monocle-mcp/tmp/pr6_review/triage_plan.yaml`).

## Decisions

### Functional clarifications (Q&A)

1. Q1 repo strategy → same repo as the OIC MCP server, monocle-mcp (Luis, this chat, 2026-12-11; settled as "tools in the ONE existing app" 2026-12-14).
2. Q2 scope → staged PRs mirroring the OIC series (9 PRs); dev1 client/scope from the Tony session; stage registration asked later (Luis, this chat, 2026-12-11).
3. Q3 first read set → the proven POC set: suppliers + purchase requisitions; no purchase orders, no workers (Luis, this chat, 2026-12-11).
4. Q4 IDCS registration → dev config at the dev1 client now, stage config PR after Tony's registration (Luis, this chat, 2026-12-11).
5. Q5 sequencing vs the security wrapper → mirror the OIC path; SCM tools inherit the controls from shared app/common code (Luis, this chat, 2026-12-11).
6. Q6 one server + OAuth routing → ONE MCP server; OAuth standard = namespaced per-system pairs `/oauth/<system>/login` + `/oauth/<system>/callback`, shared-callback-with-state-dispatch rejected as counterintuitive; OIC keeps live bare paths + `/oauth/oic/login` alias (Luis, this chat, 2026-12-14).

### Design decisions (ours)

1. D4 tools: `scm_auth_status`, `scm_list_suppliers`, `scm_list_purchase_requisitions`; limit clamped to 25, offset paging, trimmed fields; existing `whoami` stays shared; no `fusion_get` escape hatch.
2. D5 naming: `scm_*` tools, `common/src/clients/fusion/` (generic Fusion client, FIN reuses later), config section `fusion_scm`.
3. Deviation from the epic (recorded, Luis's call as assignee): epic OTCM-158710 says own server + Access app per module; we keep only the per-module IDCS audience separation and share the server and Access app. Epic text to be synced by Luis with Emilio.
4. Dev SCM callback default is port 8040 (PR 66 review, Johnny's question): Tony registered both localhost callbacks (8040 and 8765) on the dev1 IDCS client, so the default matches the OIC flow for uniformity. `MONOCLE_PORT` / `WP_FUSION_SCM_REDIRECT_URI` keep it configurable, and compose tracks `MONOCLE_PORT`.
5. Requisition trim drops the document number (Luis, 2026-12-18, PR 6 round-1 triage): the live dev1 describe (FA 11.13.18.05) carries `Requisition` + `RequisitionHeaderId` and no `DocumentNumber` attribute, so D4's third field was dropped rather than substituted with the unvetted `DocumentStatus`. Plan D4/PR 6 row amended; PR 7 pins `Requisition`/`RequisitionHeaderId` nullability on a populated pod (dev1 has zero requisitions).

## Evidence

- 2026-12-15, live dev1 IDCS probe (no login, GET on the authorize URL): namespaced redirect `http://127.0.0.1:8765/oauth/scm/callback` → 400 `invalid_redirect_uri` naming client `80ca07a94d124a4487e8ed61877d46dd` (tenant + client exist; redirect pending Tony's add). Legacy registered redirect `…/oauth/callback` → 200 sign-in page (client + scope chain works end-to-end).
- PR 1 gates: `make check-format` + `make check-coverage` green (949 passed, 1 xfailed, 100.00%); Light panel review 5 seats, 5 findings, all dispositioned.
- PR 2 gates: `make check-format` + full `make test-unit` + `make check-coverage` green (1302 passed, 1 xfailed, 100.00%); Light panel ×2 rounds, all findings dispositioned (triage plan at `monocle-mcp/tmp/pr2_review/triage_plan.yaml`).
- PR 3 gates: `make check-format` + `make check-coverage` green (1349 passed, 1 xfailed, 100.00%); triage plan at `monocle-mcp/tmp/pr3_review/triage_plan.yaml`.
- Pod-verified error shapes (PR 72 review, Johnny's captured bodies): a v4 JSON envelope keeps the detail in `o:errorDetails[*].detail` (top-level `title` says only "Bad Request"); some 400s answer plain text. `_errors.py` covers both.
- Review-fix round on PRs 66/72: 4-seat panel, 4× APPROVE (the requirements seat independently reproduced both captured pod bodies); reports at `/tmp/otcm151536_fix_review/panels/round1/`.
- PR 4 gates: `make check-format` + `make check-coverage` green (1399 passed, 1 xfailed, 100.00%); Light panel round 2, 5/5 SHIP, 4 NITs fixed same round (triage plan at `monocle-mcp/tmp/pr4_review/triage_plan.yaml`).
- 2026-12-17 merges: #66 (squash `f057468`) and #72 (squash `ddb6040` via `PUT /pulls/72/merge-async` — `gh pr merge` refuses native stacks). GitHub auto-rebased #73 onto main; #76 took ancestry-only merge `3d9a29d` to re-collapse its diff to 13 files.
- PR 5 gates: `make check-coverage` green (1539 passed, 1 xfailed, 100.00%).
- PR 6 gates: `make check-format` + `make check-coverage` green (1577 passed, 1 xfailed, 100.00%). Round-1 Light panel: 1 BLOCKER + 3 NITs, all dispositioned (verdicts + user calls in the triage record); round-2 Light panel 5/5 clean, two seats independently re-verified the fix against the 29,791-line dev1 describe dump and re-ran the gates.

## Test data

- dev1 Fusion pod `https://fa-evdi-dev1-saasfaprod1.fa.ocs.oraclecloud.com`, IDCS stripe `idcs-7c787f6dbe004e7fb7952a6fe3da17d5`, client `MCP Test Dev1` (`80ca07a94d124a4487e8ed61877d46dd`), FA scope `urn:opc:resource:fa:instanceid=700741357urn:opc:resource:consumer::all` — all committed in `config/dev.yml` (PR 1).
- Spike differential baseline (PR 7 comparison): service account reads suppliers 200/5 rows; Luis expects 403 or a scoped subset; requisitions baseline 0 visible.

## Open items

- PRs 5–6 (`scm_auth_status`, list tools) — both OPEN (#81, #82). PR 5's `TOOLS` is section-conditional with the no-section pin at 8; PR 6's tool schemas carry the `gt=0` floor on `limit` (PR 3 triage `_1`, landed).
- PR 3 panel follow-up — LANDED in PR 4: `_require_https` validates `fusion_base_url` / `idcs_base_url` / `oic_base_url` at the config layer.
- OIC `_plain_text` backport candidate: the Fusion `_errors.py` gained a bounded plain-text fallback its mirrored OIC sibling lacks; candidate follow-up ticket (D7 divergence, recorded during the PR 72 fix round).
- PR 7 live e2e — dev1 side unblocked: Tony registered both localhost SCM callbacks (8040 and 8765) on the dev1 client. The run also drives a deliberately invalid `q` and records the surfaced detail (plan S10 acceptance), plus the populated-pod requisition nullability check (decision 5).
- PR 8 stage config — blocked on Tony's stage client registration (stripe `idcs-b7bad0ece4ec4783904462b854ef8572`, redirect `https://monocle-mcp.stage.warby.io/oauth/scm/callback`, team users assigned).
- Ticket hygiene: draft label + Impediment flag + spike OTCM-151549 acceptance — Luis with Gabriel.

## Artifacts

- Plan: `.cursor/plans/otcm-151536_fusion_scm_mcp_3b333cb1.plan.md` in monocle_integrations (archived alongside this file).
- PR 1 description: `monocle-mcp/tmp/otcm151536_pr1_description.md`; review panel scratch: `/tmp/otcm151536_pr1_review/` (briefs, reports, IDCS probe captures).
- PR 2 description: `monocle-mcp/tmp/otcm151536_pr2_description.md`; review panel scratch: `/tmp/otcm151536_pr2_review/` (briefs, round 1–2 reports, triage verdicts).
- PR 3 description: `monocle-mcp/tmp/otcm151536_pr3_description.md`; triage plan: `monocle-mcp/tmp/pr3_review/triage_plan.yaml`.
- PR 66/72 review-fix round scratch: `/tmp/otcm151536_fix_review/` (pr66.diff, pr72.diff, round-1 panel reports).
- PR 4 description: `monocle-mcp/tmp/otcm151536_pr4_description.md`; triage plan: `monocle-mcp/tmp/pr4_review/triage_plan.yaml`; round-2 panel reports: `/tmp/pr4_review/panels/round2/`; final diff: `/tmp/pr4_review/diff.patch`.
- PR 5 description: `monocle-mcp/tmp/otcm151536_pr5_description.md`.
- PR 6 description: `monocle-mcp/tmp/otcm151536_pr6_description.md`; review record (both rounds, verdicts, user calls): `monocle-mcp/tmp/pr6_review/triage_plan.yaml`.
