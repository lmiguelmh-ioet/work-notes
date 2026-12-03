# OTCM-160640 — RMCS-I-3001: Sub-day PoD window parameters
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-160640
- **RICE**: RMCS-I-3001
- **Repos**: monocle_integrations, oracle-integration-cloud
- **Status**: Done (as of 2026-12-03)
- **Plan**: [projects.RMCS-I-3001.OTCM-160640.plan](projects.RMCS-I-3001.OTCM-160640.plan.md)

## Outcome
- The PoD report window is time-capable end to end: a sub-day OIC schedule frequency selects only its own window's deliveries instead of collapsing to day boundaries.
- Verified live on TEST: 35 contiguous 30-minute scheduled windows post-deploy, 38/38 invocations HTTP 204, all six FBDI imports SUCCEEDED (Run Evidence comment 995621).
- Prod keeps the old mask and old monocle format, which stay compatible until both layers promote (DM stack first, then monocle).

## What shipped
- PR [#1246](https://github.com/WarbyParker/oracle-integration-cloud/pull/1246) (oracle-integration-cloud, stacked on #1211 in stack #1182) — DM `.sql` header comment + paired `.xdm.catalog` re-export — OPEN, merges at PROD promotion.
- PR [#3013](https://github.com/WarbyParker/monocle_integrations/pull/3013) (monocle_integrations, off main) — PoD reader sends `.isoformat()` + unit test + contract consts — OPEN.
- Stage deploy `vstage484` (monocle commit `ea8abf1c4`), 2026-12-02 21:28 UTC.
- DM mask v2 (`yyyy-MM-dd'T'HH:mm:ss` on both window params) uploaded to the dev1 and TEST pods 2026-12-02; live query text byte-identical to the PR export and repo `.sql` (sha256 `8153d5b9…`, 80,155 bytes).
- Jira Run Evidence comment 995621 with 12 attachments (2 raw CloudWatch pulls, 10 BIP probe XMLs).

## Decisions
### Functional clarifications (Q&A)
1. The schedule frequency value (Daily vs specific frequency) is Aimee/Joel's to set — window correctness at any frequency is this change (FSD open item "Job Scheduling frequency").
2. AC4's ~30-minute budget starts once RMCS-I-3003 has identified the contract — evidenced at submission degree only (ticket AC text).

### Design decisions (ours)
1. Kept `xsd:date` and widened the input mask instead of `xsd:dateTime` — the RMCS-I-3003 sibling pattern; query text unchanged.
2. Monocle sends `.isoformat()` — the new mask requires ISO; OIC already sent ISO windows.
3. No OIC integration change — stage CloudWatch showed the live integration already sends contiguous 30-min time-bearing windows; #1003's IAR export is stale vs live.
4. Deploy order per pod: DM mask first, then monocle — old US-format strings do not parse against the new mask.

## Evidence
- 2026-12-02 → 2026-12-03, stage → fa-evdi-test (TEST): 35 scheduled 30-min runs + 3 manual order-scoped triggers; windows contiguous; 5 row-bearing scheduled windows (3, 5, 1, 3, 3 rows) + S3's order run (2, TR5SJD003K); ESS imports 128300431, 128300991, 128301764, 128304388, 128304951, 128305190 all SUCCEEDED.
- 2026-12-02 probes: stage pod over 2026-11-02 data (4/0/4/4/2 rows), dev1 over 2026-10-04/05 data (2/0/2/6/2 rows).
- Jira evidence comment id 995621.

## Test data
- Skill: `rmcs-test-data`. Orders: stage TP51K801FZ, TPVCACG06T, TR5SJD003K; dev1 TP2SXG00DD, TP31CW017Q, TP31VCG0D6. Probe windows: stage 2026-11-02, dev1 2026-10-04/05.

## Open items
- PRs #1246 (in stack #1182) and #3013 merge at PROD promotion; prod deploy order DM stack → monocle (prod schedule not running yet).
- Live re-export of the RMCS-I-3001 OIC integration to refresh #1003's stale IAR (repo-hygiene follow-up).
- Frequency value (Aimee/Joel) — FSD open item; any interval works now that windows are time-capable.

## Artifacts
- Ticket folder: `tickets/OTCM-160640/` (ticket.md, comment drafts, `evidence_pack/` with the 12 uploaded files).
- FSD: Schedule Basis "Daily basis or specific frequency".
- Related notes: [projects.RMCS-I-3001.OTCM-159624](projects.RMCS-I-3001.OTCM-159624.md) (stack parent), [projects.RMCS-I-3003.OTCM-158835](projects.RMCS-I-3003.OTCM-158835.md).
