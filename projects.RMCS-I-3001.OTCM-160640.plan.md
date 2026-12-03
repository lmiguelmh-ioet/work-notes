---
name: RMCS-I-3001 Sub-day PoD window parameters
overview: "Implement OTCM-160640: make the PoD report window time-capable end-to-end — DM parameter masks (yyyy-MM-dd'T'HH:mm:ss), monocle sends ISO to BIP, and the OIC scheduled integration stops truncating the window to day — so a sub-day schedule frequency selects only its own deliveries."
todos:
  - id: dm-dev1
    content: "DM mask change (2 params -> yyyy-MM-dd'T'HH:mm:ss) uploaded to dev1 + byte-verified; originals kept for rollback"
    status: completed
  - id: dm-dev1-ab
    content: "dev1 A/B via the live .xdo report: sub-day honored, disjoint window empty, full-day works, cross-midnight 6 rows no dupes, order-scoped branch unaffected, fractional seconds parse"
    status: completed
  - id: monocle
    content: "monocle PR: PoD reader sends .isoformat() + unit tests + contract consts (branch OTCM-160640-rmcs-i-3001-pod-window-iso, fast checks green)"
    status: completed
  - id: dm-stage
    content: "DM mask uploaded to stage pod (schedule paused by user), byte-verified, A/B green: sub-day in 4 rows / out 0 / full-day 4 / fractional parses / order-scoped 2"
    status: completed
  - id: oic
    content: "OIC integration: NO CHANGE — stage CloudWatch logs (2026-12-02) show the live integration already sends contiguous 30-min time-bearing windows; #1003's IAR export is stale vs live (repo-hygiene refresh is a follow-up, not a gate)"
    status: completed
  - id: catalog
    content: "Paired .xdm.catalog re-export from dev1 BIP UI (USER STEP) + embedded-SQL byte-match verification"
    status: completed
  - id: prs
    content: "Open the two code PRs (oic-cloud stacked on #1211; monocle off main) with deploy-sequencing notes; QA evidence comment on OTCM-160640"
    status: completed
isProject: false
---

# RMCS-I-3001 Sub-day PoD window parameters (OTCM-160640)

**Status (2026-12-02):** dev1 proof complete (DM mask + all A/B acceptance checks green). Monocle change coded and green. Stage DM upload awaiting write confirmation. OIC integration fix identified (user step in designer).

- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-160640
- **FSD**: Schedule Basis "Daily basis or specific frequency"; open item "Job Scheduling frequency -> Aimee/Joel" (frequency value is theirs to set; window correctness at any frequency is this change).

## The three-layer window chain (each layer was day-grained)

OIC schedule -> watermark -> monocle -> BIP DM:

