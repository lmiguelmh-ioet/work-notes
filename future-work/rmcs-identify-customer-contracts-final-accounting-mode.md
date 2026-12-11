# SUPERSEDED 2026-12-11: filed by Guillermo as OTCM-162109 (In Progress) —
# https://warbyparker.atlassian.net/browse/OTCM-162109
# This draft stays parked for its verified evidence and the gap list (see chat
# 2026-12-11): ESS-code proof (128253244 full-string precedent), freeze-gate
# timing question, draft→final transition AC, closed-GL-period failure mode.

**Title:** RMCS-I-3001: submit Identify Customer Contracts with Final accounting mode and GL transfer and posting per the updated FSD

**Project:** OTCM · **Type:** Story · **RICE:** RMCS-I-3001

## Context

The RMCS-I-3001 FSD updated its "Identify customer contracts" parameters on 2026-12-11: Create Accounting = Yes, Accounting Mode = Final, Accounting End Date = default to system date. Per the FSD text, this parameter set "will generate accounting entries for every event in that specific run." Functional confirmed the full target set the same day (Aruna, Slack, 2026-12-11): Create Accounting = Yes, Accounting Mode = Final, Transfer to General Ledger = Yes, Post in General Ledger = Yes.

Driver: functional could not review accounting on contract #3001 (the customer contract header id functional cites; original order TRTPNB00CW, return order TRTQ4R02DS). The events were not triggered in the 2026-12-10 run. Functional connected with Joel and resolved to change the mode from Draft to Final (Aruna, FSD comment + Slack, 2026-12-11).

