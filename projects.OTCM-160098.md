# OTCM-160098 — In-Transit Aging Report: quantity errors on AI Frames transfer-order lines

- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-160098
- **RICE**: — (no RICE; self-contained BIP report bug — WP In-Transit Aging Report, SCM/Costing)
- **Repos**: none shipped (fix applied live in BIP; oracle-integration-cloud backup PR pending — Open items)
- **Status** (as of 2026-12-07): CLOSED — Jira Done. QA evidence: Sasha's UAT pass (comment 996869, 2026-12-05); promoted to prod Published 2026-12-07 (comment 997005). This file is frozen.
- **Plan**: [projects.OTCM-160098.plan.md](projects.OTCM-160098.plan.md) (frozen archive; working copy tickets/OTCM-160098/plan.md)

## Outcome

- Done 2026-12-07 (Jira). The WP In-Transit Aging Report's quantities are corrected on prod: every line's Total Value = Qty × Unit Cost, and the report gained working Item Catalog / Item Category / Item Class parameters, so it runs for AI Frames only. Sasha's Nov-26 close run tied the AI Frames population (550 units / $166,125) to the PO roll-forward with no manual correction.

## What shipped

- Fixed DM (`WP In-Transit Aging DM`) on prod: uploaded to In Testing 2026-11-30, promoted to Published 2026-12-07 (content re-verified post-promotion). Two-level aggregation: per shipment line (`transfer_txn_id`) first, then summed to the report's shipment+item row. Values and row shape unchanged; only Qty corrected.
- Repaired parameter LOVs in the same update: Item Catalog lists catalogs (`egp_category_sets_vl`) and Item Category lists categories (`egp_categories_vl`), both binding ids. Previously all three LOVs listed item-class names, and any specific Catalog/Category selection raised ORA-01722.
- Ticket comment with root cause and fix summary (comment 993542, 2026-11-30).

## Decisions

1. Summed grain per shipment+item, not one row per shipment line: the ticket's own example expects the collapsed line to show 15 (ASN #1473921 lines 4+5 = 11+4), the row shape is preserved, and the population ties exactly to the ticket's 1,078 units / $327,387 (Luis, chat, 2026-11-30, plan Q1).
2. Fix applied by direct upload (`catalog_upload.py` updateObject) to prod In Testing; Published and dev1/stage sync deferred to promotion after accounting validation (Luis, chat, 2026-11-30, plan Q2/Q3).
3. Broken LOVs fixed in the same upload, after two independent verification agents reproduced ORA-01722 on prod and explained why the "All / All / AI Frames" screenshot worked ("All" binds NULL, so the broken comparisons never evaluated) (Luis, chat, 2026-11-30, plan Q5).
4. No In Testing objects in git: the repo PR covers only the Published DM `.sql` + re-exported `.xdm.catalog` (Luis, chat, 2026-11-30, plan Q4).

## Evidence

- Our live runs on prod In Testing (2026-11-30, Oct-26, min-days 0): Item Class = AI Frames → 730 rows, SUM(qty) 1,078, SUM(total) $327,387.00, 0 lines breaking Total = Qty × Unit; all 8 AI Frames items on ASN #1473921 (PO3446) at Qty 15 / $309.00 / $4,635.00.
- Parameter verification (same day): Category = AI Frames alone → row-set identical to the class run; Catalog = WP_Pupils_Project → 2,515 Frames rows (membership spot-checked via `egp_item_cat_assignments`); Catalog Pupils + Class AI Frames → 0 rows; Class = Services → 0 rows; nonexistent ids rejected by BIP ("Invalid parameters requested"). Unfiltered run: 124,696 rows / 355,417 units / $4,750,571.11.
- QA acceptance: Sasha, comment 996869 (2026-12-05) — Nov-26 close run, all 68 AI Frames lines satisfy Qty × Unit = Total, unit costs $300/$309 only, the ticket's example line shows 15 at $309, population ties to the roll-forward, "UAT passed from the Accounting side".
- Promotion: Vijayanand, comment 997005 (2026-12-07) — report live at /shared/Custom/WP Reports/SCM/Published/Costing; post-promotion download confirms the fixed DM text.
- Run inventory and numbers: plan archive § Live verification + Parameter verification.

## Test data

- ASN #1473921 / PO3446 (ref 1196006), item 19000103 "Alden in Pine SRW" (+ 7 other AI Frames items): shipment lines 4 (qty 4) and 5 (qty 11) → one report line, Qty 15, unit $309.00, total $4,635.00.
- Catalog ids: WP_Purchase_Catalog 300000020091771, WP_Pupils_Project 300000020091772; category AI Frames 300000934213922.

## Open items

- dev1 + stage Published DM still at 2025-08-07 (pre-params text) — sync from prod at the next export cycle (owner: Vijayanand / Luis).
- oracle-integration-cloud backup PR: Published `WP In-Transit Aging DM.sql` + re-exported `.xdm.catalog` (owner: Luis).
- Cosmetic: Item_Class LOV has no language filter (3 translated dead entries in the dropdown) (owner: Vijayanand, next DM touch).

## Artifacts

- Plan archive: [projects.OTCM-160098.plan.md](projects.OTCM-160098.plan.md).
- Working folder: tickets/OTCM-160098/ (plan, comment drafts). Prod scratch (/tmp/otcm160098, report outputs) deleted at close 2026-12-07.
