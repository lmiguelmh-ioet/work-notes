# OTCM-158442 — OIC MCP server in monocle-mcp: plan

Status: draft for review. Decisions from this chat, 2026-11-18.
Ticket: [OTCM-158442](https://warbyparker.atlassian.net/browse/OTCM-158442).
Related: [OTCM-151549](https://warbyparker.atlassian.net/browse/OTCM-151549)
(Okta to IDCS token spike).

## Goal and shape

Add read-only tools for Oracle Integration Cloud (OIC) to the existing
FastAPI app in `monocle-mcp`. The app already mounts an MCP server at
`/mcp` — the `fastmcp` package, stateless, JSON responses, behind the same
Access check (OTCM-158702 stack: PRs #12, #16, #14, open at planning time),
serving one tool, `whoami`. This work adds the OIC tools to that server.
The same app keeps serving `/healthcheck` and the monocle tools. A user signs in once per session with Okta SSO
through authorization-code and PKCE. The browser redirects to a URL on this
app. The app exchanges the code and holds the Oracle access token only as an
AES-GCM ciphertext in process memory, bound to the verified user. The client
never receives the Oracle token.

The app is the OAuth client toward OIC. The Oracle token is a separate
token, issued by Okta / IDCS for this app. The tool never forwards the
Cloudflare Access JWT that entered the request.

## Login flow

```mermaid
sequenceDiagram
    actor Person
    participant Client as MCP client
    participant Server as monocle-mcp
    participant IDCS as Okta / IDCS
    participant OIC as Oracle Integration Cloud

    Person->>Client: Call a read-only OIC tool
    Client->>Server: Tool call, Cf-Access-Jwt-Assertion
    Server-->>Client: Tool error: open /oauth/login in a browser
    Person->>Server: GET /oauth/login (Access-verified)
    Server-->>Person: 303 to the IDCS authorize URL (PKCE challenge, single-use state)
    Person->>IDCS: Okta login
    IDCS-->>Person: 303 to /oauth/callback?code&state
    Person->>Server: GET /oauth/callback (Access-verified)
    Server->>IDCS: Exchange code with the PKCE verifier
    IDCS->>Server: Oracle access token
    Note over Server: Encrypt in memory (AAD = user email), until expiry

    Client->>Server: Tool call again
    Server->>Server: Decrypt the token for this user, at send time only
    Server->>OIC: Read-only call with the bearer token
    OIC-->>Server: Result
    Server-->>Client: Tool result (no token)
```

## What stays fixed

- Hosted, not a local stdio server. The OAuth routes live on the FastAPI
  app; dev uses `http://127.0.0.1:8040/oauth/callback` (IDCS exact-matches
  the redirect URI — `localhost` would fail the dev login).
- Read-only tools only. No write tool ships in this ticket.
- No refresh token. The proven IDCS client issues an access token only; if
  the exchange response carries a refresh or id token, it is dropped unread.
- No durable store, no database, no disk. The token dies with the process.
- The Cloudflare Access check stays on every path except `GET
  /healthcheck` (the middleware's public routes are method-specific). Both
  OAuth routes stay behind it, so the login start and the callback both
  bind to the verified user. In dev (no Access audience) a config-gated
  dev-user bypass supplies the identity — unreachable in deployed envs.
- The MCP mount is inherited, not built: `fastmcp` at `/mcp`, mounted at
  `/` after `/healthcheck`. The OAuth routes land as plain FastAPI routes
  and match before the mount; this work changes no mount or transport
  behavior. The one middleware change is PR 4's config-gated dev-user
  bypass.
- The repo rule against secrets, AWS clients, and `boto3` stays. Nothing in
  this plan violates it.

## Security rules for the in-memory session

The token is a bearer credential for OIC as that person, so the handling
matches the Cloudflare / Sentry pattern without a shared store:

- Encrypt the access token at rest in the process (AES-256-GCM, 12-byte
  random nonce per record) under a random 32-byte key generated at startup.
  The key exists only in that process. It is never written, logged, or
  returned. There is no backup of it.
- The owner's email is the GCM AAD: a ciphertext transplanted to another
  user fails the tag check.
- Bind the session to the verified user from the Access JWT. A tool call
  decrypts only for that same user. A request that presents no user, or the
  wrong user, gets no token.
- Decrypt only inside the origin-locked OIC auth at send time. The client
  pops the `Authorization` header in a `finally`. The plaintext never enters
  a log, a span, or a tool result.
- Pending logins: single-use `state` (`token_urlsafe(32)`), 10-minute TTL,
  bound to the initiating email — a callback whose verified email differs
  from the login's initiator is refused. The PKCE verifier (128 chars)
  lives only in the pending record; only its S256 digest leaves the process.
- Store the expiry (`expires_in` minus 60s skew) and delete at expiry —
  lazily on access plus a 60-second sweeper task. One session per user; a
  new login replaces the old. The next tool call after expiry answers that
  the user must log in again.
- IDCS exchange errors carry the status class and OAuth error code only —
  never the response body, which echoes request data.
- Spans: scrub the query string on `/oauth/*` SERVER spans — FastAPI's
  native tracing records `url.query` verbatim (already xfailed for tokens,
  OTCM-158700), and the callback carries `code`/`state` there. PKCE makes a
  leaked code useless without the verifier; scrub anyway.
- The binding email is normalized (lowercased) once at bind time; the same
  form keys the session and the AAD, so case drift cannot split sessions
  or fail a decrypt.
- One pending login per user: a new `GET /oauth/login` replaces the user's
  pending record, so pending logins stay bounded.
- The query scrub covers access logs too: uvicorn's access stream records
  request lines verbatim, and the log redactor masks only JWT-shaped
  strings — an opaque Oracle token or an IDCS `code` is invisible to it.
  Controls: scrub `/oauth/*` access lines, never log tokens by structure,
  and a sentinel log test proves an opaque token does not appear.
- Decryption stays behind the origin check: a foreign-host refusal never
  decrypts, and send errors never chain with the plaintext frame alive.
  Plaintext residency in CPython memory (frame locals, dumps) is
  documented as accepted.
- A restart or a second replica loses every session. The MCP transport is
  stateless — any pod can answer any request — so with memory-only
  sessions EVERY call (login legs and tool calls alike) needs same-pod
  affinity: run single-replica or sticky sessions. Documented cost of
  memory-only.

## Acceptance criteria trace

- **AC1 — An MCP for OIC exists and can be used by MCP clients.** PRs 5–9
  build the OIC client and register the read-only tools on the inherited
  FastMCP mount. QA scenarios S1–S4.
- **AC2 — Authorization is handled by Okta.** PRs 1–4 run the
  authorization-code + PKCE login against Okta / IDCS. QA scenarios
  S5–S10.

## Tool framework (inherited from the OTCM-158702 stack)

The stack (#12 input rules → #16 registry + server → #14 mount + `whoami`,
open at planning time) fixes the conventions every new tool follows:

- A tool is a `ToolSpec[In, Out]`: name, description, pydantic input and
  output, `effect`, `handler(In, ToolContext) -> Out`, `summary(Out) ->
  str`. `RegisteredTool.from_spec` adapts it to fastmcp; a spec whose input
  `input_refusals` refuses fails at construction.
- Input rules: the input model is `extra="forbid"`; no property named like
  a URL, a path, or an HTTP method; no URL/path formats; no HTTP-method
  enum values. The OIC tool inputs (codes, versions, instance ids, status,
  limit/offset, q, time windows) comply by design.
- `Effect.READ_ONLY` carries the read-only annotations; the per-user
  limiter (OTCM-158704) picks its budget per `Effect` — inherited, no work.
- `ToolContext` today is a frozen-slots dataclass carrying only the user —
  no client-injection mechanism exists in the stack, and a lifespan-set
  contextvar does not propagate to request tasks. This work adds one:
  construction-time capture. The registry builds each tool with the app's
  clients, and `ToolContext` gains `oic` (the OIC client plus the session
  lookup) typed as a `Protocol` declared in the tools layer — `OicClient`
  satisfies it structurally, so neither the registry nor the tool modules
  import `common.src.clients`. The mechanism touches stack files
  (`tools/registry.py`, `mcp_server.py`, `tools/testing.py`) and the
  monocle tools need the identical mechanism for their client — one
  design, coordinated, whichever effort lands first.
- `tools/tools_unit_test.py` forbids bare `common.src.clients` (and
  `…monocle*`) imports in scanned modules. This plan keeps it green:
  tools and the registry annotate against the tools-layer `Protocol`, and
  the per-spec error hook keeps `registry.py` free of client-error
  imports — no flip needed on this track.
- `RegisteredTool.run` never raises and the server runs
  `mask_error_details=True`: an unmapped handler exception surfaces as a
  generic "internal error". Domain outcomes (not logged in, OIC 401/403)
  map to deliberate tool-error texts through a per-spec error hook on
  `ToolSpec` — each spec declares its exception-type → static-text
  mapping, so the registry stays client-free (no shared table to fork)
  and mapped texts are never derived from an OIC response body.
- `TOOLS` in `app.py` lists every served tool; BOTH exactly-list tests in
  `app_unit_test.py` update when the OIC tools register. Tool tests go
  through `tools/testing.call_tool` (fastmcp's own `Client`), which gains
  a stub-client injection point with the mechanism.
- `make_application` opens its clients in the lifespan with test hooks
  (`monocle=`); this work adds `oic=` and `sessions=` hooks the same way,
  and the lifespan-opened client reaches the tools through the
  construction-time capture above.

Coordination items raised with the stack (not blocking): fastmcp's
`host_origin_protection` is off in `make_mcp_app` (the 127.0.0.1 dev loop
is the exposed case) — recommend `"auto"` or a recorded decision. And a
token-less identity view on `ToolContext` would make "never forwards the
Access JWT" structural — today every handler can read `user.token`.

## Steps and PRs

Each PR is scoped under the ~400 changed-line limit (code + tests) and must
pass `make test-unit` and `make check-format` on its own. PRs 1, 2, 4, and 5
are independent and can run in parallel.

| # | PR title | Repo | Contents | Est. lines | Depends on |
|---|----------|------|----------|------------|------------|
| 1 | `[OTCM-158442] Add Oracle config and IDCS client` | monocle-mcp | `OracleConfig` (IDCS base URL, client id, scope, OIC base URL, redirect URI) in all six config YAMLs (dev real values incl. a scope placeholder until the admin ask lands; stage/ott/prod placeholders — their stripes have no client yet); `common/src/auth/idcs.py` `IdcsClient` on httpx2 (the repo's HTTP lib): authorize URL builder + code exchange with typed errors (no bodies) | ~340 | none |
| 2 | `[OTCM-158442] Add encrypted memory-only session store` | monocle-mcp | `common/src/sessions/`: `SessionCipher` (AES-256-GCM, per-process key, email AAD), `OracleSessionStore` (single-use 10-min pending logins, one pending login per user — a new login replaces it; sessions with expiry skew, lazy expiry + sweeper; binding email normalized once at bind), typed errors, testing helpers; `cryptography` becomes a direct dep | ~330 | none |
| 3 | `[OTCM-158442] Add Okta login and callback routes` | monocle-mcp | `GET /oauth/login` + `GET /oauth/callback`, both behind the Access middleware; email-match on callback; refresh/id tokens dropped unread; lifespan wiring (cipher, store, sweeper, IdcsClient); `/oauth/*` query scrub on spans AND uvicorn access logs; `redirect_slashes=False` on the main router (a 307 on `/oauth/callback/` would preserve `code`/`state` in an http Location behind TLS termination); every-path-but-healthcheck parametrize extended; full-flow tests (AccessIssuer ADA/BOB + mock IDCS transport) | ~380–400 (called out: the full-flow tests are the bulk) | 1, 2 |
| 4 | `[OTCM-158442] Add a dev-only entry point for local runs` | monocle-mcp | **SHIPPED as #27 with a changed shape** (user direction, 2026-11-20): `apps/mcp_server/dev_server.py`, a dev-only entry point (`_DevVerifier` fixed identity `dev@localhost` + an ASGI shim injecting a placeholder Access header), excluded from the deployed image via `.dockerignore` so a mis-pointed pod fails to boot; `docker-compose.yml` targets it; three repo-rules pins (the effective docker exclusion — excluded files exist, no `!` negations, no second `.dockerignore`, compose root context; no shipped module imports the entry point; no shipped module injects a verifier — AST call check with `functools.partial` a documented review-owned residual); middleware, app factory, and config stay byte-identical to main. The config-gated `dev_user` shape described elsewhere in this plan was parked as option A (stash + patch at `tickets/OTCM-158442/parked-dev-user-config-gate.patch`) | ~270 (+106/−13 hardening across three light review rounds) | none |
| 5 | `[OTCM-158442] Add OIC client routes and errors` | monocle-mcp | **OPENED as [#31](https://github.com/WarbyParker/monocle-mcp/pull/31)** (2026-11-24; +517/−46 over 9 files, 7-seat panel + 16-finding triage + 3-seat delta review). Scope as written, plus review-driven adds: non-string path-param refusal, template path-char validation at declaration, the exactly-list `_OUTAGE_CASES` registry, and — per user direction (option C) — `parse_retry_after` deduped out of both `_errors.py` twins into shared `common/src/clients/_retry_after.py` (monocle naive-`now` guard included, unreachable at runtime). `common/src/clients/oic/_route.py` (GET-only path templates with placeholder expansion; no method enum — read-only by construction; placeholder expansion refuses exactly what `MonocleRoute.expand` refuses — `""`, `"."`, `".."` — and `quote(safe="")` neutralizes backslashes) + `_errors.py` (status-mapped taxonomy) | ~210 → 563 actual | none |
| 6a | `[OTCM-158442] Add origin-locked OIC bearer auth and retry policy` | monocle-mcp | **OPENED as [#35](https://github.com/WarbyParker/monocle-mcp/pull/35)** (2026-11-24; +473/−9 over 8 files in two commits, two light review rounds: 10-finding then 12-finding triage; the `Retry-After` hint became a jittered floor per round-1 `_6`; user-directed closing commit dropped the explanatory comments/docstring body — the 6b client contract they stated is preserved in `tmp/pr6a_review/triage_plan.yaml`). **Split of the old row 6** (user direction 2026-11-24: the monocle twin stack measures ~240 prod + ~700 test lines, so the row's ~330 estimate was 2× off; split keeps each PR ~400). `OicBearerAuth` (origin-locked; origin check runs BEFORE any session lookup or decryption; decrypts at send time via the lifespan `OracleSessionStore`, per-user through `current_user`; `SessionNotFoundError`/`SessionExpiredError` translate to a new `OicNoSessionError`, `SessionDecryptionError` propagates) + `oic/_retry.py` (`RetryPolicy` twin, `retry_delay` with no method param) + taxonomy delta: add `OicForeignHostError` / `OicNoSessionError`, **delete `may_have_reached_oic`** (zero consumers anywhere; the mutation-ambiguity justification does not transfer to a GET-only client — user, 2026-11-24). **429 policy: a 429'd GET IS retried, honoring `Retry-After` capped at `max_delay_seconds`** (user, 2026-11-24) — one comment + one test | ~400 | 2, 5 |
| 6b | `[OTCM-158442] Add origin-locked OIC client` | monocle-mcp | **OPENED as [#37](https://github.com/WarbyParker/monocle-mcp/pull/37)** (2026-11-25; base retargeted to #35's branch per user direction; +671/−8 over 6 files at open, slimmed to +648/−0 over 5 files per user direction 2026-11-25: the `tools_unit_test.py` pin generalization reverted (monocle-owned, moved to PR 7) and the `_client.py` docstring body + four inherited explanatory comments dropped, matching the 6a purge; one light review round: 5-seat panel all SHIP/COVERS, one new nit — duplicate local `oic` fixture in `_auth_unit_test.py` — resolved 1C SKIP; triage record at `tmp/pr6b_review/clusters.md`; scope as written minus the tools-pin generalization, plus `oic/conftest.py` fixtures and `make_client`, 41 client tests incl. the deliberate 429-retry divergence and the dev.yml pod-URL pin). `OicClient` on httpx2 (GET retries with backoff, `Authorization` popped in `finally`) with the inherited transport trio — `follow_redirects=False`, `trust_env=False`, empty-allow-list CookieJar from `common/src/clients/monocle/_client.py`; the client is app-lifetime and shared across users, so without it one user's `Set-Cookie` rides on the next user's request — plus tests that a 302 never carries the header and a `Set-Cookie` never persists; `OicStub` testing helper; opaque-token sentinel log test; package surface | ~400 → 648 actual | 6a |
| 7 | `[OTCM-158442] Add tool client injection to the framework` | monocle-mcp | **OPENED as [#38](https://github.com/WarbyParker/monocle-mcp/pull/38)** (2026-11-25; base = #37's branch; `01aaf37`, +275/−40 over 10 files; `enhancement` label applied; chain linked as GitHub stack #39: #24 → #35 → #37 → #38. Review rounds: 5-seat panel + 11-cluster triage + 2-seat delta review, then final user review — the `_errors_refusals` validation was removed as enforcement overhead and the injection became a `Clients` bag per user direction; record `monocle-mcp/tmp/pr7_review/triage_plan.yaml`). History: (single physical stack per user direction 2026-11-25: #24 → #35 → #37 → PR7, all four chained — NOT the absorb-the-conflict model. Restack executed 2026-11-25: #24 refreshed with `origin/main` (`c6d9902`), #35 merged it and its base was retargeted onto #24's branch (`5a8ad8b`, diff back to the clean 8 files; body sentence updated to stacked-on-#24), #37 merged #35 (`0742f48`), and this branch fast-forwarded onto #37's tip. Tradeoff accepted: the chain is serialized — #35/#37 cannot merge before #24, and each lower squash-merge is followed by merging `origin/main` into the branch above, the same maneuver as #31→#35. Implementation order inside the PR: framework first, the `make_application` wiring last). Construction-time capture: `ToolContext.oic` (OIC client + session lookup) typed as a tools-layer `Protocol`; `tools/registry.py` / `mcp_server.py` / `tools/testing.py` signature changes; per-spec error hook on `ToolSpec`; `make_application(oic=, sessions=)` hooks + lifespan wiring; one design coordinated with the monocle tools' identical need, whichever lands first. Review decisions (2026-11-25, light panel + triage; record `monocle-mcp/tmp/pr7_review/triage_plan.yaml`): the "(OIC client + session lookup)" phrasing narrows to the client alone (locked D3 reaffirmed) — the session read and OIC host that `oic_auth_status` needs land in PR 8, see row 8; the `errors` construction-time validation landed per triage 3A and was then removed on final user review as enforcement overhead; the app test fixture shares one session store via `sessions=`. Design update (2026-11-25, user direction — the MCP also serves Monocle and later systems, so the framework must carry no system names): the injection vehicle is a `Clients` bag in `tools/ports.py` — `ToolContext.clients`, a `_clients` PrivateAttr, `make_mcp_server`/`make_mcp_app`/`call_tool` take `clients=` — and a new system client is a new bag field that leaves the registry and server signatures untouched; `NO_OIC` became `NO_CLIENTS` (`Clients(oic=_NoOic())`) | ~300 | 2, 3, 6 + the OTCM-158702 stack merged |
| 8 | `[OTCM-158442] Add OIC auth and inventory tools` — **OPENED as [#40](https://github.com/WarbyParker/monocle-mcp/pull/40)** | monocle-mcp | `oic_auth_status`, `oic_list_integrations`, `oic_get_integration` ToolSpecs registered in `TOOLS`; both exactly-list tests updated. Plus the framework extension `oic_auth_status` needs (decided 2026-11-25, PR 7 triage): a `Sessions` Protocol in `tools/ports.py` (`session_info(email) -> OracleSessionInfo | None`, already satisfied structurally by `OracleSessionStore`) exposed as `Clients.sessions` — under PR 7's bag design, construction-injected capabilities are bag fields, so the registry and server signatures do not move — plus `Clients.oic_host` (config-sourced at construction, no `_client.py` change), both wired in `make_application` from its `sessions=` store and `config.oracle.oic_base_url`; one registry test per new bag field. Shipped with panel-triage fixes (2026-11-25): `login_path` (not URL) shared from `OAUTH_LOGIN_PATH`, name pattern `^[^/{},']+$`, `min_length=1` on `q`, changed-shape → internal-error pins. Deferred to the live S2 probe: `expand=connection` detail AND the `name` filter's regex-vs-substring semantics | ~350 + ~120 (actual +870/−16) | 7 |
| 9 | `[OTCM-158442] Add monitoring and error tools` — **OPENED as [#41](https://github.com/WarbyParker/monocle-mcp/pull/41)** (2026-11-26; base = #40's branch; `3b6a15c`, 12 files +1702/−2; `enhancement` applied; chain linked as stack #39: #24 → #35 → #37 → #38 → #40 → #41. Review: 2-seat panel — correctness SHIP 4 NITs, tests-docs FIX-FIRST 2 SHOULDs + 5 NITs; 9 accepted / 2 partial (totalRecordsCount kept as the extra-ignore pin, instanceId kept + pinned), all resolved pre-commit; record `monocle-mcp/tmp/pr9_review/triage_plan.yaml`) | monocle-mcp | **Scope cut (user decision 2026-11-26, option A): `oic_get_instance_activity_stream` deferred to row 10** — the docs deprecate `activityStream` and give `activityStreamDetails` no schema, so it waits for the live S2 probe. This PR ships the other four: `oic_list_monitoring_instances`, `oic_get_monitoring_instance`, `oic_list_errors`, `oic_get_error` ToolSpecs plus the shared `_oic_monitoring.py` wire models (docs kebab-case vs live-observed camelCase → every field takes both spellings via `AliasChoices`; instances list filters code/version/status/timewindow, errors list code/version/recoverable, both take a verbatim `q` mutex'd against the typed filters; `oic_get_error` parses the errors page envelope and empty `items` maps to not-found); `AGENTS.md` update (four tool rows + shared-module row + intro tool list + the fastmcp `.env`/`FASTMCP_*` note). The dev-bypass layout row is NOT in this PR: the dev entry point lives only on `OTCM-158442-add-dev-user-bypass` (#27), which is not in the current stack — the row lands when that branch does | ~350 | 8 |
| 10 | `[OTCM-158442] Add OIC instance activity stream tool` | monocle-mcp | `oic_get_instance_activity_stream` (capped output). Blocked on the live S2 probe: `activityStream` is deprecated per the docs and `activityStreamDetails` has no documented schema, so the payload shape must be observed live before the model is written. Same probe should narrow the `_oic_monitoring.py` kebab-vs-camel `AliasChoices` to the real casing, settle whether the errors envelope's `total-records-count` is worth surfacing, and settle `oic_list_integrations`' name filter (substring vs regex) and `oic_get_integration`'s `expand=connection` | ~150 | 9 |

Sequencing notes. PR 3 is the behavior change (two new routes behind
Access); it does not touch `/healthcheck`, the mount, or the monocle
surface. PRs 7–9 are the activation. PRs 1–6 target `main` and collide
with zero stack files; PRs 7–9 need the stack (`ToolSpec`, the registry,
the mount) and open stacked on #14's branch per the repo's chained-stack
practice, retargeted to `main` after it merges. The explicit merge
surfaces with the monocle tools work: the `TOOLS` tuple, BOTH exactly-list
tests in `app_unit_test.py`, `tools/testing.py` (the stub-client injection
point), the app `conftest.py`, AGENTS.md, and — for the injection
mechanism — `tools/registry.py` and `mcp_server.py`. The per-spec error
hook removes the registry failure-mapping surface. The external
dependency — the Tony ask
(`tickets/OTCM-158442/tony_message_idcs.md`) adding the OIC scope and the
redirect URIs to the spike client — blocks only the dev manual run and
stage, not any PR's merge; `config/dev.yml` ships a scope placeholder and a
one-line config commit fills it when the answer lands. No cross-repo deploy
order. No live-behavior regression gate: the OIC surface is new and
additive.

Deferred from #21's review (non-blocking thread, reply posted): the
`IdcsClient` constructor does not refuse a non-https `idcs_base_url`
(`CloudflareAccessVerifier` refuses a non-https cert url; the client
should match), and no config test pins https for `oic_base_url` the way
`test__the_idcs_base_url_is_https_everywhere` pins idcs. Add both in a
later PR — the natural home is PR 3, which wires `IdcsClient` into the
lifespan; PR 9 is the fallback.

## First-phase tools (Q6 answer)

Base: `GET {oic.base_url}/ic/api/integration/v1` — the v1 surface of the
"REST API for Oracle Integration 3" API. Paths confirmed against our
instance on the first live probe. Every tool is a GET; nothing here can
mutate OIC. Tool names use underscores — MCP tool names match
`^[a-zA-Z0-9_-]{1,64}$`, so no dots. The `{code}|{version}` integration id
is sent percent-encoded (`%7C`).

| Tool | OIC read | Answers |
|------|----------|---------|
| `oic_list_integrations` | `GET /integrations` (filters: status, name) | What integrations exist; which are ACTIVE |
| `oic_get_integration` | `GET /integrations/{code}\|{version}` | One integration's detail (pattern, connections, status) |
| `oic_list_monitoring_instances` | `GET /monitoring/instances` (filters: integration, status, time window) | Did flow X run; which runs failed |
| `oic_get_monitoring_instance` | `GET /monitoring/instances/{instanceId}` | One run's outcome and timing |
| `oic_get_instance_activity_stream` | `GET /monitoring/instances/{instanceId}/activityStream` | Where inside the flow it died |
| `oic_list_errors` | `GET /monitoring/errors` (filters: integration, time window) | Faulted instances with counts |
| `oic_get_error` | `GET /monitoring/errors/{instanceId}` | One fault's detail and recoverability |

Plus `oic_auth_status` (no OIC call): who is logged in, which OIC instance
the server targets, the token expiry. It never returns the token.

`q` (OIC's filter parameter) passes through verbatim; any composed filter
expression is built and escaped by the client, never spliced from caller
input. `oic_get_instance_activity_stream` caps its output size — an
activity stream can run to megabytes.

Deferred to a follow-up phase: connections, lookups, schedules, agents.
Writes stay out of scope by design — activate/deactivate, schedule
start/stop, error resubmit/abort are all POSTs and none ships here.

## QA test scenarios

WE are the testers; QA is the verifier. Each scenario names the setup, the
run, the expected result, and the evidence artifact to post to the ticket
(per `jira-qa-evidence`). Scenarios S2–S4 and S13 run against a single app
process — sessions are memory-only, so a multi-process dev run is not a
valid topology.

AC1 (MCP exists and is usable):

- **S1** — setup: local dev app. Run: `oic_auth_status` before login, then
  after a browser login. Expected: first "not authenticated" with the login
  URL, then the signed-in email, the OIC host, and seconds-to-expiry; no
  token material anywhere. (`whoami` answers the Access identity;
  `oic_auth_status` answers the OIC session.) Evidence: both tool results.
- **S2** — setup: a logged-in session. Run: `oic_list_integrations`,
  `oic_get_integration` for a known `code|version`,
  `oic_list_monitoring_instances`, `oic_get_instance_activity_stream` for a
  failed instance, `oic_list_errors` / `oic_get_error`. Expected: the dev
  OIC inventory and run details, called as the signed-in user. Evidence:
  tool results, plus a note that the calls ran under the user token (not a
  service account).
- **S3** — setup: same. Run: the same tool twice in a row, then a second
  login. Expected: the second call reuses the in-memory token (no new
  login), and the second login replaces the session instead of duplicating
  it. Evidence: two results, one login event, the replaced session.
- **S4** — setup: running app. Run: restart the process, then a tool call.
  Expected: all sessions gone; "log in". Evidence: post-restart tool error,
  plus a two-app-instances unit test (a login on instance A is invisible to
  instance B) that positively proves the affinity requirement.
- **S13** — setup: a running server with a logged-in session. Run: point a
  real MCP client (Cursor) at the server and list tools. Expected: exactly
  `whoami` and the eight `oic_*` tools with their input schemas. Evidence:
  the client's tool list; the automated form reuses the stack's in-process
  `StreamableHttpTransport` + lifespan pattern and asserts no session id
  appears in any call.

AC2 (Okta authorization):

- **S5** — setup: a fresh app, no session. Run: a tool call, then
  `GET /oauth/login` in the browser, complete the Okta login, then the
  tool. Expected: the tool first says "log in", the login redirects through
  the Okta SSO prompt, and the tool succeeds after the callback. Evidence:
  the Okta SSO screen (screenshot/HAR), the callback response, the tool
  result.
- **S6** — setup: a login started. Run: a callback request with a `state`
  the server did not issue, and a replay of a spent one. Expected: 400 for
  both. Evidence: the 4xx responses.
- **S7** — setup: user A logged in. Run: user B calls a tool; user B tries
  to complete A's pending login. Expected: B gets no token from A's
  session, and the email-mismatched callback is refused (400). Evidence: on
  the dev loop, PR 3's AccessIssuer two-identity (ADA/BOB) full-flow unit
  tests are the posted evidence; a live two-browser re-check waits for the
  deployed env (Q8).
- **S8** — setup: a user without OIC roles. Run: log in, call a tool.
  Expected: OIC's 403 surfaces as forbidden-as-this-user — per-user
  enforcement, no service-account bleed. Evidence: the tool's 403 result.
  Needs a role-less OIC account — none is requested yet; tracked with Q8.
  If none is available at QA time, defer with QA sign-off.
- **S9** — setup: deployed env. Run: requests without a Cloudflare Access
  JWT against `/mcp`, `/oauth/login`, `/oauth/callback`, plus a topology
  check that stage runs single-replica or sticky sessions. Expected: 401 on
  all three (the every-path-but-healthcheck invariant). Evidence: the three
  responses and the replica configuration. Runs once a deployed env behind
  Access exists (Q8); the claim is scoped to the no-token 401 refusal.
- **S10** — setup: after a full login + tool flow. Run: inspect app logs,
  uvicorn access logs, and exported spans. Expected: no JWT-shaped string,
  no token, no `code`/`state` value anywhere (redaction + span/access-log
  scrub). Evidence: the log/span excerpts.

Edge cases (design-derived):

- **S11** — setup: a session whose token has expired. Run: a tool call.
  Expected: "log in", and the expired row is gone. Evidence: the
  fixed-clock unit tests are the posted evidence (a live ~1h wait is
  optional); the tool error and the empty session state.
- **S12** — full unit suite. Evidence: `make test-unit` and
  `make check-format` output.

## QA / functional back-and-forth (post-implementation)

Audit trail for exchanges with QA / functional / OM once the change is in
their hands. One dated entry per exchange: the verbatim ask (who, where),
what was run and its scope, the finding, the reply posted (verbatim), the
open ask. Append on every new exchange.

(none yet — implementation has not started)

## Convergence check

2026-11-18 — an independent agent derived a plan from the same inputs
(ticket, fixed decisions, repo rules, OIC facts, tool list) without seeing
this document. It converged on the same architecture and component stack.
Deviations adopted into this plan: the 8-PR split (finer, parallelizable);
the dev-user middleware bypass (a dev run cannot pass the Access gate
without it); the callback behind Access with an email match instead of a
public path; the email as GCM AAD; the `/oauth/*` span-query scrub; the MCP
tool-name charset (underscores, no dots); the FastMCP lifespan wiring; the
refresh/id-token drop; the login-leg replica-affinity note; per-PR line
estimates that count the flow tests.

2026-11-18 (round 2) — two adversarial reviewers (security; feasibility and
repo fit) attacked the updated plan. Both returned SHIP WITH FIXES and
converged on the round's blocker: the dev-bypass validator keyed on
`audience` would pass in every deployed env (all have `audience: null`
today), silently replacing the Access gate — re-keyed on
`environment == dev` with a per-YAML injection test. Also adopted: the
uvicorn access-log query scrub for `/oauth/*` (redaction masks only
JWT-shaped strings); the mcp 2.x `MCPServer` rename (FastMCP no longer
exists in the SDK); `TransportSecuritySettings` for deployed hostnames and
`streamable_http_path="/"`; the `127.0.0.1` redirect standardization; the
`AccessIssuer` tests-only move; per-user pending-login replacement; email
normalization at bind; placeholder-traversal refusal; origin-check-before-
decrypt and the opaque-token sentinel test; QA evidence notes (S7 unit-test
evidence, S8 role-less account deferred, S9 scoped, S10 extended to access
logs, S11 fixed-clock); a real-client discovery scenario (S13); and Q8
(deployment + Access app provisioning).

2026-11-18 (round 3) — reevaluation after
[PR #14](https://github.com/WarbyParker/monocle-mcp/pull/14) surfaced: the
OTCM-158702 stack (#12 → #16 → #14, open at planning time) mounts `fastmcp`
at `/mcp` behind the Access check, with a `ToolSpec` framework and
`whoami`. Adopted: the mount work dissolves — PRs 7–8 become tool
registration through the inherited framework; the round-2 `MCPServer`
adoption is moot (the team chose the `fastmcp` package, not the official
`mcp` SDK); the framework conventions (input rules, `ToolContext`
extension, failure mapping, import guard, exactly-list tests) join the
plan; the replica-affinity rule now covers tool calls too (the transport is
stateless — any pod can answer); Q8 refocuses on OTCM-158707. Unchanged:
PRs 1–6, every security rule, and the QA scenarios.

2026-11-18 (round 4) — two adversarial reviewers (security; feasibility and
repo fit) attacked the PR-#14-updated plan against the OTCM-158702 stack
branch. Both returned SHIP WITH FIXES, no blockers. Adopted. Security: PR 6
restates the inherited transport trio (`follow_redirects=False`,
`trust_env=False`, empty CookieJar) with redirect/cookie tests — the
app-lifetime client is shared across users, and without the jar rule one
user's `Set-Cookie` rides on the next user's request; PR 4 excludes
`config/dev.yml` from the Docker image (a pod mis-pointed at dev.yml must
fail to boot, not serve no-auth); PR 5's placeholder refusal set mirrors
`MonocleRoute.expand` exactly; PR 3 disables `redirect_slashes` on the
main router; `q` passes verbatim with client-built filters;
`oic_get_instance_activity_stream` caps its output. Feasibility: the
`ToolContext.oic` injection mechanism did not exist anywhere in the stack —
named here (construction-time capture, tools-layer `Protocol`, per-spec
error hook keeping the registry client-free and the import guard green)
and PR 7 split around it (framework mechanism vs. first tools; 9 PRs
total); the merge-surface list completed (both exactly-list tests,
`tools/testing.py`, app `conftest.py`, AGENTS.md, `registry.py`,
`mcp_server.py`); PRs 7–9 open stacked on #14 and retarget after merge;
stale pre-stack language fixed (AC1 trace, the middleware claim); the
`AccessIssuer` move cut from PR 3 as unmotivated scope; QA pins
single-process for S2–S4/S13, S4 gains the two-instances affinity proof,
S9 gains the stage topology check; the replica-affinity enforcement and
the `valueFrom:` repo-rules gap fold into Q8. Raised with the stack, not
blocking: fastmcp `host_origin_protection` is off, and a token-less
identity view on `ToolContext` would make the no-JWT-forward rule
structural.

## Questions — exact texts and response history

### Answered

#### Q1 — Is there an FSD or design doc, and which server does it name?

- Context: OTCM-158442 is a two-line story with no attachment, link, or
  comment. The spike's Okta work (OTCM-151549) points at the Fusion
  servers, not OIC.
- Exact wording as presented: "Is there an FSD or design doc, and which
  server does it name?"
- Response log:
  - 2026-11-18 — user: "no but I was in charge of this:
    [OTCM-151549](https://warbyparker.atlassian.net/browse/OTCM-151549)".
    Resolved: no FSD; the spike is the design input.

#### Q2 — Which OIC tools does the first version need, and are they read-only?

- Context: the AC says an MCP clients can call, but not what a tool does.
  OIC is a large surface.
- Exact wording as presented: "any tool we should ask for access for myself
  so we can test" / "Which exact OIC monitoring reads are the first tools?"
- Response log:
  - 2026-11-18 — user: "any tool we should ask for access for myself so we
    can test". 2026-11-18 — user: "read-only tools only". Resolved: the
    first version is read-only; the exact monitoring reads are Q6.

#### Q3 — Is the token store in scope, and what is the redirect for dev and stage?

- Context: a hosted callback implies the server holds the token for the
  next call; the user said "nothing is going to be stored on server".
- Exact wording as presented: "Is the token store in scope for OTCM-158442,
  or a separate ticket?" / "for local dev localhost is the URL ... in stage
  we will use".
- Response log:
  - 2026-11-18 — user: "there is no token store for now, nothing is going
    to be stored on server". 2026-11-18 — user: "store in memory-only apply
    the secure approaches from before encrypting, no backup, etc".
    Resolved: memory-only encrypted session, no durable store, no refresh
    token. Dev redirect is a localhost URL on the app; stage is the app's
    public URL.

#### Q4 — Local stdio or hosted; what is "oracle-mcp reusing the server it already has"?

- Context: the proven login runs to 127.0.0.1 in a local process; the user
  said the URL will be "inside oracle-mcp reusing the server it already
  has".
- Exact wording as presented: "Local stdio or hosted?" / "What is
  'oracle-mcp reusing the server it already has'?"
- Response log:
  - 2026-11-18 — user: "hosted". 2026-11-18 — user: "so we are going to
    expose another URL in the FastAPI app to serve as the callback".
    Resolved: hosted; the callback is a new URL on the existing FastAPI app
    in `monocle-mcp`.

#### Q5 — Does the server reuse the spike's IDCS client, and which client id is it?

- Context: the server is the OAuth client toward OIC and needs a client id
  registered with its redirect URIs and the OIC resource scope.
- Exact wording as presented: "Who requests the Okta / IDCS app
  registration for this server, and does it reuse the spike client or get a
  new one?"
- Response log:
  - 2026-11-18 — user: "we already have the clientid is part of the spike
    here:
    [OTCM-151549 spike results](https://warbyparker.atlassian.net/wiki/spaces/OT/pages/10714644510/OTCM-151549+Okta+login+Oracle+IDCS+token+spike+results)".
    Resolved: reuse the spike's public PKCE client
    `WP-OTCM-151549-SPIKE-CLI`, client id
    `80ca07a94d124a4487e8ed61877d46dd`, on the dev1 identity domain stripe.
    It is a public client — the id is not a credential and no secret
    exists. The follow-up asks this raises (redirect URIs, OIC scope, stage
    stripe) are tracked as Q7.

#### Q6 — Which exact OIC monitoring reads are the first tools?

- Context: Q2 fixed read-only; the specific OIC REST reads were not fixed.
- Exact wording as presented: "Which exact OIC monitoring reads are the
  first tools?"
- Response log:
  - 2026-11-18 — user: "prepare a list of read only / monitoring tools you
    will recommend for this first pohase". 2026-11-18 — user: "ok".
    Resolved: the seven reads plus `oic_auth_status` in "First-phase tools"
    are the confirmed first phase.

### Open

#### Q7 — Can the spike client mint an OIC token: OIC scope, redirect URIs, stage stripe?

- Context: the spike client `WP-OTCM-151549-SPIKE-CLI` (id
  `80ca07a94d124a4487e8ed61877d46dd`) lives on the dev1 identity domain
  stripe (`idcs-7c787f6d...`) and today mints Fusion-scoped tokens
  (`urn:opc:resource:fa:instanceid=700741357`; `aud` = the dev1 pod). OIC
  is a different resource server in IDCS: OIC REST rejects a token without
  the OIC instance's scope. The client also only allows the
  `http://127.0.0.1:8765/oauth/callback` redirect. And a stage deployment
  needs a sibling client on the stage stripe — the spike client exists only
  on dev1.
- Exact wording as presented: "Can the spike client mint an OIC token: add
  the OIC instance's resource scope, add this app's redirect URIs
  (`http://127.0.0.1:8040/oauth/callback` for dev, the app's public URL for
  stage), and confirm the dev OIC instance shares the dev1 identity domain
  stripe?"
- Where to ask: Tony (IDCS admin, per OTCM-151549). The paste-ready ask is
  drafted at `tickets/OTCM-158442/tony_message_idcs.md`; pending the user
  sending it. A failed login answers the scope part for free
  (`invalid_scope`) once the login route exists. Blocks the dev manual run
  (PR 3 verification) and stage; not PR 1–2.
- Response log:
  - 2026-11-18 — user: "Q5, prepare the question for Tony to grant that".
    Message drafted at `tickets/OTCM-158442/tony_message_idcs.md`. Awaiting
    Tony's reply.
  - 2026-11-26 — message rewritten after a 2-reviewer + adversarial review.
    Key correction: stop asserting which OIC instance pairs with dev1 (the
    draft's `dev-oic-…-ia` and `dev.yml`'s `oictest2-…-px` are both
    unverified) — ask Tony which dev/test instance the dev1 domain serves,
    grant THAT instance's scope, and align `dev.yml`'s `oic_base_url` to his
    answer. A scope granted for any other instance lets the login succeed
    and 401s every OIC call after. Still pending the user sending it.
  - 2026-11-26 — re-verified against the OTCM-151549 notes: the spike
    client's console name is `MCP Test Dev1` (Tony named it at registration;
    `WP-OTCM-151549-SPIKE-CLI` was only the proposed name and never existed
    in the console). Message now addresses the app by console name with the
    client id as guard, routes the scope grant through the same
    Token-issuance-policy → Add-resources pane used for the FA scope, and
    treats a missing OIC entry in that pane as proof the instance is not on
    this domain. Also from the 2026-11-09 session record: `openid` was not
    offered in the pane (the token endpoint accepts it anyway), and
    "Enforce grants as authorization" WAS checked at create time (Luis's
    user assigned post-activation via the Users tab) — item 4's conditional
    on the OIC resource app stands.
  - 2026-11-26 — the redirect ask (item 2) is droppable: the dev callback
    moved to the already-registered `http://127.0.0.1:8765/oauth/callback`
    (branch `OTCM-158442-use-registered-callback-port`: `config/dev.yml`,
    compose host port, AGENTS.md, test pins; gates green). The message
    keeps the redirect item until the user decides — item 2 can shrink to
    just the assignment confirmation. Revised 2026-11-27: the committed
    default stays 8040; 8765 is now an override —
    `WP_ORACLE_REDIRECT_URI` for direct uvicorn, `MONOCLE_PORT` for
    compose (moves host port and redirect together). Live-validated: the
    login Location carries 8765 with the file pinned at 8040.
  - 2026-11-26 — LOCAL E2E PASSED with real tokens (scratch config
    `/tmp/monocle_e2e/local.yml`: stage AUD + the granted FA scope +
    redirect :8765; app on :8766 behind a header-injecting proxy on :8765;
    cloudflared-minted Access JWT, `ext.lmamani@warbyparker.com`). The
    browser login rode Okta SSO to dev1 IDCS and back; `/oauth/callback`
    200; `whoami` and `oic_auth_status` both answer (session ~1h). NEW
    FINDING: `oic_list_integrations` fails on HTTP 307 — the instance host
    redirects API calls to the regional design-time endpoint
    `https://design.integration.us-phoenix-1.ocp.oraclecloud.com` with
    `integrationInstance=oictest2-axhxufzsltne-px` (answers 401 bare).
    The locked-down client (`follow_redirects=False`, origin-pinned bearer)
    cannot reach the API as configured — a client/config design gap
    independent of the pending scope grant (the grant is still required
    for the design endpoint to accept the token).
  - 2026-11-27 — the callback page now renders the token's details (expiry,
    granted scope, decoded unverified JWT claims; never the raw token).
    The granted-scope row falls back to the JWT `scope` claim (marked
    "from token claims") when the response body omits it. First live
    read: the response body carries NO scope ("not
    returned by IDCS"), but the JWT does — `scope: "openid
    urn:opc:resource:consumer::all"` — and `aud` lists the IDCS domain,
    the dev1 FA pod URL and the FA instance URN, with NO OIC instance
    (consistent with the OIC scope not yet granted). The verification
    loop for Tony's grant is: re-login → a new `aud` entry for the OIC
    instance appears. The token also proves the client identity live:
    `client_name: "MCP Test Dev1"`, `client_id: 80ca07a9…`, domain
    `evdidev1`.
  - 2026-11-27 — three-layer diagnosis of the OIC API path, all live:
    (1) the instance host 307-redirects to the regional design-time
    endpoint, preserving path+query and appending `integrationInstance`;
    (2) design endpoint + token WITHOUT the param → 404 "Fail to retrieve
    service instance metadata … instanceId null" — the token passes the
    front-door auth and fails at instance routing; (3) design endpoint +
    token + `integrationInstance` → 401 — the per-instance audience check
    fires only after routing resolves. Conclusion: Tony's scope grant
    (item 3) is confirmed necessary; the param-less 404 was NOT evidence
    the token suffices. Client fix landed on the branch:
    `oracle.oic_instance` (optional) makes `OicClient` add
    `integrationInstance` to every request; scratch config = design
    endpoint + `oictest2-axhxufzsltne-px`. Post-grant retest: 200 = done,
    403 = role item (item 5) in play.

#### Q8 — When does OTCM-158707's stage setup land, and what is the stage hostname?

- Context: stage deployment and the Cloudflare Access app are the epic's
  own track — OTCM-158707 smoke-tests `whoami` on stage and sets
  `cloudflare.audience` (null in every deployed config today). The live
  two-identity run (S7) and the deployed no-token 401 checks (S9) wait on
  it. The stage hostname is also the redirect URI the stage-stripe client
  needs (Q7). S8 additionally needs a role-less OIC account. The same track
  owns the stage replica-affinity enforcement: memory-only sessions plus a
  stateless transport require single-replica or sticky sessions, so the
  EKS/stage ticket must pin one (S9 checks it). Adjacent, same ticket:
  `repo_rules_unit_test.py`'s `SECRET_REFERENCE` misses the k8s
  `valueFrom:` secret form.
- Exact wording as presented: "When does OTCM-158707 set up the stage
  Access app, and what public hostname does stage get?"
- Where to ask: the parent epic OTCM-158710 / the monocle-mcp owner. The
  repo already carries stage/ott/prod config YAMLs. Blocking only the
  deployed QA scenarios, not any PR.
- Response log:
  - 2026-11-18 — raised by the adversarial plan review (both reviewers);
    refocused after [PR #14](https://github.com/WarbyParker/monocle-mcp/pull/14)
    showed stage provisioning already lives in the epic (OTCM-158707).

## Out of scope (follow-ups)

- Identity-domain changes on the spike client (redirect URIs, the OIC
  scope grant) and a sibling client on the stage stripe. External ask to
  the IDCS admin, tracked as Q7.
- A purpose-named public client (e.g. `WP-MONOCLE-MCP`) replacing the
  spike-named one, for audit and revocation hygiene. Fast-follow
  registration, not a blocker.
- A confidential client for the hosted shape (the spike's remote table
  prefers one). Consciously deferred: the public PKCE client plus redirect
  pinning, the Access gate, and Okta MFA carry the risk; revisit with the
  purpose-named registration.
- Phase-2 read tools: connections, lookups, schedules, agents.
- Per-user rate limiting: OTCM-158704 owns it; the OIC tools inherit the
  `READ_ONLY` budget when it lands.
- A durable encrypted store for more than one replica. Separate ticket.
- ID-JAG (Okta assertion redemption) once TECHSERV-14930 lands. It removes
  the browser login.
- Any write tool.
- From the PR 5 review panel (2026-11-23; triage record
  `monocle-mcp/tmp/pr5_review/triage_plan.yaml`):
  - PR 6: capture real OIC 4xx/5xx bodies at first live contact; extend
    `_ErrorBody`'s fallback fields (e.g. `o:errorDetails`) only for shapes
    actually observed, one test param each.
  - PR 6a `_retry.py`: DECIDED (user, 2026-11-24) — a 429'd GET is retried,
    honoring `Retry-After` capped at `max_delay_seconds`; one comment + one
    test. The monocle twin never retries 429 — not inherited.
  - PR 6a: DECIDED (user, 2026-11-24) — `may_have_reached_oic` deleted with
    `_NEVER_SENT` (zero consumers verified; GET-only needs no mutation
    ambiguity flag).
  - PR 7: generalize the tools import pin matcher (`tools_unit_test.py`) to
    the `common.src.clients` prefix + the oic parametrize rows (moved from PR
    6b per user direction 2026-11-25: 6b does not touch the monocle pin).
  - Post-PR-6 own PR: extract a composable `RouteTemplate` from the two
    `_route.py` twins, with the per-system exception injected; taxonomies /
    `_STATUS_ERRORS` / `_ErrorBody` / `is_outage` stay per-system. Rides with
    it: the monocle twin's template path-char guard (PR 5 fixed the oic side
    only) and the monocle route-test backfill (backslash + pipe cases).
    `parse_retry_after` already moved to `common/src/clients/_retry_after.py`
    in PR 5, including the naive-`now` guard on the monocle twin.
- From the PR 7 review panel (2026-11-25; triage record
  `monocle-mcp/tmp/pr7_review/triage_plan.yaml`), accepted deferrals:
  - Next pin-touching PR: derive the drift guard's surfaces from `PACKAGES`
    (a third client package added to `PACKAGES` without `CONSTRUCTION` opens
    silently today; fires only on that future edit — accepted).
  - PR 8 or later: a competing-MRO-entries precedence test (parent and child
    mapped in one spec, child's text wins) if no PR 8 spec test pins
    precedence through real mappings — behavior is correct by C3
    construction today (accepted).

## Verification

- `make test-unit` and `make check-format` green per PR.
- A manual run in dev (dev-user bypass + a real login once Q7 lands): call
  `oic_auth_status` and the read tools, confirm the token calls OIC as the
  signed-in user, and confirm the client never sees the token.