The integration submits this job with Accounting Mode = D (Draft) and Transfer/Post = N/N, hardcoded in `_erp_identify_customer_contracts_action.py`. Every other value named in the updated FSD text already matches: OTCM-160175 (PR #2975) set Create Accounting = Y and Report Style = S, and the adapter sends the submission date as the Accounting End Date.

The job takes nine parameters. Three change. Six match the FSD.

| Pos | Parameter | Integration today | Updated FSD | Change? |
|-----|-----------|-------------------|-------------|---------|
| 1 | Ledger | 300000003994590 (WP US USD PL) | WP US USD PL | No |
| 2 | Accounting Mode | D (Draft) | Final (`F` — confirmed on TEST, see References) | Yes |
| 3 | Accounting End Date | Submission date | Default to system date | No |
| 4 | Report Style | S (Summary) | Summary | No |
| 5 | Create Accounting | Y | Yes | No |
| 6 | Process Errors Only | N | No | No |
| 7 | Transfer to General Ledger | N | Yes | Yes |
| 8 | Post in General Ledger | N | Yes | Yes |
| 9 | General Ledger Batch Name | #NULL | (empty) | No |

Change: rename `_ACCOUNTING_MODE_DRAFT` to `_ACCOUNTING_MODE_FINAL` and set it to `"F"`. Set `_TRANSFER_TO_GENERAL_LEDGER` and `_POST_IN_GENERAL_LEDGER` to `"Y"`. Rewrite the code comment: all three current lines retire (the draft rationale, the scheduled finalization, and the "GL posting runs on the scheduled job" cadence). State the new intent in plain words — the job submits Final mode and transfers and posts the journals to GL, per the updated FSD. Keep the 9-position parameter block. Do not promise entry timing in the comment: entries generate at contract freeze per the OTCM-160175 QA, and whether Final mode changes that is functional's AC 2 answer, not a code fact. Update the paired unit test's expected argument string. No data-model, FBDI, or mapping change. No other adapter submits this job. The import verification callback stays the only submission path.

Blast radius: the import verification callback submits this job after every RMCS import of three flows: RMCS-I-3001 (PoD), RMCS-I-3002 (billing), and RMCS-I-3003 (contract creation — whose binding also identifies the processed rows when some contract rows fail). After deployment, the accounting entries written for every identified contract in every environment are FINAL, and when the job generates a contract's entries (at freeze per current behavior, see AC 2) it also transfers and posts them to the WP US USD PL ledger instead of waiting for the scheduled GL cadence. Posted journals cannot be reworked; corrections need reversals. Duplicate protection on re-runs now has to cover GL posting too (AC 4). Contracts already holding DRAFT entries at flip time need the transition check in AC 4.

With Post = Y, a submission whose Accounting End Date falls in a closed or not-yet-open GL period can fail the transfer and post — a failure mode that did not exist with N/N. The integration submits fire-and-forget and never sees the ESS job's outcome, so such a failure surfaces only in Oracle ESS monitoring (AC 5). The Accounting End Date is the submission date in UTC, which can straddle a month boundary against the pod's local calendar. Functional sign-off on ACs 2, 4, and 5 gates prod promotion.

## Acceptance criteria

1. Every integration-submitted Identify Customer Contracts job carries `300000003994590,F,<submission date>,S,Y,N,Y,Y,#NULL`. Verify through `ess_request_property` after an integration-driven run on TEST. The ESS codes are already confirmed from manual UI submissions on TEST (see References).
2. Identify a contract through an integration-driven run on TEST — freeze it and re-run Identify if the freeze behavior persists under Final mode. Its accounting entries are then FINAL and its journals transferred and posted to GL. Functional verifies the entries in the RMCS accounting review UI and the posted journals in GL, including a return-order contract — the pattern that was blocked on 2026-12-10 (contract #3001, orders TRTPNB00CW / TRTQ4R02DS). The evidence must show whether entries generate at identification time, as the FSD parameter set describes, or still at contract freeze (the OTCM-160175 QA behavior).
3. Contract identification is unchanged. Spot-check one warranty flow (PoD upload, validate, identify) end to end on TEST.
4. Functional confirms two re-run behaviors on TEST, both required before prod promotion: (a) re-running Identify over an already-identified, frozen contract does not duplicate accounting entries or GL journals; (b) contracts identified under Draft mode with DRAFT entries outstanding at flip time still finalize and post correctly on the new Final-mode submissions, and a Final-mode re-run neither duplicates nor conflicts with those drafts.
5. Functional confirms on TEST how the job behaves when the GL period for the Accounting End Date is closed or not yet open (reproducible with a manual submission dated in a closed period): the expected failure posture, who notices (Oracle ESS monitoring — the integration's fire-and-forget callback does not see the ESS outcome), and the recovery path, including whether the scheduled accounting cadence survives as mop-up. Required before prod promotion.

## Rollout

Deploy to stage first. Gather the TEST evidence (AC 1–5). Promote to prod by tag after functional sign-off. Rollback is a revert plus a tag deploy: it restores Draft mode and N/N for new submissions and is code-only — final entries and posted GL journals already written stay and would need functional reversal. No feature flag: the FSD prescribes one behavior for every environment, and the evidence gate covers the risk.

## References

- FSD, "Identify customer contracts" section (updated 2026-12-11): https://drive.google.com/file/d/1BZInnIPHh0s6zG6n6Q6I93yGBVjl28Z8/view — anchor: "Updated Requirement on 12/11/2026 : Please select Create accounting Yes, Accounting mode as “Final”, Accounting End date “default to System date” which will generate accounting entries for every event in that specific run." Aruna's comment thread is assigned to Luis (2026-12-11); the Drive thread deep link is pending because the hours-old thread is not yet in the comments API — re-resolve before filing.
- Functional confirmation of the four target values (Aruna, Slack, 2026-12-11): "Create accounting is “Yes”, Accounting mode is “Final”, Transfer to GL is “Yes” , Post in General ledger also “Yes”".
- Predecessor ticket: OTCM-160175 (Done 2026-11-27, https://warbyparker.atlassian.net/browse/OTCM-160175) plus monocle PR [#2975](https://github.com/WarbyParker/monocle_integrations/pull/2975) — set Create Accounting = Y and Report Style = S.
- Adapter: `monocle_integrations/_adapters/_oracle/_erp_integration_service/_actions/_submit_ess_job/_erp_identify_customer_contracts_action.py`
- Submission path: `monocle_integrations/_domain/_integrations/_wp_import_verification_callback/_steps/_import_verification_post_processor_factory.py`
- Current-behavior evidence: integration submissions carry `D` at `submit.argument2` and `N` at `submit.argument7`/`submit.argument8` (OTCM-160175 QA, TEST, 2026-11-26; e.g. ESS 128253112).
- ESS-code evidence (TEST, `ess_request_property`, verified 2026-12-11): manual UI submissions carry `F` at `submit.argument2` and `Y` at `submit.argument7`/`submit.argument8` — ESS 128262386, 128262332, 128262333 (ext.abhairapuneni, 2026-11-27), 128253244 (ext.abhairapuneni, 2026-11-26), 128109059 (ext.vbellurkar, 2026-11-08). ESS 128253244 carries the full target string `300000003994590,F,2026-11-26,S,Y,N,Y,Y,#NULL`.
