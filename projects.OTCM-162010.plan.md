# OTCM-162010 — Split plan for PR #67 (session-sharing app)

> **ABANDONED 2026-12-17 10:45** — johnny-coral-wp approved #67 directly, so the
> stack merged as-is: #55 (`47e1e14`) and #67 (`2fc778e`) are on main; #75 is
> pending his re-approval. Slices 1–3 shipped as PRs #77–#79 (closed unmerged,
> superseded), slice 4 had a pushed branch only; all four slice branches are
> deleted. Kept for the record.

Approved 2026-12-17: split PR #67 into 8 stacked PRs. Base of the stack:
`OTCM-162010-session-sharing-infra` (PR #55). Source of truth for file contents:
`OTCM-162010-session-sharing-app` @ bf9aa0c (includes the review fixes).

Mechanics per slice: branch off the previous slice, take its files from the app
branch, run `make check-format` + `make check-coverage` (100% gate), commit, push,
open PR with base = previous slice branch, `gh stack link` the chain. PRs 1–7 are
inert (nothing injects the peers client until PR 8). After PR 8 opens: retarget #75
onto it, close #67 as superseded with a comment linking the stack.

Bugbot triage on #67 is decided; replies drafted but NOT posted:
`tmp/pr_comment_replies.yaml` (block `- pr: 67`; fixes reference bf9aa0c).

| # | Title | Est. lines | Files |
|---|-------|-----------|-------|
| 1 | `[OTCM-162010] Add session-sharing contracts and store primitives` | ~185 | `common/src/sessions/_peers.py`, `_store.py`, `_store_unit_test.py`, `__init__.py` (`testing.py` moved to 5: its consumers cover it there) |
| 2 | `[OTCM-162010] Add the peers session client` | ~510 | `common/src/clients/peers/`: `_client.py` TRIMMED to resolver + ctor + fetch + locate (drop `broadcast_invalidate`, `_invalidate_one`, `INVALIDATE_PATH`), matching test subset, `__init__.py` partial |
| 3 | `[OTCM-162010] Add the session invalidation broadcast` | ~300 | `_client.py` completed (broadcast + retry + race comment), invalidate tests, `__init__.py` final |
| 4 | `[OTCM-162010] Add the internal sessions app` | ~430 | `apps/mcp_server/src/internal_app.py`, `internal_app_unit_test.py` |
| 5 | `[OTCM-162010] Adopt peer sessions in the OIC auth` | ~385 | `common/src/sessions/testing.py` (FakePeers; moved from 1) + `common/src/clients/oic/`: `_auth.py`, `_errors.py`, `_client.py`, `__init__.py`, `testing.py` + tests; the 6 oic tools' error-map entries (+2 each) + their tests; `tools/registry_unit_test.py` |
| 6 | `[OTCM-162010] Broadcast logins and locate sessions in the tools` | ~240 | `apps/mcp_server/src/oauth.py` + test, `tools/oic_auth_status.py` + test, `tools/ports.py`, `tools/testing.py` |
| 7 | `[OTCM-162010] Add peers config knobs` | ~140 | `common/src/config.py` + test, `config/dev.yml`, `config/us-east-1/{ott,prod,stage}.yml`, `config/us-west-2/{prod,stage}.yml` |
| 8 | `[OTCM-162010] Wire session sharing in the app lifespan` | ~410 | `apps/mcp_server/src/app.py` + test (embedded server, peers build/close, httpx2 WARNING), `infrastructure/modules/monocle-mcp-api/{main.tf,mesh.tf}`, `docs/connect-a-client.md` |

Watch out:
- Slices 2/3 share `_client.py`: trim in 2, complete in 3 (edit, not file checkout).
- The `PeerSessions` protocol (slice 1) declares all three operations; `FakePeers`
  implements them, so no slice-2 gap.
- Shared `conftest.py` files can import across slices; the coverage gate runs the
  whole suite per slice checkout — verify collection per slice.
- Review fixes already inside: store skew (1), max-TTL + ge=1 (2), broadcast race
  comment (3), adoption + fetch race comment (5), httpx2 level (8).
