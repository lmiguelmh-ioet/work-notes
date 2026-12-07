# OTCM-160098 — In-Transit Aging Report: quantity errors on AI Frames TO lines

Ticket: https://warbyparker.atlassian.net/browse/OTCM-160098 (Bug, assignee Luis Mamani, In Progress)
Report: `WP In-Transit Aging Report` + DM `WP In-Transit Aging DM` (BIP, SCM/Costing)
Ask: (1) fix quantity logic so each report line's Qty agrees to the shipment and Total Value = Qty × Unit Cost; (2) add Item Catalog / Item Class parameter.

State at start: ask 2 done by Vijayanand — parameterized version lives ONLY on prod
`/Custom/WP Reports/SCM/In Testing` (DM lastModified 2026-11-20T21:50Z, 8 min before his ticket
comment). Ask 1 (quantity logic) untouched in his version — that is this work.

## Root cause (proven on prod)

`cst_intr_onhand_details` has one row per in-transit line (`transfer_txn_id`) per cost element.
One ASN can carry several in-transit lines for the same item. The DM groups by shipment+item
(among other keys) but takes `MAX(quantity_onhand) AS qty` while SUMming the values → collapsed
groups keep one line's qty and all lines' value.

Evidence (prod, Oct-26):

- ASN 1473921 (PO3446, ref 1196006), item 19000103: shipment lines 4 (qty 4) and 5 (qty 11);
  TO PO3446 has one line (line 14) of 346. Report showed Qty 11, Total Value 4,635, unit 421.36.
- 776 collapsed (shipment,item) groups covering 2,154 lines in Oct-26 — all classes under-reported
  (Consumables 32,926 shown vs 66,842 actual; Frames +11,969; AI Frames 1,054 vs 1,078).
- 0 rows with NULL transfer_txn_id in Oct-26 (line key is safe).

## Fix (validated)

Two-level aggregation on top of Vijayanand's live In Testing text (2026-11-20):

- `cost` CTE → `cost_lines`, same per-element value pivots, plus `caod.transfer_txn_id` in
  SELECT + GROUP BY (per-line MAX(qty) is then correct).
- New `cost` CTE rolls `cost_lines` up to the report grain with `SUM(qty)`, `SUM(rcv_qty)`,
  `SUM(values)` — the report's row shape and values are unchanged; only Qty is corrected.

A/B on prod, Oct-26, AI Frames, min-days 0 (old = live In Testing text, new = fixed):

| Check | Old | New |
|---|---|---|
| AI Frames SUM(qty) / SUM(value) | 1,054 / 327,387 | **1,078 / 327,387** (ties ticket) |
| PO3446 line (#1473921/19000103) | Qty 11, $4,635, unit 421.36 | **Qty 15, $4,635, unit 309** |
| All 8 item classes | values identical, row counts identical, only Qty up | ✓ |

Working files: `/tmp/otcm160098/` (live downloads, variants, checksum outputs).

## Questions — exact texts and response history

### Answered

#### Q1 — Report grain: summed per shipment+item vs one row per shipment line

**Context:** Option (b) keeps today's exact row shape and fixes the numbers (PO3446 line → Qty 15).
Option (a) would split into two rows (11 and 4) matching the ASN's two Oracle lines. The ticket says
"each report line's Qty agrees to the shipment line" (fits a) but also "the report shows a line with
Qty 11… correct quantity per the TO should be 15" (fits b — one line showing 15).
**Question as presented:** "Proceed with (b) summed? The evidence (ticket's own example, preserved
row shape, exact tie to 1,078/$327,387) looks conclusive to me — I'd rather not bother
Sasha/Alexis with it. If you want functional confirmation, it goes as a reply on the ticket to Sasha."
**Answer (Luis, 2026-11-30 ~11:21 ET, chat):** "Q1 B, but it the comment indicating that the report
was fixed include that it conflicts with "each report line's Qty agrees to the shipment line" and
that we choose the other becasue ..."
**Landed:** (b) summed per shipment+item. The fixed-comment must acknowledge the tension with the
ticket's "agrees to the shipment line" wording and justify the choice: the ticket's own example
expects the collapsed line to show 15 (not 11, not two lines); the report's row shape is preserved;
the summed population ties exactly to the expected 1,078 units / $327,387; the TO carries a single
line of 346 while the ASN split it into 11+4, so summing makes the report line agree to the
shipment's total for the item.

