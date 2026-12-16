# OEH-98551 — WMS-I-1006: ship-confirm date clamp (planned ship after planned delivery)
- **Ticket**: https://warbyparker.atlassian.net/browse/OEH-98551
- **RICE**: WMS-I-1006
- **Repos**: monocle_integrations
- **Status** (as of 2026-12-16): **CLOSED (Rejected)** — clamp live in prod (v1.0.58); all 15 original stuck shipments + 20 C4 pre-deploy files reprocessed, 11 delivery events redriven and verified. Batch comments 1002453 and 1002585 posted; ticket moved In Progress → Triage → Rejected 2026-12-16. File frozen.
- **Plan**: — (no plan file; incident-driven ticket)

## Outcome
- The clamp shipped: WMS-I-1006 ship-confirm now sends delivery − 3 days as the initial ship date when the file inverts the pair (PR #3101, prod v1.0.58, 2026-12-15).
- SZG6MM64C8 (order TRK989006M) recovered ops-only: corrected file replayed, shipment created clean and confirmed, DLQ'd delivery event redriven, `ActualDeliveryDate=2026-12-14T16:44:50Z` verified in Oracle.
- Fresh create+confirm replays do not reproduce the weight-UOM corruption — no UOM stamp needed on this class of replay.
- 2026-12-16: the other 14 stuck files reprocessed — 13 as one batch (SZKSD6WWQ6 was already done 12-15). Every replay clamped, created, confirmed (CL), archived; Oracle read-backs verified dropoff + clamped initial pickup dates. The 9 DLQ'd delivery events redriven and every `ActualDeliveryDate` verified; DLQ 0/0.
- 2026-12-16: batch summary posted on OEH-98551 (comment 1002453); the 11 non-terminal delivery tickets assigned to Luis, commented "Consolidated into OEH-98551", Rejected (comment ids 1002454–1002466). The 13 FR tickets were already Rejected.
- 2026-12-16 (C4 follow-up batch, ~50 pre-deploy files in the 12-14/12-15 Error folders): classified into 5 classes before batching — 20 date-clamp (replayed: all created + confirmed CL, clamped pickup = RDD − 3 days on every one), 2 confirm-rejected (replayed, re-errored on duplicated staged lines as the adversarial review predicted; parked, re-errors auto-filed as OEH-99260/99261), 17 BIP-outage (shipment confirmed 12-14; only the post-confirm tracking-ref step timed out — no replay needed; routed to the on-call person to resolve with evidence), 9 already reprocessed by the on-call wave, 2 Oracle↔OMG staged-line divergence (parked).
- 2026-12-16 (C4): 2 delivery redrives (OEH-99190, OEH-99212) verified in Oracle; 16 tickets Rejected with per-shipment evidence comments (1002558–1002573) and assigned to Luis; park comments on OEH-99139/99140 (1002574/1002575). Batch comment 1002585 posted; OEH-98551 moved In Progress → Triage → **Rejected**.

## What shipped
- [monocle_integrations #3101](https://github.com/WarbyParker/monocle_integrations/pull/3101) — ship-date clamp. MERGED `efbfe7599` (2026-12-15); commits `5dad0aed4` (clamp), `9d932783d` (full ISO parsing), `afc6fcb96` (datetime format + full-datetime comparison).
- Tag **v1.0.58** — prod deploy 2026-12-15 16:26 ET, all 9 CD jobs green. Carries the clamp plus seven other merged commits.

## Decisions
### Functional clarifications (Q&A)
1. Which field to correct on replay: PlannedShipDate only; RequestedDeliveryDate stays (Luis proposal, OEH-98551 comment 2026-12-14; superseded by #2).
2. The temporary rule: ship > delivery ⇒ ship = delivery − 3 days, then replay the stuck files (Emma, OEH-98551 comment 2026-12-15 14:41). She fixes the source for future orders; the clamp covers orders already in the WMS.
3. Replay approved, with Alexis Tomacruz / Joel Malchuk sign-off requested on Oracle's use of planned ship date (Alex Wiley, OEH-98551, 2026-12-15).

### Design decisions (ours)
1. Guard lives in code, not only in the replayed files: orders already in the WMS keep shipping with placeholder dates until the source fix lands (Emma's ask, 2026-12-15).
2. Clamp output keeps the delivery value's datetime format (`2026-12-29T00:00:00`): ~33k real WMS-I-1006 files all carry `T00:00:00`; a bare date would be a shape no file sends (Johnny Coral review, PR #3101, 2026-12-15).
3. The guard compares full datetimes, not calendar days: a same-day inversion (ship T10:30, delivery T00:00) is the same Oracle violation and now clamps too (Luis, review response, 2026-12-15).
4. Anything odd passes through with a warning instead of crashing the file: unparseable values, missing values, mixed timezone-aware/naive pairs.

## Evidence
- 56 module unit tests; full coverage gate green on `afc6fcb96` (10631 passed, 100.00%).
- Format census: ~33k real files under `integrations/astrid/data/s3_files/` — every PlannedShipDate/RequestedDeliveryDate carries `T00:00:00`.
- Prod failure evidence: OEH-98551 comments (15 stuck files; SZG6MM64C8 readback PlannedShipDate 2027-01-04, RequestedDeliveryDate 2027-01-01).
- Replay (2026-12-15 16:30 ET): run `eafa11cc-e582-48f1-985d-0d6b8aa0e4fe` created SZG6MM64C8 (txn 300001093999883), confirmed, archived. Header clean: GrossWeight/WeightUOMCode null, ManualWeightVolumeFlag=true.
- Redrive (2026-12-15 16:35 ET): SQS `a9306003-8783-4b4d-a1e0-62f008b65155` → handler request `2bca000a` → `shipmentTransactionRequests` 201 → delivery date logged; read-back `ActualDeliveryDate=2026-12-14T16:44:50+00:00`; DLQ 0 before/after.
- Batch replay (2026-12-16): 13 unchanged-bytes Error→In copies with ticket suffix; the clamp fired on all; TransactionIds 300001094641527–300001094670984; all CL. SZFPDKBTBZ (both dates past) clamped to 2026-12-11 and confirmed.
- Batch redrives (2026-12-16): 9 verbatim DLQ payloads resent to the source fifo (Oracle-Tech-Team role); all consumed first-receive; per-TN `ActualDeliveryDate` read-backs match; DLQ 0/0.
- Consolidation (2026-12-16): REST token only (no MCP); JQL status sweep, per-ticket assign → comment → Reject; all 11 verified Rejected and assigned Luis.
- C4 replay (2026-12-16 08:53 ET): 22 unchanged-bytes Error→In copies with ticket suffix after a MANDATORY adversarial review of both scripts (REPLAY GO / REDRIVE GO; report `/tmp/oeh_c4_panels/review_report.md`). 20/20 clamp+confirm+archive verified in one Insights query; TransactionIds 300001094805711–300001094855382; read-backs show `InitialPickupDate` = `UltimateDropoffDate` − 3 days on all 20.
- C4 redrives (2026-12-16 08:57 ET): 2 verbatim DLQ payloads resent to the source fifo (Oracle-Tech-Team role, dedup `OEH-99XXX-redrive-202612160900`); `ActualDeliveryDate` read-backs byte-match the payloads; DLQ 0/0 before/after.
- C4 re-errors: OEH-99260 (LZ7E6CA49E, ship set 300001078704779 — 4 staged lines vs 2 order lines) and OEH-99261 (LZDCNYQVN5, ship set 300001078693870 — 5 staged lines vs 2) auto-filed 08:53; `shipmentLines?q=ShipmentSet=<set>` line-count check is now the pre-replay gate for the confirm-rejected class.

## Test data
- Prod replay executed on FR SZG6MM64C8 (delivery DLQ ticket OEH-99058): corrected file uploaded with `_OEH-98551` suffix, per `tickets/OEH-99058/missing-shipment-replay-recipe.md`.

## Open items
- 17 BIP-outage tickets (12-14 15:20–15:24 outage; shipments confirmed, only tracking-ref step failed, re-synced 12-15) — resolve with evidence, no replay. Routed to the on-call person (Ariel Sperduti, week of 12-14).
- Staged-line divergence group (parked, data fix not replay): OEH-99139/99140 + re-errors OEH-99260/99261; class-5 pair LZ7QHQJQJW / LZT2Q7VJGS.
- Durable weight-UOM fix (create-stamp) — parked on branch `OEH-98551-wms-i-1006-create-weight-uom`; needs an OTCM key.
- IN-I-2017b follow-up (same date pair, pick/ship side) — drafted, not filed.

## Artifacts
- Replay/redrive recipe: `tickets/OEH-99058/missing-shipment-replay-recipe.md` (all phases DONE 2026-12-15, incl. the Argon/Oracle-Tech-Team credential split; Batch mode + consolidation procedure added 2026-12-16; C4 findings — 5-class classification, BIP-outage no-replay, staged-line pre-check — added 2026-12-16).
- Batch evidence comment: `tickets/OEH-98551/oeh98551_batch_replay_complete_comment.md` (posted as comment 1002453). Batch workspace: `/tmp/oeh98551_batch/` (verifier reports, scripts, adversarial review).
- C4 batch: comment draft `tickets/OEH-98551/c4_batch_replay_complete_comment.md` (posted as 1002585, user-edited); per-ticket comment source `tickets/OEH-98551/c4_batch_consolidation_comments.md`; workspace `/tmp/oeh_c4_batch/` (scripts, classification, Insights dumps), review `/tmp/oeh_c4_panels/review_report.md`.
- PR description: `monocle_integrations/tmp/pr_description.md`; review replies: `monocle_integrations/tmp/pr_comment_replies.yaml` (posted).
- Related: skill `oeh-delivery-dlq-weight-uom` (replay hazard); notes `projects.WMS-I-1006.OEH-94147.md` (same integration, frozen).
