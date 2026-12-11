# OTCM-161531 — OM-I-3015: skip SF orders for EasyPost tracking numbers and purge their table rows
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-161531
- **RICE**: OM-I-3015
- **Repos**: monocle_integrations, oracle-integration-cloud
- **Status** (as of 2026-12-11 10:16 ET): **CLOSED 2026-12-11 — Jira status Done** (moved by QA after Run Evidence comment 1000345). This file is now frozen. Follow-ups outliving the ticket: PR #3078 (route drop, in review), PR #3042 (AC3 skip endpoint, in review), the 2 Veho FAILED records re-drive (manual ops step, per-record confirmation required), a deploy-capable OAuth client for prod OIC deploys (IDCS role grant, external). Prior state: PRs #3036/#3037/#3044 merged, live on prod; prod table cleaned (146,389 SF rows deleted, verified `matched=0` again 2026-12-11); OIC PR #1259 merged and deployed by hand in the prod console; first prod run closed — **9 of 11 trackers CREATED**
- **Plan**: none (no Cursor plan file)

## Outcome
- Monocle no longer writes tracking references for SF-sourced orders. Only OMG orders get EasyPost tracking numbers.
- A new operator route deletes the existing SF rows from the tracking-references table. Verified on stage: 51 SF rows removed, zero failures, OMG rows untouched. Prod: 146,389 SF rows removed, 11 OMG rows untouched.
- The one-off cleanup route is dropped now that the table is clean (PR #3078, open). Prod no longer carries the finished operator endpoint.
- OM-I-3015 is live on prod OIC: first scheduled run 2026-12-07 22:30 ET enqueued the 11 OMG rows. 9 EasyPost trackers created; 2 records terminally FAILED because their tracking codes carry no carrier hint (EasyPost 422 `TRACKER.NO_CARRIER_FOR_CODE`).

## What shipped
- PR [#3036](https://github.com/WarbyParker/monocle_integrations/pull/3036) — stop writing SF tracking references. MERGED.
- PR [#3037](https://github.com/WarbyParker/monocle_integrations/pull/3037) — the SF cleanup route `POST /easypost/tracking-references/sf/delete`. MERGED 2026-12-07 (squash `28a76597`).
- Tag `vstage489` — stage deploy of #3037; all 4 CD jobs green.
- Tag `v1.0.51` — prod deploy from main `28a76597`. COMPLETE 2026-12-07 19:28 local: all 9 cd-pipeline jobs green, both prod health checks passed (teammate approval at the gate).
- PR [#3042](https://github.com/WarbyParker/monocle_integrations/pull/3042) — the stale-PENDING skip endpoint (stack [#3043](https://github.com/WarbyParker/monocle_integrations/stack/3043)). Open.
- PR [#1259](https://github.com/WarbyParker/oracle-integration-cloud/pull/1259) (oracle-integration-cloud, Agustin) — registers OM-I-3015 in prod and stage, daily 22:15 America/New_York. Our commit `b328e68a` adds the missing OM-I-3015 row to `OIC/Lookups/prod/WP_CMN_INT_UTIL_LKP.csv` (only `InstanceName` differs from the live stage row: UAT → PROD; verified against the live stage download). Follow-up `3c1a72bc` swaps the row's emails to the file's standard (`oracle-tech-team@warbyparker.com,dan.morel@warbyparker.com`). Follow-up `145a0a35` moves `Non Payables` from col 53 (`facility`) to col 50 (`payableModule`) — the prod and stage lookup CSVs order cols 50–53 differently, so the verbatim stage copy had landed the value in the wrong column (caught by the user, confirmed by two independent audit agents). MERGED 2026-12-07 20:15 ET (`53bb5953`); prod deploy task running (IAR + schedule + lookup).
- PR [#3044](https://github.com/WarbyParker/monocle_integrations/pull/3044) — maps the VEHO scac to EasyPost's `Veho` carrier (AC4). MERGED 2026-12-08 (squash `933bc5654`).
- PR [#3078](https://github.com/WarbyParker/monocle_integrations/pull/3078) — drops the one-off SF cleanup route added in #3037, its provider member, and its tests (AC2's "drop the route once the table is clean"). OPEN.

## Decisions
### Functional clarifications (Q&A)
1. SF rows are never written to the tracking-references table; monocle only transmits EasyPost delivery events for SF orders (ticket reporter Gabriel Viera, Jira).
2. The cleanup route is permanent and carries no feature flag (Luis, chat, 2026-12-07).
3. No backup requirement inside the route; the operator takes a full table backup before running it (Luis, chat, 2026-12-07).

### Design decisions (ours)
1. Minimal single-file route: one routes file plus colocated unit test, router wiring, and the `DELETE_SF_TRACKING_REFERENCES` provider enum entry.
2. The route lives on the business Lambda's IAM-auth function URL and is invoked with SigV4 (`curl --aws-sigv4`, the house idiom; CI uses it).
3. The operator loops dry-run then execute until `matched=0`; `dry_run` defaults to true. Response: `{dry_run, matched, deleted, delete_failed, by_status}`.
4. Scan with a FilterExpression: the table has no `source` GSI. The route uses the low-level DynamoDB client, so items arrive typed (`{"S": ...}`) and the filter value is the wire shape.
5. Delete each scanned page before reading the next: bounded memory and steady progress on a ~141k-row table.
6. Logging per Luis's directives: per-page failed ids at ERROR in full, per-page progress at INFO with running totals, and an end-of-run summary with the count plus the first 50 ids.
7. The Lambda role allows `BatchWriteItem` but not `TransactWriteItems`, so deletes are batch writes, not transactions.

## Evidence
- 2026-12-07, stage: full backup 3,242 items (3,191 OMG + 51 SF: 45 CREATED, 3 SKIPPED, 3 no-status). Dry run matched 51. Execute deleted 51 with 0 failures. Verify dry run matched 0. Rescan: 3,191 items, OMG untouched.
- Stage backups: `integrations/OM-I-3015/data/table-backup-out/20261207T233718Z/` (pre) and `20261207T234546Z/` (post).
- CloudWatch: group `/aws/lambda/oic-monocle-integrations-lambda-stage-us-east-1`, stream `2026/12/07/[$LATEST]615c670ffa324559a1dc186fef44ce4c`, filter `"SF tracking reference delete"`. Per-page progress lines worked (2 pages, 45→51).
- 2026-12-07, prod: pre backup 146,400 items (146,389 SF PENDING + 11 OMG PENDING). Dry run matched 146,389, exactly the backup profile. Execute deleted 146,389 with 0 failures in one invoke (~2.5 min). Verify dry run matched 0. Post backup: 11 items, all OMG, all PENDING — untouched.
- Prod backups: `integrations/OM-I-3015/data/table-backup-out/20261208T003129Z/` (pre) and `20261208T003759Z/` (post).
- 2026-12-07 22:30 ET, prod first scheduled run: OIC instance `rQ2zr_KzEfG38jWQnTZeJA` COMPLETED (invoke 11.6s, no error milestones). Monocle `POST /easypost/tracker/sync` 200 — retrieved 11 PENDING OMG rows, all ENQUEUED, 0 failures (request id `cfd5d8f5-deca-4b11-a01c-1ec9964c1cb7`). EasyPost `POST /v2/trackers` returned 401 UNAUTHORIZED on all 11: the prod secret `oic-monocle-integrations/prod/easypost` had an empty `api_key` (LastChangedDate 2026-05-26). DLQ (`...-tracking-reference-sync-dead-letter.fifo`) empty; messages retrying with 900s visibility, maxReceiveCount 4.
- 2026-12-07 ~22:41 ET: Luis wrote the production EasyPost API key into `oic-monocle-integrations/prod/easypost` `api_key` (key from the EasyPost dashboard, account access via Luis Abrie / Helios team).
- 2026-12-07 22:45 ET redelivery: **8 of 11 records → CREATED** (`2258f4bd`, `7a8d81df`, `e71826da`, `a4fc2ca1`, `9bdcc4cc`, `7555b015`, `ee274c16`, `a8914330`), zero 401s on fresh containers. Remaining 3 (`924111ca`, `81470ccd`, `07474677`) 401'd again on warm containers caching the old key; attempt 3 of 4 due ~23:00 ET. One `422 TRACKER.NO_CARRIER_FOR_CODE` seen in the stream — watch if a straggler keeps failing (data issue, not credential). Log group `/aws/lambda/oic-monocle-integrations-events_handler_lambda-prod-us-east-1`.
- 2026-12-08 overnight (attempts 3–4, ~23:00 and ~23:15 ET): `924111ca` → **CREATED** (attempt 3). `81470ccd` and `07474677` failed attempts 3 and 4 with **422** `TRACKER.NO_CARRIER_FOR_CODE` — both send `create_tracker` with no carrier hint (`VH8KRYNWX546JR`, `VH2DVWY1VYB8FF` — `VH` codes, unlike the USPS/UPS rows that carried `carrier`). Marked terminally **FAILED** at ~23:30 ET (error field cleared by the terminal update). Queue and DLQ both empty; monocle consumes the exhausted message and records FAILED in the table. Final: **9 CREATED, 2 FAILED**.
- 2026-12-11 14:37 UTC, prod: final verification dry run of the delete route ahead of the drop — HTTP 200, `matched=0`, `by_status={}` (invoker `oic4`, instance id `sf-delete-final-verify-20261211T1437Z`). Recorded in PR #3078.
- 2026-12-11, Run Evidence comment [1000345](https://warbyparker.atlassian.net/browse/OTCM-161531?focusedCommentId=1000345) posted with 7 attachments (ids 379832–379838): stage and prod cleanup logs, the 2026-12-11 verify logs, the live prod rescan (2,621 rows, all OMG), scrubbed pre/post backup counts, and the empty AC1 exclusion-log query. Local copies: `tickets/OTCM-161531/qa/`. QA moved the ticket to Done the same day.

## Test data
- Backup script: `integrations/OM-I-3015/scripts/backup_tracking_references_table.py`.
- Invoke path: `lambda-function-url-invoke` skill; stage profile `oic`, prod profile `oic4` (never `oic3`, no invoke grant).
- Prod table: `oic-monocle-integrations-prod-tracking-references` (us-east-1), ~141k PENDING rows, ~100% SF-sourced.

## Open items
- Reprocess the 2 FAILED records (`81470ccd` = `VH8KRYNWX546JR` order `TQRPAA012D`, `07474677` = `VH2DVWY1VYB8FF` order `TQRVB700TJ`): the durable fix shipped (VEHO → `Veho` in the scac→carrier map, PR #3044, merged 2026-12-08). What remains is the one-off re-drive: reset FAILED → PENDING (or re-enqueue) so the next sync creates their trackers with the carrier hint. Writes need explicit confirmation per record.
- PR #3042: merge main after the cleanup-route drop (#3078). #3042 touches the same four shared files the drop edits (`_easypost/__init__.py`, `_router.py`, `_router_unit_test.py`, `_providers.py`); whichever merges second resolves a few-line conflict on the import/wiring/enum lines.
- The prod deploy needs a deploy-capable OAuth client: the first `.env.prod` client was read/run-scoped (import 401, 20:24); a second client authenticated but was also refused on the import (401, 21:37). Both times prod stayed unchanged. The client needs a design-time write role (ServiceDeveloper or ServiceAdministrator) granted on the prod OIC instance in IDCS. This deploy was done by hand in the console instead.
- Secret rotation note: monocle caches secrets at Lambda container init; a secret update takes full effect only as containers recycle (mixed 401/success seen for ~15 min after the EasyPost key fix).
- Stage-only `OM-I-3015B` needs the same cols 50–53 translation if it is ever promoted to prod.

## Artifacts
- PRs: #3036, #3037, #3042 (stack #3043).
- Deploys: `vstage489` (stage, green), `v1.0.51` (prod, complete 19:28).
- Review scratch: `/tmp/pr3037_review/`, `/tmp/pr3037_review2/` (two light-panel rounds; both fixed in `d157aaa48`).
