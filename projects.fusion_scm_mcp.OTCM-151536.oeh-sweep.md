# OEH tool-research sweep — consolidated digest

Research for OTCM-151536 follow-on tooling. 28 agents (14 day-pairs) classified every OEH
ticket created 2026-12-05 → 2026-12-18 (~2,237 tickets). Per-day evidence reports live in
`projects.fusion_scm_mcp.OTCM-151536.oeh-sweep/2026-12-XX_[a|b].md` (28 files).

## Ranked tool proposals (normalized across all 28 reports)

| # | Tool | Tickets | Reports | What it answers | Placement |
|---|---|---|---|---|---|
| 1 | `aws_get_lambda_logs` | ~1,118 | 15/28 | Log lines for the "AWS Lambda Instance ID" every monocle ticket carries. Gating step for DLQ tickets (no traceback) and AR-I-3018 (no CM named) | Blocked from monocle-mcp (no-AWS rule) — triage MCP / Waldo |
| 2 | `aws_get_s3_object` | ~440 | 16/28 | The failing vendor file — every S3-event ticket names bucket+key | Blocked from monocle-mcp — same |
| 3 | `scm_get_shipment` | ~365 | 19/28 | WSH shipment + lines by shipment/order/TO: pick/stage/ship status, serials, dates. WMS-I-1005/1006, IN-I-2017B triage | monocle-mcp SCM module |
| 4 | `fin_get_ar_credit_memo` | ~328 | 5/28 | CM application status + target receipt. Entirely the AR-I-3018 multi-day burst | monocle-mcp FIN module (OTCM-151537) |
| 5 | `scm_get_ess_job_request` (+ output) | ~295 | 21/28 | ESS request by id — status plus the log/output attachment with the row-level errors. Most ubiquitous business read | monocle-mcp SCM module |
| 6 | `fusion_get_pod_status` | ~293 | 2/28 | "Is the pod back?" — the reprocess gate on outage days (12-05, 12-13) | Health probe, not a business read; design decision |
| 7 | `bip_run_report` (whitelisted) | ~207 | 3/28 | Bounded run of an operational BIP report (sales-order-by-FR) — the WMS-I-1006 timeout root cause | Conflicts with the "no arbitrary BIP" line — whitelist only |
| 8 | `wms_get_tray_status` | ~205 | 1/28 | Manhattan tray state for reprocess-vs-done after WMS-I-1031 failures | Vendor system, one incident — low steady-state value |
| 9 | `oic_get_flow_log` | ~149 | 8/28 | The action-level activity log below `oic_get_error`'s metadata | monocle-mcp — fits the existing OIC surface, no new auth |
| 10 | `om_get_sales_order_by_fr` | ~116 | 8/28 | Fusion order + line status; the by-FR variant replaces the timing-out BIP report | monocle-mcp SCM module |
| 11 | `inv_get_serial_number` | ~81 | 9/28 | Serial status/org/subinventory — the `INV_MATAV_RSV_API_INVALID_PARA` clusters | monocle-mcp SCM module |
| 12 | `fin_list_ap_invoices` (+ import errors) | ~66 | 11/28 | What a failed FBDI batch created; interface rejection rows (Coupa/Expensify) | monocle-mcp FIN module |
| 13 | `fin_get_rmcs_contract` | ~41 | 4/28 | RMCS contract + lines by order/contract number — RMCS-I-3002/3003 | monocle-mcp FIN module |
| 14 | `epm_get_data_load_job` | ~35 | 14/28 | EPM Data Management rule-run status — the daily DLR alert emails carry no detail | New system (EPM); small but steady |
| 15 | `scm_get_purchase_order` | ~20 | 7/28 | PO header/lines (PO-I-2009/2054/3001, WMS-I-1024) | monocle-mcp SCM module |
| 16 | Interface-error listers (cycle count / inventory txn / receiving) | ~17 | 6/28 | Per-row import errors by ESS job id | Fold into #5 — this data lives in the ESS job output |
| 17 | `scm_get_transfer_order` | ~16 | 2/28 | TO lines + status (IN-I-2017A/B backorders) | monocle-mcp SCM module |
| 18 | `scm_get_item` | ~11 | 3/28 | Item master + org assignments (IT-I-1038) | monocle-mcp SCM module |
| 19 | `oic_get_lookup` | ~6 | 3/28 | Rows of an OIC lookup table (e.g. `WP_FEDEX_SHIPPING_METHODS`) | monocle-mcp — existing surface |
| 20 | `aws_get_sqs_dlq_messages` | ~6 | 3/28 | DLQ peek — marginal: payload already inline in tickets | Skip |

