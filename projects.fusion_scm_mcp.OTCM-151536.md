# OTCM-151536 — FUSION-SCM-MCP: MCP for Oracle Fusion ERP, SCM module

- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-151536 (draft + Impediment, blocked by spike OTCM-151549; flag is Luis/Gabriel's to clear)
- **RICE**: — (MCP work, no RICE; epic OTCM-158710)
- **Repos**: WarbyParker/monocle-mcp
- **Status** (as of 2026-12-16): In flight — PRs 1–2 open, PRs 3–6 ahead, PR 7 gated on Tony's dev1 redirect add, PR 8 gated on Tony's stage registration
- **Plan**: [otcm-151536_fusion_scm_mcp_3b333cb1.plan.md](/Users/luis.mamani/projects/ioet/monocle_integrations/.cursor/plans/otcm-151536_fusion_scm_mcp_3b333cb1.plan.md) (archive: projects.fusion_scm_mcp.OTCM-151536.plan.md)

## Outcome

- SCM capability ships as `scm_*` tools inside the ONE existing monocle-mcp server, mirroring how the OIC tools were built. No new app, image, canary, hostname, Access app, or CI job.
- Per-module IDCS audience separation preserved structurally: own client, scope, config section, and session store for SCM. A supply-chain session can never serve a finance tool later.
- PR 1 (config foundation) and PR 2 (Fusion client base) open; nothing reads the section or imports the package yet, so no runtime behavior changes anywhere.

## What shipped

- PR [#66](https://github.com/WarbyParker/monocle-mcp/pull/66) `[OTCM-151536] Add the fusion_scm config section with the dev1 client values` — **OPEN** (enhancement label; panel-reviewed pre-opening; 100% coverage gate green). `IdcsConfig` Protocol, `FusionOracleConfig`, optional `Settings.fusion_scm`, `WP_FUSION_SCM_REDIRECT_URI` override, `IdcsClient` narrowed, dev.yml `fusion_scm` section.
- PR [#72](https://github.com/WarbyParker/monocle-mcp/pull/72) `[OTCM-151536] Add the origin-locked Fusion bearer auth, routes and retry policy` — **OPEN** (enhancement label; two Light panel rounds pre-opening, all findings dispositioned; 100% coverage gate green). `common/src/clients/fusion/`: `FusionError` taxonomy, `FusionRoute`, `RetryPolicy`, `FusionBearerAuth`, `FusionStub`; mirrors `common/src/clients/oic/`.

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

## Evidence

- 2026-12-15, live dev1 IDCS probe (no login, GET on the authorize URL): namespaced redirect `http://127.0.0.1:8765/oauth/scm/callback` → 400 `invalid_redirect_uri` naming client `80ca07a94d124a4487e8ed61877d46dd` (tenant + client exist; redirect pending Tony's add). Legacy registered redirect `…/oauth/callback` → 200 sign-in page (client + scope chain works end-to-end).
- PR 1 gates: `make check-format` + `make check-coverage` green (949 passed, 1 xfailed, 100.00%); Light panel review 5 seats, 5 findings, all dispositioned.
- PR 2 gates: `make check-format` + full `make test-unit` + `make check-coverage` green (1302 passed, 1 xfailed, 100.00%); Light panel ×2 rounds, all findings dispositioned (triage plan at `monocle-mcp/tmp/pr2_review/triage_plan.yaml`).

## Test data

- dev1 Fusion pod `https://fa-evdi-dev1-saasfaprod1.fa.ocs.oraclecloud.com`, IDCS stripe `idcs-7c787f6dbe004e7fb7952a6fe3da17d5`, client `MCP Test Dev1` (`80ca07a94d124a4487e8ed61877d46dd`), FA scope `urn:opc:resource:fa:instanceid=700741357urn:opc:resource:consumer::all` — all committed in `config/dev.yml` (PR 1).
- Spike differential baseline (PR 7 comparison): service account reads suppliers 200/5 rows; Luis expects 403 or a scoped subset; requisitions baseline 0 visible.

## Open items

- PRs 3–6 (`FusionClient`, OAuth routes, tools) — no external dependency; PR 3 at panel triage.
- PR 3 panel follow-up for PR 4: validate `https` on the Fusion base URL at the config layer when wiring the client (client itself is scheme-agnostic, mirroring `OicClient`; an `http://` wiring would send the caller bearer token plaintext). Also: PR 6 tool schemas confirm the `gt=0` floor on `limit` (PR 3 triage `_1`).
- PR 7 live e2e — blocked on Tony adding `http://127.0.0.1:8765/oauth/scm/callback` to the dev1 client's redirect list (Luis's ask to send).
- PR 8 stage config — blocked on Tony's stage client registration (stripe `idcs-b7bad0ece4ec4783904462b854ef8572`, redirect `https://monocle-mcp.stage.warby.io/oauth/scm/callback`, team users assigned).
- Ticket hygiene: draft label + Impediment flag + spike OTCM-151549 acceptance — Luis with Gabriel.

## Artifacts

- Plan: `.cursor/plans/otcm-151536_fusion_scm_mcp_3b333cb1.plan.md` in monocle_integrations (archived alongside this file).
- PR 1 description: `monocle-mcp/tmp/otcm151536_pr1_description.md`; review panel scratch: `/tmp/otcm151536_pr1_review/` (briefs, reports, IDCS probe captures).
- PR 2 description: `monocle-mcp/tmp/otcm151536_pr2_description.md`; review panel scratch: `/tmp/otcm151536_pr2_review/` (briefs, round 1–2 reports, triage verdicts).