#### Q2 — Apply path for the fixed SQL

**Question as presented:** upload via `catalog_upload.py` (SOAP `updateObject` of the raw inner
`_datamodel.xdm`, `--expect-old` guard against Vijayanand's live text) — path (i); or hand the SQL
to Vijayanand to paste in the BIP UI — path (ii). Recommendation: (i), fall back to (ii).
**Answer (Luis, 2026-11-30 ~11:21 ET, chat):** "Q2 A go and give me the report path"
**Landed:** agent uploads to prod In Testing DM (explicit write approval). Deliverable: the report
path for Luis/Sasha to run.

#### Q3 — dev1/stage + Published sync timing

**Question as presented:** OK to fix prod In Testing only now, and sync Published + dev1/stage at
promotion after Sasha validates? (Recommended.)
**Answer (Luis, 2026-11-30 ~11:21 ET, chat):** "Q3 in the comment put that prod doesn't have the
params"
**Landed:** prod In Testing only now. The fixed-comment must state that prod's **Published** report
does not have the new parameters (they exist only in the prod In Testing copy) and point testers at
the In Testing path. dev1/stage and Published sync happens at promotion, after Sasha validates.

#### Q4 — Repo PR scope

**Question as presented:** single PR after promotion updating the Published DM `.sql` + re-exported
`.xdm.catalog` (recommended), or a PR now adding the In Testing trio?
**Answer (Luis, 2026-11-30 ~11:21 ET, chat):** "Q4 do not add the testing, I think those are not in
git (testing directory)"
**Landed:** no In Testing objects in git. The repo PR (after promotion) updates only
`BI Publisher Reports/Custom/WP Reports/SCM/Published/Costing/Data Model/WP In-Transit Aging DM.sql`
+ the re-exported `.xdm.catalog` (and the report `.xdo.catalog` only if the layout changed — it does
not).

#### Q5 — Vijayanand's Item Catalog / Item Category parameters are broken; fix in the same upload?

**Context:** all three parameter LOVs (`Item_Catalog`, `Item_Category`, `Item_Class`) run the
identical query (`SELECT DISTINCT item_class_name FROM egp_item_classes_tl`); the
Catalog/Category dropdowns list item class names, and the bound names are compared to numeric
ids (`category_set_id` / `category_id`) → `ORA-01722` on any specific selection. The Item Class
parameter works (name = `item_class_name`).
**Question as presented:** "(a) Combined upload (recommended) — splice the approved qty fix and
repair the two LOVs + comparisons in one updateObject. (b) Qty-only now … route the LOV repair
to Vijayanand (or a second pass)."
**Answer (Luis, 2026-11-30 ~11:25 ET, chat):** "before continuing give all necessary information
to 2 independent agents so they can review and see if they reach the same conclusion, because it
is weird that such a blatant and clear error is on prod! they posted a screenshot working
selecting Item Catalog: "All", Item Category: "All". Item Class: "AI Frames". — a, but in the
comment we should put that"
**Verification panel (2 independent seats, `generalPurpose`, neutral brief, prod read-only
probes):** both seats independently confirmed the double fault and reproduced `ORA-01722` on
prod for `category_set_id = 'AI Frames'` and `category_id = 'AI Frames'`; Item Class WORKS (598
AI Frames items); screenshot explained: "All" binds NULL (`allValue="null"`) so the broken
comparisons never evaluate. Seats diverged only on the two-column LOV column order (display/bind)
→ resolved: BIP displays the first column and binds the second; verified empirically post-upload.
Prod catalogs: `WP_Purchase_Catalog`, `WP_Pupils_Project`.
**Landed:** (a) combined upload — qty fix + LOV repair (`Item_Catalog` → `SELECT
category_set_name, category_set_id FROM egp_category_sets_vl ORDER BY category_set_name`;
`Item_Category` → `SELECT category_name, category_id FROM egp_categories_vl ORDER BY
category_name`; main-query id comparisons untouched, proven sound by the panel). The comment must
state the broken-LOV discovery and that the same update fixed it. Open nit (not fixed, cosmetic):
the `Item_Class` LOV has no language filter, so translated class names appear as dead entries.

## Assumptions / objections (presented with the questions; no flags raised)

- A1 — No RICE/FSD for this ticket; self-contained BIP report bug. Ticket screenshots inaccessible
  (blob: URLs); every symptom reproduced from live data.
- A2 — The report `.xdo` needs no change: parameters derive from the DM; layout/columns untouched.
- A3 — The fix corrects Qty for ALL item classes (values unchanged); old extracts will show Qty
  deltas (Consumables ~2×). This is the correction, not a regression — accounting must hear it in
  the validation note.
- O1 — The fix does NOT close the PO roll-forward gap by itself: report shows 1,078 units vs the
  roll-forward's 997 (5,847 − 4,661 − 188 − 1). The remaining ~81-unit gap is accounting's
  reconciliation, outside this ticket.
- S1 — After applying, post a ticket comment with root cause + validation table for
  Sasha/Vijayanand before they re-test.

## Execution stages and PRs

| # | Stage | Where | What | Status |
|---|-------|-------|------|--------|
| 1 | Apply fix | prod `/Custom/WP Reports/SCM/In Testing/Data Model/WP In-Transit Aging DM.xdm` | `xdm_set_sql.py` splice (baseline = live 2026-11-20 text) + `catalog_upload.py`; re-download byte-verify | DONE 2026-11-30 (updateObject true, 20,706 bytes; 6/6 CDATA byte-verified; rollback copy `/tmp/otcm160098/_datamodel.ORIGINAL.xdm`) |
| 2 | Verify live | prod | Re-run A/B checks against the uploaded DM (AI Frames Oct-26: 1,078 / $327,387; PO3446 line qty 15) | DONE 2026-11-30 — see "Live verification" below |
| 3 | Ticket comment | Jira OTCM-160098 | Root cause + validation + grain-choice justification (Q1) + note that prod Published has no params yet (Q3) + In Testing path for testers | draft → user approval |

## Live verification (2026-11-30, prod In Testing, real report runs)

Three runs of `WP In-Transit Aging Report` (Oct-26, min-days 0) against the uploaded DM:

| Run | Filter bound | Rows | SUM(qty) | SUM(total value) | Qty × Unit = Total breaks |
|-----|--------------|------|----------|------------------|---------------------------|
| Item Class = AI Frames | name (as before) | 730 | 1,078 | $327,387.00 | 0 |
| Item Catalog = WP_Purchase_Catalog | id `300000020091771` | 730 | 1,078 | $327,387.00 | 0 |
| Item Category = AI Frames | id `300000934213922` | 730 | 1,078 | $327,387.00 | 0 |

- Row sets byte-identical across the three runs → catalog/category bind numeric ids cleanly
  (no ORA-01722); all AI Frames in-transit rows live in WP_Purchase_Catalog / AI Frames category.
- All 8 AI Frames items on ASN #1473921 (PO3446): Qty **15** (was 11), unit $309.00, total
  $4,635.00 — 15 × 309 = 4,635 ✓ (19000113: 15 × 300 = 4,500 ✓).
- Artifacts: `/tmp/otcm160098/report_ai_frames.html`, `report_with_catalog.html`,
  `report_with_category.html` (1.65 MB each).

## Parameter verification (2026-11-30, prod In Testing, Oct-26, min-days 0)

Dropdown contents (LOV queries probed directly): Item Catalog → the 2 real catalogs
(WP_Purchase_Catalog `300000020091771`, WP_Pupils_Project `300000020091772`); Item Category →
19 real categories (AI Frames `300000934213922`); Item Class → 32 names (3 translated dead
entries = known cosmetic nit).

Filter application (live runs):

| Run | Rows | Verdict |
|-----|------|---------|
| No filters (r1) | 124,696 rows / 355,417 qty / $4,750,571.11 (Frames 122,178, Accessories 1,173, AI Frames 730, Consumables 549, Gift Cards 66) | baseline |
| Item Class = AI Frames | 730; row-set == r1's AI Frames subset exactly | filters ✓ |
| Item Class = Consumables (r4) | 549, all Consumables, qty 62,283 | filters ✓ |
| Item Category = AI Frames alone (r3) | row-set identical to the class run (730 / 1,078 / $327,387) | filters ✓ |
| Item Catalog = WP_Pupils_Project (r2) | 2,515, all Frames class | filters ✓ |
| Catalog Pupils + Class AI Frames (r7) | **0 rows** (AI Frames items are not in Pupils) | exclusion proof ✓ |
| Item Class = Services (r8) | **0 rows** (no Services in-transit) | exclusion proof ✓ |
| Nonexistent catalog/category id (r5/r6) | BIP rejects: "Invalid parameters requested" | LOV validation enforced ✓ |

Catalog membership spot-checked via `egp_item_cat_assignments` (the DM's own filter table):
10000034 → Pupils only; 2291 → both catalogs; AI Frames 19000103 → WP_Purchase_Catalog only
(correctly absent from the Pupils run).

"Breaks" in r2/r4: all display rounding of the derived 2-dp unit cost (e.g. 4 × 5.945 = 23.78
displays unit 5.94); 0 real breaks. AI Frames units are exact 2-dp values, hence 0 breaks there.

Consumables post-fix 62,283 (pre-fix 32,926, ~2× as predicted); raw-table upper bound 66,842
differs by report-scope predicates, same scope as pre-fix — not a regression.
| 4 | Validation by accounting | prod In Testing | Sasha/Vijayanand re-run and confirm | DONE — ticket moved to Done 2026-12-07 |
| 5 | Promotion | prod Published + dev1/stage | After sign-off: same DM text to Published; sync dev1/stage | prod Published DONE 2026-12-07T14:16Z (content verified = fixed text: cost_lines, transfer_txn_id, both new LOVs). dev1/stage NOT synced (both still 2025-08-07) — residual |
| 6 | Repo PR | oracle-integration-cloud | `[OTCM-160098]` update Published `WP In-Transit Aging DM.sql` + re-exported `.xdm.catalog` (no In Testing objects — Q4) | NOT done — residual follow-up |

## Closure (2026-12-07)

Jira shows **Done** (moved 2026-12-07 ~09:30 ET). Prod Published DM verified to carry the
fix (downloaded and content-checked post-promotion). TICKET CLOSED.

Residuals at close (named owners, no ticket movement needed):

- **R1 — dev1/stage sync**: Published DM on dev1 and stage still at 2025-08-07 (pre-params
  text). Sync from prod at the next export cycle. Owner: Vijayanand / Luis.
- **R2 — Repo backup PR**: oracle-integration-cloud update of the Published DM `.sql` +
  re-exported `.xdm.catalog` (per Q4, no In Testing objects). Owner: Luis.
- **R3 — Cosmetic nit**: `Item_Class` LOV has no language filter (3 translated dead
  entries). Not fixed; harmless. Owner: Vijayanand (next touch of the DM).

## QA test scenarios

We execute; QA verifies the posted evidence.

| # | Requirement | Setup / run | Expected | Evidence artifact |
|---|-------------|-------------|----------|-------------------|
| QA1 | AC1 qty fix (ticket example) | prod, Oct-26, min-days 0, Item Class = AI Frames | PO3446/#1473921 line shows Qty 15, Total Value 4,635.00, unit cost 309.00; 15 × 309 = 4,635 | report output rows (ticket comment) |
| QA2 | AC1 population tie | same run | SUM(qty) = 1,078, SUM(total value) = $327,387 — ties the ticket's stated population | checksum output |
| QA3 | AC1 invariant | same run | every line: Total Value = Qty × Unit Cost (spot-check the former $600/Qty-1 lines: now Qty 2, $600, $300) | report rows |
| QA4 | AC2 parameters | run with Item Catalog / Item Category / Item Class set and unset | parameters filter correctly; blank = full population | parameter prompt screenshot + row counts |
| QA5 | No regression outside AI Frames | full run, no class filter | per-class values and row counts unchanged vs pre-fix; only Qty increases | per-class checksum table (already captured: 8 classes) |
| QA6 | Shape preserved | same run | same row count as pre-fix (730 AI Frames lines); no new columns | row counts |

QA5 evidence already captured pre-upload (byclass_old.xml / byclass_new.xml). QA1–QA4 and QA6
evidence captured post-upload 2026-11-30 against the live DM (see "Live verification": 730 rows,
SUM(qty) 1,078, SUM(total) $327,387, 0 invariant breaks, all 8 #1473921 items at Qty 15/$309/$4,635,
catalog + category id-filtered runs return the identical row set).

## QA / functional back-and-forth (post-implementation)

| Date | Who / where | Ask | Run scope | Finding | Reply | Open |
|------|-------------|-----|-----------|---------|-------|------|
| — | — | — | — | — | — | — |
