# OEH-98551 — WMS-I-1006: ship-confirm date clamp (planned ship after planned delivery)
- **Ticket**: https://warbyparker.atlassian.net/browse/OEH-98551
- **RICE**: WMS-I-1006
- **Repos**: monocle_integrations
- **Status** (as of 2026-12-15): OPS COMPLETE — clamp live in prod (v1.0.58), first stuck shipment replayed, its delivery date restored. Ticket In Progress; evidence comment drafted for the user to post. 14 stuck files remain.
- **Plan**: — (no plan file; incident-driven ticket)

## Outcome
- The clamp shipped: WMS-I-1006 ship-confirm now sends delivery − 3 days as the initial ship date when the file inverts the pair (PR #3101, prod v1.0.58, 2026-12-15).
- SZG6MM64C8 (order TRK989006M) recovered ops-only: corrected file replayed, shipment created clean and confirmed, DLQ'd delivery event redriven, `ActualDeliveryDate=2026-12-14T16:44:50Z` verified in Oracle.
- Fresh create+confirm replays do not reproduce the weight-UOM corruption — no UOM stamp needed on this class of replay.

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

## Test data
- Prod replay executed on FR SZG6MM64C8 (delivery DLQ ticket OEH-99058): corrected file uploaded with `_OEH-98551` suffix, per `tickets/OEH-99058/missing-shipment-replay-recipe.md`.

## Open items
- Evidence comment for OEH-98551 — drafted `tickets/OEH-98551/oeh98551_replay_redrive_evidence_comment.md`; the user posts. QA/on-call moves the ticket.
- The other 14 stuck files (Guillermo's Dec-14 list) — same recipe per file: correct PlannedShipDate, replay, redrive any DLQ'd delivery events.
- OEH-99089 (Emilio) — likely the same missing-shipment class; the recipe applies once its shipment's story is confirmed.
- Durable weight-UOM fix (create-stamp) — parked on branch `OEH-98551-wms-i-1006-create-weight-uom`; needs an OTCM key.
- IN-I-2017b follow-up (same date pair, pick/ship side) — drafted, not filed.

## Artifacts
- Replay/redrive recipe: `tickets/OEH-99058/missing-shipment-replay-recipe.md` (all phases DONE 2026-12-15, incl. the Argon/Oracle-Tech-Team credential split).
- PR description: `monocle_integrations/tmp/pr_description.md`; review replies: `monocle_integrations/tmp/pr_comment_replies.yaml` (posted).
- Related: skill `oeh-delivery-dlq-weight-uom` (replay hazard); notes `projects.WMS-I-1006.OEH-94147.md` (same integration, frozen).