1. **OIC integration** `WP_RMC_I_300_PRO_OF_DEL_UPL_IN_R_01.00.0000` (in open PR #1003, not on main) — **LIVE IS ALREADY TIME-CAPABLE, NO CHANGE.** Stage CloudWatch (2026-12-02, 30 consecutive runs): contiguous 30-min windows with time-of-day (`from_date=2026-12-02 20:30:01, to_date=2026-12-02 21:00:00`), each run's `to` = next run's `from`. Prod: 0 invocations in 72h (schedule not running there yet). The IAR export in #1003 is STALE vs live: it still shows day-truncating expressions (processors 3566/3612 `[Y0001]-[M01]-[D01]`) and a MINUTELY/10 schedule, while live runs 30-min time-bearing windows — repo-hygiene follow-up: user re-exports live and refreshes #1003 (not a gate for this ticket).
2. **Monocle** `POST /rmcs/proof-of-delivery-upload` parses the ISO body params as datetimes (pydantic native — no API change), but the PoD reader re-formatted them `%m-%d-%Y %H:%M:%S` for BIP -> fix: `.isoformat()`.
3. **BIP DM** `WP_RMCS_PROOF_OF_DELIVERY_DM` declared both params `xsd:date` mask `MM-dd-yyyy` -> discarded time-of-day -> 30-min windows collapsed (only the cross-midnight-UTC run loaded rows). Fix: mask `yyyy-MM-dd'T'HH:mm:ss` (RMCS-I-3003 sibling pattern). Query text byte-identical; the `.xdo` report embeds no param format.

## The fix per layer

| Layer | Change | Where |
|---|---|---|
| DM | 2x `format="MM-dd-yyyy"` -> `format="yyyy-MM-dd'T'HH:mm:ss"` + `.sql` header comment | oic-cloud, stacked on #1211 |
| monocle | PoD reader params -> `.isoformat()`; tests + contract consts | monocle_integrations, off main |
| OIC | none (live already time-capable; IAR refresh is repo hygiene) | — |

Adhoc route ($From_Date/$To_Date schedule params) passes through the XSL — users can enter ISO datetimes once the mask lands; no change.

## Deploy order per pod (hard gate: DM first)

**DM mask -> monocle.** No OIC step.

- DM before monocle: old US strings won't parse against the new mask.
- Stage hazard: the stage OIC schedule fires every 30 min; between the stage DM upload and the monocle stage deploy, runs parse-fail (old monocle US strings vs new mask) — minimize the gap: pause the OIC schedule (user, OIC console) -> DM upload -> monocle stage deploy -> resume.
- Prod: DM promotes with stack merge -> monocle prod deploy (schedule not running in prod yet, so no pause needed).

## dev1 evidence (2026-12-02, via the live .xdo report object)

| Check | Window / input | Result |
|---|---|---|
| Sub-day honored | 10-04 22:00 -> 22:30 | 2 rows (TP2SXG00DD @ 22:13:13); echo `2026-10-04T22:00:00.000+00:00` |
| Disjoint sub-day | 10-04 08:00 -> 09:00 | 0 rows |
| Full day | 10-04 00:00 -> 23:59:59 | same 2 rows |
| Cross-midnight, no dupes | 10-04T12:00 -> 10-05T12:00 | 6 rows, all SUB_LINE_IDs distinct |
| Order-scoped branch | P_ORDER_NUMBERS=TP2SXG00DD | 2 rows (unaffected) |
| Fractional seconds | `22:00:00.123456` | parses (fraction dropped); monocle `.isoformat()` microseconds safe |

Rollback: originals at `/tmp/otcm160640/{dev1,stage}/_datamodel.ORIGINAL.xdm`.

## PR breakdown

- **PR 1** — `[OTCM-160640] Make the PoD DM window parameters time-capable` — oracle-integration-cloud — DM `.sql` header comment + paired `.xdm.catalog` re-export (user step) — stacked on #1211 (stack blockquote extended, `gh stack link`) — ~15 lines.
- **PR 2** — `[OTCM-160640] Send the PoD report window to BIP in ISO format` — monocle_integrations — reader + unit test + `test/contract/__init__.py` consts — off main — ~30 lines.
- **Follow-up (not a PR of this ticket)** — live re-export of the RMCS-I-3001 OIC integration to refresh #1003's stale IAR (day-truncating expressions + MINUTELY/10 vs live's time-capable 30-min windows).

## QA test-scenario matrix

- **AC sub-day selectivity** — dev1 ✅; re-run on stage after the stage upload; end-to-end via the live 30-min OIC schedule after monocle stage deploys.
- **AC cross-midnight, no duplicates** — dev1 ✅ (6 rows, distinct SUB_LINE_IDs).
- **AC once-a-day schedule keeps working** — dev1 ✅ full-day window.
- **AC order-scoped branch unaffected** — dev1 ✅.
- **Boundary dedup** — live windows are contiguous (~1s skew between one run's `to` and the next run's `from`); inclusive bounds can re-emit a boundary row, covered by the existing `NOT EXISTS ORA_PROOF_OF_DELIVERY` guard (same as today's intra-day overlap).
- **Frequency open item (Aimee/Joel)** — independent: live already runs 30-min; any interval they pick works once windows are time-capable.

## Risks

- **Stage swap gap**: stage OIC fires every 30 min; old monocle + new mask = parse failures between the two changes — pause the schedule for the swap (see deploy order).
- **IAR staleness**: #1003's export does not reflect the live integration (day-truncating pictures, 10-min schedule). Not functionally gating, but the repo backup is wrong until refreshed.
