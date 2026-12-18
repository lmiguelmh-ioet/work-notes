---
name: OTCM-151536 Fusion SCM MCP
overview: "Implement OTCM-151536 inside the ONE existing monocle-mcp server (apps/mcp_server), exactly how the OIC capability was built: a GET-only origin-locked Fusion client in common, a second PKCE login (own IDCS client/scope/session store) with its own namespaced routes /oauth/scm/login + /oauth/scm/callback, and three new tools — scm_auth_status, scm_list_suppliers, scm_list_purchase_requisitions — in ~7 code PRs plus a stage config PR gated on Tony's registration."
todos:
  - id: pr1-config
    content: "PR 1: Add fusion_scm config section with dev1 values; IdcsClient takes narrow IdcsConfig"
    status: completed
  - id: pr2-fusion-auth
    content: "PR 2: Add common/src/clients/fusion bearer auth, errors, retry, routes (origin-locked)"
    status: pending
  - id: pr3-fusion-client
    content: "PR 3: Add GET-only FusionClient (FA version, suppliers/purchaseRequisitions routes, bounded limit/offset)"
    status: pending
  - id: pr4-scm-login
    content: "PR 4: Add /oauth/scm/login + /oauth/scm/callback (+ /oauth/oic/login alias), second session store + sweeper, Clients extension, conditional app wiring"
    status: pending
  - id: pr5-auth-status
    content: "PR 5: Add the scm_auth_status tool"
    status: pending
  - id: pr6-scm-tools
    content: "PR 6: Add scm_list_suppliers and scm_list_purchase_requisitions tools + AGENTS.md"
    status: pending
  - id: pr7-local-e2e
    content: "PR 7: Docs + live dev1 e2e (login, suppliers differential) with ticket evidence — gated on Tony's dev1 redirect add"
    status: pending
  - id: pr8-stage-config
    content: "PR 8: Stage fusion_scm config at registered stage client — gated on Tony's stage registration"
    status: pending
isProject: false
---

# OTCM-151536 — MCP for Oracle Fusion ERP, SCM module

## Overview

Add the Fusion SCM capability to the **one existing MCP server, monocle-mcp** — exactly how the OIC capability was built (OTCM-158442, 9 PRs): new tools on `apps/mcp_server`, a new GET-only client in `common/src/clients/`, and a second per-user PKCE login with its own IDCS client, scope, and session store. Authorization is the caller's own IDCS token (auth-code + PKCE, public client, Okta sign-in) — never monocle's shared integration account. First tools: `scm_auth_status`, `scm_list_suppliers`, `scm_list_purchase_requisitions`. The dev1 IDCS client already exists (`MCP Test Dev1`, `80ca07a94d124a4487e8ed61877d46dd`); stage registration comes later from Tony.