Single-ticket long tail (not proposed): HCM job application, EasyPost tracker, Coupa
invoice, receipts, AP payments, inventory org setup.

## Cross-cutting findings

1. The two biggest needs can't live in monocle-mcp. `aws_get_lambda_logs` and
   `aws_get_s3_object` (~1,550 tickets combined) violate the repo's
   never-more-access-than-the-user rule (no AWS data plane). They belong to a separate
   triage MCP — the gap the Waldo on-call bot (NR + OIC + Jira) has today.
2. Two code changes would obsolete ~400 tickets of log hunts: AR-I-3018 naming the
   failing credit memo in its error summary (~328 tickets across 4 days), and DLQ
   tickets carrying the original traceback (~30 tickets).
3. ESS tool design refinement (12-15 B, 12-17 B): tickets already carry the request id
   and SUCCEEDED/failed-count status — the payload triagers need is the log/output
   attachment with the row-level errors. Ship as one tool returning request + output,
   and the interface-error listers (#16) come for free.
4. Outage days distort the ranking: 12-05 (304, Fusion pod maintenance), 12-09 (485,
   Manhattan outage + floods), 12-13 (217, pod maintenance + AR burst) are ~45% of
   volume. Rows 3/5/11 are the steady daily signal; rows 6/8 are incident-only.
5. Existing surface validated: `oic_get_monitoring_instance`/`oic_get_error` cover the
   first hop of OIC-backed tickets; the in-flight `scm_list_suppliers` /
   `scm_list_purchase_requisitions` already match live tickets — no duplicates proposed.

## Selection decisions (2026-12-18)

- **PR #82 (this PR, OTCM-151536 SCM read tools)** — add the SCM-module tools:
  `scm_get_shipment`, `scm_get_ess_job_request` (+ output), `om_get_sales_order_by_fr`,
  `inv_get_serial_number`, `scm_get_purchase_order`, `scm_get_transfer_order`,
  `scm_get_item`. Each field set verified against live dev1 `/describe` before wiring
  (the PR 6 round-1 lesson).
- **Implemented 2026-12-18 (PR #82, awaiting commit)** — five tools landed after the
  three-pod `/describe` verification: `scm_get_shipment` (`shipments` +
  `expand=unpackedShipmentLines`), `scm_get_ess_job_request` (`erpintegrations`
  finders `ESSJobStatusRF` + `ESSJobExecutionDetailsRF` for the log, base64, 8,000-char
  cap; unknown id = one item with blank `RequestStatus` → not-found),
  `scm_get_purchase_order` (`expand=lines`), `scm_get_transfer_order`
  (`expand=transferOrderLines`), `scm_get_item` (itemsV2, one row per org, optional
  `organization_code`). **Dropped**: `om_get_sales_order_by_fr` (`salesOrders` and
  every DOO variant 404 on dev1/stage/prod — DOO is not REST-exposed; needs the
  whitelisted-BIP decision) and `inv_get_serial_number` (`serialNumbers` 404 on all
  three pods).
- **Next PR (OIC extensions)** — `oic_get_flow_log` (~149 tickets), `oic_get_lookup`
  (~6 tickets). Same auth model as the existing OIC tools; no new client.
- **FIN module (OTCM-151537)** — `fin_get_ar_credit_memo`, `fin_get_rmcs_contract`,
  `fin_list_ap_invoices` (+ import errors).
- **Separate triage MCP / Waldo** — `aws_get_lambda_logs`, `aws_get_s3_object` (the two
  highest-volume tools; barred from monocle-mcp by the no-AWS-data rule).
- **Decide, don't build yet** — `fusion_get_pod_status` (probe, not a bounded read),
  `bip_run_report` (whitelist vs the no-BIP-passthrough line), `epm_get_data_load_job`
  (new system), `wms_get_tray_status` (vendor, incident-only).
- **Code changes instead of tools** — AR-I-3018 error summary names the failing credit
  memo; DLQ tickets carry the original traceback.
