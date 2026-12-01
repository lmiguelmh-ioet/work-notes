# RMCS-I-3001: Support sub-day schedule frequencies in the PoD report window parameters

> Jira draft (tight). Not filed. Suggested: OTCM, Story/Enhancement.

## Description

The FSD specifies "Run Frequency/Schedule: Schedule Basis / Daily basis or specific frequency". The current implementation follows the daily reading: the PoD data model declares `P_FROM_DATE` / `P_TO_DATE` as `xsd:date` (`MM-dd-yyyy`), so the report loads whole calendar days. This ticket adds support for the "specific frequency" arm so the business can run RMCS-I-3001 on a sub-day schedule (e.g. every 30 minutes or hourly) and get near-real-time PoD loads.

Today the date-typed parameters cap any schedule at daily. OIC invokes the integration every 30 minutes with a rolling `from_date`/`to_date` window, and the monocle Lambda passes both values unchanged (full date-time, `%m-%d-%Y %H:%M:%S`) to the BIP report — but BIP binds them as dates and discards the time. A window inside one UTC day collapses to an empty instant and returns 0 rows; only the run crossing midnight UTC (~7 PM ET) binds to a real range and loads the whole prior day. Measured on stage (Dec 1 2026): all 47 same-day invocations returned 0 rows while the 00:00 UTC run returned 149 rows; a live report A/B reproduced it (15:00–15:30 window → 0 rows despite a 15:28 delivery inside; full-day window → 44 rows including that delivery).

Change: make the window parameters time-capable (`xsd:dateTime`, or strings parsed with `TO_DATE` in the SQL) and re-export the `.xdm.catalog` with its paired `.sql` in one PR. No monocle or OIC change needed — both already send full date-times. With this in place, any OIC schedule frequency works as configured: each run loads exactly its window's deliveries, and the daily behavior remains available by simply scheduling one run per day.

## Acceptance criteria

- A sub-day window returns the deliveries inside it (verified on dev1 and TEST).
- The nightly cross-midnight run still loads, with no duplicates (`SUB_LINE_ID` dedup holds).
- The order-scoped branch (`P_ORDER_NUMBERS`) is unaffected.
- At a 30-minute schedule, PoD rows load within ~30 minutes of delivery (once RMCS-I-3003 has identified the contract).
- A once-a-day schedule keeps working unchanged (daily-basis option preserved).

## References

- FSD: `integrations/RMCS-I-3001/docs/` — "Run Frequency/Schedule: Schedule Basis / Daily basis or specific frequency"
- Data model: `oracle-integration-cloud/BI Publisher Reports/Custom/WP Integrations/FIN/Data Model/WP_RMCS_PROOF_OF_DELIVERY_DM.sql` (+ `.xdm.catalog`; params `xsd:date`)
- monocle pass-through: `monocle_integrations/_api/_routes/_rmcs/proof_of_delivery_upload_routes.py`, `_adapters/_oracle_fusion_cloud_readers/_customer_contract/_get_proof_of_delivery/_oracle_proof_of_delivery_reader.py`
- Measurements: CloudWatch `/aws/lambda/oic-monocle-integrations-lambda-stage-us-east-1`, Dec 1 2026
- Follow-ups (separate tickets): last-successful-run watermark for failed-window recovery; OIC schedule frequency decision per business