Phase 2.5 verification panel **skipped**: the design mirrors a pattern already running in stage (monocle-mcp's OIC tools) — the remaining work is a faithful mirror, not a novel design.

**Deviation from the epic (recorded, user's call as assignee)**: [OTCM-158710](https://warbyparker.atlassian.net/browse/OTCM-158710) says "each is its own MCP server, its own Cloudflare Access application, and its own IDCS audience". This plan keeps the security property that matters — a separate IDCS audience per module (own client/scope/token store, so a supply-chain session cannot call finance tools) — while dropping the separate server and Access app. The epic text should be synced at some point (Luis, with Emilio).

## Design decisions

- **D1** — Code placement mirrors OIC: SCM tools live in `apps/mcp_server/src/tools/`, the Fusion client in `common/src/clients/fusion/`, the login routes in the existing `apps/mcp_server/src/oauth.py`. No new app, no framework package, nothing relocated.
- **D2** — Config stays in the shared per-env files (`config/<region>/<env>.yml`); `Settings` gains an optional `fusion_scm` section (`idcs_base_url`, `client_id`, `scope`, `redirect_uri`, `fusion_base_url`). No own Access app: the existing monocle-mcp Access application covers the whole server. When the section is absent (stage/prod until registration), the app boots without the SCM routes and tools — the house placeholder pattern (same as `monocle.base_url`).
- **D3** — Deployment is unchanged: the SCM tools ride the existing monocle-mcp deployment and the normal `vstageN` tags. No new image, canary, hostname, or CI job — the Fusion client lives in `common/`, which the image already packages. The SCM session store is per-process exactly like the OIC one, and the deployment already carries the `CF-Connecting-IP` consistent hash (OTCM-162010) that keeps a user's calls on one pod.
- **D4** — Tools: `scm_auth_status`, `scm_list_suppliers`, `scm_list_purchase_requisitions` (limit clamped to 25, offset paging, trimmed output fields). `whoami` already exists and stays shared — no second one. No `workers` (HCM), no purchase orders (POC timed out), no `fusion_get` escape hatch — the ticket forbids arbitrary URLs.
- **D5** — Naming mirrors the OIC precedent (`oic_*` tools, `common/src/clients/oic/`): tools carry the module prefix `scm_*`; the client package is `common/src/clients/fusion/` (a generic Fusion REST client — `fscmRestApi` spans SCM and FIN resources, so OTCM-151537 reuses it with its own instance and store); the config section is `fusion_scm`; the login route is `/oauth/scm/login`. SCM tokens live in a second `OracleSessionStore` instance, so an OIC token can never serve an SCM tool and vice versa.
- **D6** — All OAuth flows follow one routing standard (see "OAuth routing standard" below): a namespaced `/oauth/<system>/login` + `/oauth/<system>/callback` pair per system, with OIC's live bare paths carried as documented legacy exceptions.
- **D7** — The Fusion client mirrors the OIC client package with Fusion naming; genuinely generic pieces (route expansion, retry-after parsing) are shared only where the move is trivially safe — default is mirror.
- **D8** — `IdcsClient` is generalized to take a narrow `IdcsConfig` (`idcs_base_url`, `client_id`, `scope`, `redirect_uri`); `OracleConfig` and the new `FusionOracleConfig` both satisfy it.

### OAuth routing standard

One namespaced route pair per system; no shared handlers. Written into `AGENTS.md` as part of PR 4:

1. **Per-system route pair**: `GET /oauth/<system>/login` + `GET /oauth/<system>/callback`, where `<system>` is the tool prefix (`scm`, `fin`, …). Each pair is bound to that system's `IdcsClient` and `OracleSessionStore` — no dispatch logic, no shared handler; a route can only ever complete its own flow.
2. **Registration**: each system's IDCS client registers its own `<base>/oauth/<system>/callback`. Adding the redirect URI is part of registering the client anyway — one ask per environment, not a recurring tax.
3. **Path shape**: everything OAuth stays under `/oauth/*` so the telemetry query-scrub (and any future middleware) matches one prefix; path segments over underscore-mangled flat names (`/oauth/scm/callback`, not `/scm_oauth_callback`); system-first shapes (`/scm/oauth/callback`) rejected — root-namespace clutter and visual collision with the `/mcp` endpoint.
4. **OIC legacy exception**: the live `/oauth/login` + `/oauth/callback` (registered on the OIC clients) stay untouched — moving them means re-registering the live stage client for zero functional gain. `/oauth/oic/login` is added as an alias (login paths are never registered at IDCS) so the convention reads uniformly; the OIC callback is not aliased.
5. **Per-system isolation**: each system has its own config section, `IdcsClient`, and `OracleSessionStore` instance; a token from one store is never attached to another system's calls.
6. **Adding a new system** = config section + store + `IdcsClient` + the `/oauth/<system>/` route pair + tools. No other system's routes or registrations change.
7. **Rejected**: one shared `/oauth/callback` with `state` dispatch (the intermediate plan) — it works and saves registrations, but a shared handler is counterintuitive: per-system pairs keep every flow self-contained and locally readable, at the price of one redirect URI per client registration. Migrating OIC to `/oauth/oic/callback` — full symmetry, but re-registering the live OIC stage client's redirect risks stage sign-ins for zero gain. One unified IDCS client for all systems — collapses the per-module audience separation the epic requires.

## Architecture after the change

```mermaid
flowchart TD
  subgraph app["apps/mcp_server (the ONE monocle-mcp server)"]
    access["CloudflareAccessMiddleware (unchanged)"]
    mcpApp["FastMCP at /mcp"]
    tools["whoami · oic_* (7) · scm_* (3 new)"]
    oauthOic["/oauth/login + /oauth/callback (OIC, unchanged) + /oauth/oic/login alias"]
    oauthScm["/oauth/scm/login + /oauth/scm/callback (new)"]
  end
  subgraph common["common/src"]
    clientsOic["clients/oic (existing)"]
    clientsFusion["clients/fusion (new): GET-only, origin-locked"]
    sessionsOic["OracleSessionStore (OIC tokens)"]
    sessionsScm["OracleSessionStore (SCM tokens)"]
    idcs["IdcsClient x2: config.oracle + config.fusion_scm"]
  end
  access --> mcpApp
  mcpApp --> tools
  tools --> clientsOic
  tools --> clientsFusion
  oauthOic --> sessionsOic
  oauthScm --> sessionsScm
  clientsOic --> sessionsOic
  clientsFusion --> sessionsScm
  clientsFusion -->|"Authorization: Bearer (user's own IDCS token)"| fusion["Fusion pod (dev1 first)"]
  clientsOic -->|"Bearer (user's OIC token)"| oic["OIC instance"]
```

## PR breakdown

All PRs land in `WarbyParker/monocle-mcp` on branches `OTCM-151536-*`. No new app, package, image, deployment, hostname, Access app, or CI job. Every PR passes `make check-format` and `make check-coverage` (100% gate) on its own.

- **PR 1** — `[OTCM-151536] Add the fusion_scm config section with the dev1 client values` — [common/src/config.py](/Users/luis.mamani/projects/ioet/monocle-mcp/common/src/config.py): `IdcsConfig` narrow base, `FusionOracleConfig` (+ `fusion_base_url`), optional `Settings.fusion_scm`, `WP_FUSION_SCM_REDIRECT_URI` override mirroring `WP_ORACLE_REDIRECT_URI`; [common/src/auth/idcs.py](/Users/luis.mamani/projects/ioet/monocle-mcp/common/src/auth/idcs.py) takes the narrow config; [config/dev.yml](/Users/luis.mamani/projects/ioet/monocle-mcp/config/dev.yml) gains the section (client `80ca07a94d124a4487e8ed61877d46dd`, stripe `idcs-7c787f6dbe004e7fb7952a6fe3da17d5`, scope `urn:opc:resource:fa:instanceid=700741357urn:opc:resource:consumer::all`, pod `https://fa-evdi-dev1-saasfaprod1.fa.ocs.oraclecloud.com`, redirect `http://127.0.0.1:8765/oauth/scm/callback` — per the routing standard; Tony adds it to the dev1 client's list, needed only for the PR 7 live run). Stage/ott/prod files untouched. ~350 lines. Depends on: nothing.
- **PR 2** — `[OTCM-151536] Add the origin-locked Fusion bearer auth, routes and retry policy` — new `common/src/clients/fusion/` (`_errors.py`, `_auth.py`, `_retry.py`, `_route.py`) mirroring [common/src/clients/oic/](/Users/luis.mamani/projects/ioet/monocle-mcp/common/src/clients/oic/_auth.py) (OIC PR #35 equivalent): bearer token loaded for `current_user.email` from the SCM session store, foreign origins refused, routes anchored to `/fscmRestApi/resources/`, Fusion error body reads `detail`/`title`. ~600 lines. Depends on: nothing (parallel with PR 1).
- **PR 3** — `[OTCM-151536] Add the GET-only Fusion client` — `FusionClient` mirroring [common/src/clients/oic/_client.py](/Users/luis.mamani/projects/ioet/monocle-mcp/common/src/clients/oic/_client.py) (OIC PR #37 equivalent): GET-only, `FA_VERSION = "11.13.18.05"`, route constants for `suppliers` and `purchaseRequisitions`, `onlyData` + bounded `limit` (25) + `offset`, auth header stripped after each attempt. ~450 lines. Depends on: PR 2.
- **PR 4** — `[OTCM-151536] Add the SCM OAuth route pair and session store to the app` — [apps/mcp_server/src/oauth.py](/Users/luis.mamani/projects/ioet/monocle-mcp/apps/mcp_server/src/oauth.py): `add_oauth_routes` gains `login_path`/`callback_path` parameters (OIC defaults unchanged, handlers byte-identical) and is mounted a second time for the SCM flow at `/oauth/scm/login` + `/oauth/scm/callback`; add `/oauth/oic/login` as an alias of the legacy `/oauth/login`; [apps/mcp_server/src/app.py](/Users/luis.mamani/projects/ioet/monocle-mcp/apps/mcp_server/src/app.py): when `config.fusion_scm` is set, create a second `OracleSessionStore` (+ sweeper task), a second `IdcsClient`, the `FusionClient`, mount the SCM route pair, and add the SCM tools to `TOOLS`; [tools/ports.py](/Users/luis.mamani/projects/ioet/monocle-mcp/apps/mcp_server/src/tools/ports.py): `Clients` gains `fusion` (Protocol), `scm_sessions`, `fusion_host`; rename the existing `sessions` to `oic_sessions` for symmetry (mechanical, reported as pre-existing-logic change); the OAuth routing standard is written into `AGENTS.md`; the telemetry scrub covers the new paths. ~600 lines. Depends on: PRs 1, 3.
- **PR 5** — `[OTCM-151536] Add the scm_auth_status tool` — [apps/mcp_server/src/tools/scm_auth_status.py](/Users/luis.mamani/projects/ioet/monocle-mcp/apps/mcp_server/src/tools/oic_auth_status.py) mirroring `oic_auth_status.py`: the signed-in user's SCM session state (email, Fusion host, seconds to expiry) or the `/oauth/scm/login` path when not. ~250 lines. Depends on: PR 4.
- **PR 6** — `[OTCM-151536] Add the SCM supplier and purchase requisition read tools` — `scm_list_suppliers` / `scm_list_purchase_requisitions` with trimmed output models (Supplier: Supplier, SupplierId, SupplierNumber; Requisition: Requisition, RequisitionHeaderId — amended at PR 6 review: the live dev1 describe carries no `RequisitionNumber`/`RequisitionId`/`DocumentNumber`, so the document-number field drops), limit/offset, typed error mapping; the existing tools import-guard test covers the new modules automatically (no concrete client imports in `tools/`); AGENTS.md tools list + `fusion_scm` config section documented. ~700 lines. Depends on: PR 5.
- **PR 7** — `[OTCM-151536] Run the SCM login and read path locally end to end against dev1` — SCM section in `docs/connect-a-client.md` (login path, `scm_auth_status`, error meanings); live verification run: `MONOCLE_PORT=8765 docker compose up` with `MONOCLE_MCP_APP=apps.mcp_server.dev_server:app`, Luis's Okta login at `http://127.0.0.1:8765/oauth/scm/login` (callback at `http://127.0.0.1:8765/oauth/scm/callback`, added to the dev1 client per the routing standard), `scm_auth_status`, `scm_list_suppliers` (differential vs the spike's service-account baseline), `scm_list_purchase_requisitions` (dev1 has zero requisitions — run against a populated pod and pin whether `Requisition`/`RequisitionHeaderId` are ever null on real rows); evidence posted to the ticket per `jira-qa-evidence`. ~200 lines + live run. Depends on: PR 6 **and Tony's dev1 redirect add below**.
- **PR 8 (gated)** — `[OTCM-151536] Point stage fusion_scm config at the registered stage client` — `config/us-east-1/stage.yml` + `config/us-west-2/stage.yml` gain the `fusion_scm` section (Tony's stage client id/scope/stripe, the stage Fusion pod, redirect `https://monocle-mcp.stage.warby.io/oauth/scm/callback`). ott/prod stay unset. Rides the next `vstageN` tag. ~40 lines. Depends on: PR 4 **and Tony's stage registration below**.

## External dependencies (not our code)

- **Tony — dev1 redirect add** (small ask): add `http://127.0.0.1:8765/oauth/scm/callback` to the `MCP Test Dev1` client's redirect list (its existing `http://127.0.0.1:8765/oauth/callback` is the legacy bare path from the spike; the routing standard gives SCM its own namespaced pair). Blocks only PR 7's live run; coding never blocks.
- **Tony — stage IDCS registration** (the user's Q2 note — Luis asks for the test config with all team users assigned): public PKCE client on the stage stripe `idcs-b7bad0ece4ec4783904462b854ef8572`, redirect `https://monocle-mcp.stage.warby.io/oauth/scm/callback`, FA scope captured from the console (do not derive), team users assigned. Blocks PR 8.
- **Ticket hygiene**: OTCM-151536 is `draft` + Impediment, blocked by OTCM-151549 (Review). Clearing the flag and the spike's formal acceptance is Luis/Gabriel's — we never move tickets.

## Sequencing notes

- PRs 1–6 land in depends-on order with no external dependency; every deploy stays live-safe because stage/prod carry no `fusion_scm` section (the app boots without SCM routes/tools there).
- Session isolation (R5 of the ticket) is structural: SCM tools read only the SCM store, OIC tools only the OIC store; a token from one audience is never attached to the other system's calls. The IDCS audience separation the epic requires is preserved without a second server. The namespaced route pairs make the same true at the HTTP layer by construction: `/oauth/scm/callback` is bound to the SCM store and SCM `IdcsClient` and can only ever complete an SCM flow.
- PR 4 is purely additive at the HTTP layer (new SCM route pair + the `/oauth/oic/login` alias; OIC handlers byte-identical); its only existing-code change is the `oic_sessions` rename and the `add_oauth_routes` path parameters. Regression gate: full unit suite plus a post-deploy `stage_smoke.py` run; the panel review gets an old-logic change report.
- Prod is out of scope (A2): prod config is a later ticket, after the security-wrapper stories (OTCM-161502/161503/161504/161505/161509) land — they land in the shared app/common code, so the SCM tools inherit them automatically.
- Per-repo PR flow follows `pr-workflow`: branch `OTCM-151536-*`, fast checks (`make check-format`, scoped `make test-unit`), description to `tmp/pr_description.md`, pre-opening panel review, slow suites (`make check-coverage`) before push, `enhancement` label. Old-logic change report after each panel review (PRs 1, 4 touch existing code).

## QA test scenarios

Requirement map: R1 own IDCS audience per module (server/Access app shared per the 2026-12-14 decision) · R2 caller's own IDCS token, Fusion data security applies, audit records the person · R3 never monocle's shared account · R4 curated SCM reads, no arbitrary URL, no BIP passthrough · R5 SCM session ≠ OIC (and ≠ FIN later) · R6 OIC/whoami behavior unchanged (regression).

Requirement-traceable:

- **S1 (R6, every PR, PR 4 above all)** — full unit suite + 100% coverage green; local boot of mcp_server with and without the `fusion_scm` section; after the next tag deploy: canary healthcheck + `uv run python -m scripts.stage_smoke` passes. Evidence: CI + smoke output.
- **S2 (R1, PR 4, unit)** — app built without `fusion_scm`: `tools/list` is exactly whoami + the 7 OIC tools, `/oauth/scm/login` and `/oauth/scm/callback` answer 404, boot is clean. App built with the dev section: 11 tools, the SCM route pair is mounted and completes SCM states against the SCM store (an OIC state at the SCM callback is a 400, and vice versa). Both `/oauth/login` and the `/oauth/oic/login` alias start the OIC flow identically.
- **S3 (R2, PR 7, live dev1)** — Luis opens `http://127.0.0.1:8765/oauth/scm/login`, completes Okta SSO, the signed-in page shows the FA scope and expiry; `scm_auth_status` reports his email and seconds-to-expiry. Evidence: run log + signed-in page capture (no token material), posted per `jira-qa-evidence`.
- **S4 (R2, PR 7, live dev1)** — `scm_list_suppliers` as Luis reflects his data security (spike differential: 403 for him vs 200/5 rows for the service account — expect 403 or a scoped subset); `scm_list_purchase_requisitions` returns his scoped rows (dev1 baseline: 0 visible). Compared against the spike's service-account baseline and posted to the ticket.
- **S5 (R3, structural)** — `repo_rules_unit_test.py` green; the Fusion client has no basic-auth path (unit: only session tokens are accepted); config and Dockerfile carry no Oracle secrets.
- **S6 (R4, structural)** — `tools/list` with the section is exactly the 11 tools; input-rules refuse URL/path/method-carrying schemas; route constants are all `/fscmRestApi/resources/…`; no `fusion_get` exists.
- **S7 (R4/R2, edge, unit)** — expired session → tools fail closed with "sign in at /oauth/scm/login"; no session → `scm_auth_status` unauthenticated + `login_path`; Fusion 401 mid-session → mapped error; 5xx → retry policy; limit clamped at 25; offset past end → empty items.
- **S8 (R5, unit)** — session isolation: with only an OIC login, SCM tools fail closed (and vice versa); the SCM store never serves the OIC client's auth and vice versa.
- **S9 (R1, PR 8, stage)** — after the stage config PR and tag deploy: `scm_auth_status` over `https://monocle-mcp.stage.warby.io/mcp` returns the login path, then a full login + one SCM read as evidence. Posted to the ticket.

Design-derived edge cases (group 2):

- **E1** — duplicate `Cf-Access-Jwt-Assertion` header → 401 (middleware unit; existing behavior, unchanged).
- **E2** — login/callback email mismatch → 400 (session store unit, SCM instance).
- **E3** — token born expired (TTL inside the 60s skew) → stored expired, tools fail closed (unit).
- **E4** — pod remap without stickiness forces re-login: accepted failure, same as OIC; the deployment's `CF-Connecting-IP` hash (OTCM-162010) covers the SCM sessions too.
- **E5** — rate-limit burst → refusal with retry-after (unit; the SCM tools share the one `read` budget per verified email).

## QA / functional back-and-forth (post-implementation)

- 2026-12-11 — Planning. Open asks: spike acceptance + impediment flag (Luis with Gabriel); stage IDCS registration with team users (Luis to ask Tony, per Q2).
- 2026-12-14 — Design settled: ONE MCP server (monocle-mcp), no framework move, no second canary, no new whoami. Same day: the OAuth routing standard defined as namespaced per-system pairs (`/oauth/<system>/login` + `/oauth/<system>/callback`) after the user judged a shared callback counterintuitive — OIC legacy paths kept + `/oauth/oic/login` alias; standard to be written into `AGENTS.md` in PR 4. Tony's asks: dev1 redirect add + stage client registration. Nothing run yet.

## Questions — exact texts and response history

### Answered

#### Q1 — Repo strategy

- **Context**: The epic requires a separate server, Access app, and IDCS audience but doesn't say where code lives. monocle-mcp took ~20 stories of platform work; FIN (OTCM-151537) is next with identical needs.
- **Exact wording as presented**: "Repo strategy (the decision everything else hangs on). Options: (a) One new repo per server (fusion-scm-mcp, later fusion-fin-mcp) — mirrors the monocle-mcp platform path exactly; cleanest isolation; platform work duplicated per server. (b) One new fusion-mcp repo, two apps (apps/fusion_scm_server, later apps/fusion_fin_server) — separate ECR images, service stacks, Access apps, IDCS audiences (runtime isolation per the epic), but one repo and one common/ with the Layer-1/OAuth/session code. (My recommendation.) (c) Apps inside monocle-mcp — fastest start but changes that repo's identity and couples release cadences."
- **Where asked**: this chat.
- **Response log**: 2026-12-11 15:15 ET, Luis, verbatim: "Q1 same repo as oic mcp server (monocle-mcp), similar structure". → Option (c). Settled 2026-12-14: not a second app — tools inside the one existing app.

#### Q2 — Scope of this ticket vs. grooming

- **Context**: "Stand up an MCP server" spans repo → infra → app → tools → controls; monocle-mcp split that into ~20 stories with infra tickets done by the infra folks.
- **Exact wording as presented**: "Do we implement the whole thing under OTCM-151536 as staged PRs, or do you want to groom child stories first (infra ones possibly routed to the infra folks) and implement only the app code here?"
- **Where asked**: this chat.
- **Response log**: 2026-12-11 15:15 ET, Luis, verbatim: "Q2 PRs as always similar to OIC mcp server (9PRs), they will be similar we also have the clientid and scopes ready (lookup for monday session prep with Tony - but we only have the dev1 configuration, I will ask later for test configuration as well to include all the team users to that client)". → Staged PRs mirroring OTCM-158442's; dev1 client/scopes from the Monday session prep; stage registration requested later.

#### Q3 — The first curated SCM read set

- **Context**: The ticket says "a curated set of SCM reads" without naming them; the POC shipped suppliers + purchase requisitions (+ HCM workers).
- **Exact wording as presented**: "I propose mirroring monocle-mcp's order — whoami + oracle_auth_status first (front door, no business data), then a first business set. Candidates: list_suppliers, list_purchase_requisitions, list_purchase_orders — with per-tool field trimming like the POC's allowlists. Which tools does the team actually want first, and who names the set (you, Gabriel)?"
- **Where asked**: this chat.
- **Response log**: 2026-12-11 15:15 ET, Luis, verbatim: "Q3 we propose what we see it is working". → The proven POC set: `list_suppliers`, `list_purchase_requisitions`. No purchase orders (POC timed out), no workers (HCM).

#### Q4 — IDCS client registration per environment

- **Context**: Each env needs a public PKCE client on its identity domain with the server's callback; dev1 has `MCP Test Dev1` (loopback redirect only); stage stripe is known but unregistered.
- **Exact wording as presented**: "Proposed: build with config placeholders (like monocle-mcp did until its client landed), send Tony the registration ask on the existing group thread once the stage hostname is known. Confirm, and confirm who sends it."
- **Where asked**: this chat.
- **Response log**: 2026-12-11 15:15 ET, Luis, verbatim: "Q4 similar to oic mcp server, see Q2 note". → Mirror the OIC path: dev config at the dev1 client now, stage config PR after Luis asks Tony for the stage registration (with team users). Settled 2026-12-14: no new hostname or callback path — the stage redirect is `https://monocle-mcp.stage.warby.io/oauth/callback` on the existing deployment, the same URL the OIC stage client registers.

#### Q5 — Sequencing against the in-flight security wrapper

- **Context**: The epic gates "real data" on the security controls; monocle-mcp's wrapper stories are in flight; this ticket is draft + Impediment, blocked by a Review-state spike.
- **Exact wording as presented**: "Proposed: start now with platform + front door + OAuth login (they serve no business data), land business tools only after the controls exist to copy, and treat the impediment flag / spike acceptance as yours and Gabriel's to clear. OK?"
- **Where asked**: this chat.
- **Response log**: 2026-12-11 15:15 ET, Luis, verbatim: "Q5 similar to oic mcp server". → Mirror the OIC sequencing; the controls land in the shared app/common code and the SCM tools inherit them. Flag/spike acceptance stays with Luis and Gabriel.

#### Q6 — One MCP server, shared callback (2026-12-14)

- **Context**: Plan v1 proposed a second app (`apps/fusion_scm_server`), a framework move to `common/src/mcp_framework/`, a second canary deployment, a fusion `whoami`, and a per-flow `/oauth/scm/callback`.
- **Exact wording as presented**: user review of the plan.
- **Where asked**: this chat.
- **Response log**: 2026-12-14 ~15:20 ET, Luis, verbatim: "D1 -> why do we need to move that directory? see how the mcp for oic is implemented, I think there is no need for 'mcp_framework' / D4 -> why do we need another canary instance? what is wrong with the original? / D5 -> whoami? I think there is one tool with that name already / D6 -> see how the mcp for OIC is made and go back with another name (also we dont need another mcp server, there is only ONE mcp server and that is the monocle-mcp)". → No framework move, no second app/canary/deployment, no new whoami; SCM ships as `scm_*` tools + a second login + a `clients/fusion` package inside the one server, mirroring OIC.
- **Response log (cont.)**: 2026-12-14 ~15:27 ET, Luis, verbatim: "There are 2 different clients, and yes they can share the same callback URL I suppose you refer to the logic implemented in the callback, we might need to update that callback URL, what other approaches does an expert recommends?" → Shared `/oauth/callback` with `state` dispatch adopted (the expert-recommended multi-client pattern; alternatives logged under "OAuth routing standard"). The dev1 redirect add is dropped; the stage Fusion client registers the same callback URL as the OIC stage client.
- **Response log (cont.)**: 2026-12-14 ~16:06 ET, Luis, verbatim: "we need to define a proper standard for the oauth callbacks and logins (OIC, SCM, maybe later others!)" → The "OAuth routing standard" section created.
- **Response log (cont.)**: 2026-12-14 ~16:09 ET, Luis, verbatim: "ok sharing the callback for everyone and having diufferent logins, seems a bad decision and counterintuitive... a better decision maybe using /mcp_oauth_callback, /oic_oauth_callback or mcp/oauth/callback, oic/oauth/callback (similar for login) ... what do you think?" → Shared callback dropped as counterintuitive; the standard is namespaced per-system pairs `/oauth/<system>/login` + `/oauth/<system>/callback` (OAuth-first prefix chosen over the user's system-first and underscore candidates: one `/oauth/*` prefix for the telemetry scrub, no root-namespace clutter or `/mcp` collision, house-style path segments). OIC keeps its live bare paths as documented exceptions with a `/oauth/oic/login` alias; PR 4 becomes purely additive (no dispatch logic); the dev1 redirect add returns as a small Tony ask gating only PR 7's live run.

### Assumptions / suggestions / objections — register and outcomes

- **A1** (epic's remote-hosted design supersedes the spike's local-stdio recommendation) — accepted ("go").
- **A2** (stage-only first cut; prod is a later ticket) — accepted.
- **A3** (Q1's "same repo" means the SAME app: SCM ships as tools on monocle-mcp) — settled 2026-12-14 (Q6); an earlier second-app reading was superseded.
- **A4** (mirror conventions: colocated tests, 100% gate, CircleCI, vstageN tags, config layering) — accepted.
- **S1** (POC guardrails hardened: GET-only, route constants, bounded limit, field trims; no `fusion_get`) — accepted, folded into D4/D7.
- **O1** (impediment flag / spike acceptance pending) — accepted; tracked in the back-and-forth log.
- **O2** (consistent hashing) — resolved already on the existing deployment (`CF-Connecting-IP`, OTCM-162010); the SCM sessions inherit it.
- **O3** (per-user app assignment friction at IDCS) — accepted; stage registration ask includes team users (Q2 response).
