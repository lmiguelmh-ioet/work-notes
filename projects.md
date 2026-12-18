- point to dev1/evdi-test
	- https://github.com/WarbyParker/monocle_integrations/pull/1700/changes
- circle ci
	- https://app.circleci.com/pipelines/github/WarbyParker/monocle_integrations
- create adapter
	- [team](team.md)
- create pr:
	- [team](team.md)
- each one of these projects must have a CURL to the Oracle 

"Ser padre me ha enseñado que existe un nuevo sentido a la vida.
Que entre momentos dulces y salados, uno encuentra dicha y felicidad."

## OEH-99395 – OM-I-3015: retry transient EasyPost failures creating return trackers
- **Ticket**: https://warbyparker.atlassian.net/browse/OEH-99395
- **RICE**: OM-I-3015
- **Dates**: 2026-12-17 → 2026-12-17
- **Outcome**: Resolved 2026-12-17 — prod row repaired by hand (tracker trk_735e59a2… CREATED), then [#3109](https://github.com/WarbyParker/monocle_integrations/pull/3109) merged and deployed to prod as v1.0.60 (22:37 UTC) so transient create failures self-heal (3 attempts, 60s budget, 10s timeout).
- **Notes**: [projects.OM-I-3015.OEH-99395](projects.OM-I-3015.OEH-99395.md)

## OTCM-162010 – monocle-mcp: pod affinity + session sharing between pods
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-162010
- **RICE**: — (MCP; epic OTCM-158710)
- **Dates**: 2026-12-10 → 2026-12-17
- **Outcome**: Done 2026-12-17 — pod-affinity consistent hash (vstage7) plus pod-to-pod Oracle session sharing over STRICT mTLS (vstage17) merged to main and verified on stage. Scope change and both Run Evidence comments posted; QA closed the ticket.
- **Notes**: [projects.OTCM-162010](projects.OTCM-162010.md)

## OTCM-151536 – Fusion SCM MCP: SCM tools on the one monocle-mcp server (8-PR series)
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-151536
- **RICE**: — (MCP; epic OTCM-158710)
- **Dates**: 2026-12-11 → —
- **Outcome**: In flight — PRs 1–2 **merged** ([#66](https://github.com/WarbyParker/monocle-mcp/pull/66), [#72](https://github.com/WarbyParker/monocle-mcp/pull/72)); PRs 3–6 open ([#73](https://github.com/WarbyParker/monocle-mcp/pull/73) FusionClient, [#76](https://github.com/WarbyParker/monocle-mcp/pull/76) SCM OAuth pair, [#81](https://github.com/WarbyParker/monocle-mcp/pull/81) `scm_auth_status`, [#82](https://github.com/WarbyParker/monocle-mcp/pull/82) supplier + requisition read tools; stack #74). SCM ships as `scm_*` tools on the existing server with its own IDCS client/scope/session store.
- **Notes**: [projects.fusion_scm_mcp.OTCM-151536](projects.fusion_scm_mcp.OTCM-151536.md)

## OEH-98551 – WMS-I-1006: ship-confirm date clamp (planned ship after planned delivery)
- **Ticket**: https://warbyparker.atlassian.net/browse/OEH-98551
- **RICE**: WMS-I-1006
- **Dates**: 2026-12-14 → 2026-12-16
- **Outcome**: Done 2026-12-16 — ticket Rejected. Clamp live in prod 2026-12-15 (v1.0.58, #3101). 35 stuck shipments reprocessed (15 original + 20 C4 pre-deploy), 11 delivery redrives verified in Oracle; 27 tickets consolidated and Rejected with evidence. Parked: 2+2 confirm-rejected/staged-line divergence (data fix, OEH-99260/99261) and 2 class-5 files; 17 BIP-outage tickets routed to the on-call week of 12-14 (Ariel).
- **Notes**: [projects.WMS-I-1006.OEH-98551](projects.WMS-I-1006.OEH-98551.md)

## OTCM-161531 – OM-I-3015: skip SF orders for EasyPost tracking numbers and purge their table rows
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-161531
- **RICE**: OM-I-3015
- **Dates**: 2026-12-07 → 2026-12-11
- **Outcome**: Done 2026-12-11 — SF orders no longer get tracking references (#3036) and the prod table is cleaned (#3037): 146,389 SF rows deleted, zero failures, verified all-OMG again four days later. VEHO→Veho mapping live (#3044). Follow-ups: #3078 route drop and #3042 stale-PENDING skip in review; 2 Veho FAILED records await re-drive.
- **Notes**: [projects.OM-I-3015.OTCM-161531](projects.OM-I-3015.OTCM-161531.md)

## OTCM-161322 – RMCS-I-3001: PoD for exchange lines on WP_B2C_RETURN orders (6 FSD return-flow pairs)
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-161322
- **RICE**: RMCS-I-3001
- **Dates**: 2026-12-04 → 2026-12-10
- **Outcome**: Done 2026-12-10 — exchange lines on WP_B2C_RETURN orders get PoD on their own contracts (six FSD return-flow pairs). QA Run Evidence comments 996867 + 999857 (19 exchange + 10 warranty + 3 expedite PoD rows loaded on TEST, all ACs verified). PR #1257 (stacked on #1255, stack #1182) stays open and merges at PROD promotion.
- **Notes**: [projects.RMCS-I-3001.OTCM-161322](projects.RMCS-I-3001.OTCM-161322.md)

## OTCM-161091 – RMCS-I-3001: PoD warranty-replacement linkage re-key + contract-end EFF at replacement delivery
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-161091
- **RICE**: RMCS-I-3001
- **Dates**: 2026-12-03 → 2026-12-10
- **Outcome**: Done 2026-12-10 — the PoD report finds warranty replacements on live orders (was keyed on the dead REFERENCE_LINE_ID); contract-end EFF moves to replacement delivery. QA Run Evidence comment 999832 + 12 attachments. PR #1255 (stack #1182) stays open and merges at PROD promotion.
- **Notes**: [projects.RMCS-I-3001.OTCM-161091](projects.RMCS-I-3001.OTCM-161091.md)

## OTCM-160640 – RMCS-I-3001: Sub-day PoD window parameters (time-capable DM masks + ISO monocle format)
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-160640
- **RICE**: RMCS-I-3001
- **Dates**: 2026-12-02 → 2026-12-03
- **Outcome**: Done 2026-12-03 — PoD windows time-capable end to end on dev1/TEST: 35 contiguous 30-min scheduled runs, 38/38 HTTP 204, all six FBDI imports SUCCEEDED (Run Evidence comment 995621 + 12 attachments). PRs #1246 (stacked in #1182) + #3013 stay open and merge at PROD promotion.
- **Notes**: [projects.RMCS-I-3001.OTCM-160640](projects.RMCS-I-3001.OTCM-160640.md)

## OTCM-158835 – RMCS-I-3003: Oracle production values for the RMCS callback URL and contracted-loss item
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-158835
- **RICE**: RMCS-I-3003
- **Dates**: 2026-12-01 → 2026-12-02
- **Outcome**: Done 2026-12-02 — both halves evidenced: prod contracted-loss item 49000008 verified (comment 994561); prod callback URL merged (PR #3009, prod effect pending next tag deploy) and the listener verified live (comment 995074, PR #1242). ESS end-to-end POST bounded to Gate 3 (2026-12-10).
- **Notes**: [projects.RMCS-I-3003.OTCM-158835](projects.RMCS-I-3003.OTCM-158835.md)

## OTCM-160098 – In-Transit Aging Report: qty fix (Total = Qty × Unit Cost) + working item parameters
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-160098
- **RICE**: — (no RICE; BIP WP In-Transit Aging Report, SCM/Costing)
- **Dates**: 2026-11-30 → 2026-12-07
- **Outcome**: Done 2026-12-07 (Jira) — quantities corrected on prod (summed per shipment line; AI Frames ties 1,078 units / $327,387 for Oct-26); Item Catalog/Category/Class parameters work (two broken LOVs repaired in the same update); UAT passed (comment 996869), promoted to Published 2026-12-07.
- **Notes**: [projects.OTCM-160098](projects.OTCM-160098.md)

## OTCM-160175 – RMCS-I-3001: Identify Customer Contracts with Create Accounting = Yes
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-160175
- **RICE**: RMCS-I-3001
- **Dates**: 2026-11-26 → 2026-11-27
- **Outcome**: Done 2026-11-27 — Identify submits Create Accounting = Yes + Summary style + submission date in position 3. PR #2975 **MERGED** (`1551b2beb`); QA Run Evidence comment 991696 all-Pass (five Identify runs; 5 draft accounting entries post-freeze for contracts 24003/24004, one per event; 9 attachments). TEST's freeze period changed from 2 days to immediate.
- **Notes**: [projects.RMCS-I-3001.OTCM-160175](projects.RMCS-I-3001.OTCM-160175.md)

## OEH-94147 – WMS-I-1006: all-SF ship-confirm file timed out in the tracking-reference step
- **Ticket**: https://warbyparker.atlassian.net/browse/OEH-94147
- **RICE**: WMS-I-1006
- **Dates**: 2026-11-23 → 2026-11-23
- **Outcome**: Done 2026-11-23 (terminal) — SF tracking references skip Oracle resolution and store with empty order fields; stage Run Evidence comment 989665 (S1/S2 pass + old-build baseline). PR #2956 MERGED (`a7c3f2839`); prod tag `v1.0.43` pushed, green through stage. Prod apply pending at the pipeline's manual-approval gate; it activates the fix + the split flag.
- **Notes**: [projects.WMS-I-1006.OEH-94147](projects.WMS-I-1006.OEH-94147.md)

## OTCM-159624 – RMCS-I-3001: PoD for Paid Expedite shipping lines at the first delivered line's date
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-159624
- **RICE**: RMCS-I-3001
- **Dates**: 2026-11-19 → 2026-11-24
- **Outcome**: Done 2026-11-24 — the Paid Expedite PoD arm is live on dev1/TEST (byte-verified); QA evidence posted (comments 990237/990238 + 36 attachments), all 7 ACs Pass. PRs #1211 (stacked in #1182) + #2953 stay open and merge at PROD promotion.
- **Notes**: [projects.RMCS-I-3001.OTCM-159624](projects.RMCS-I-3001.OTCM-159624.md)

## OTCM-158442 – OIC MCP server in monocle-mcp (read-only tools + Okta login)
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-158442
- **RICE**: — (no RICE; OIC track of the MCP epic OTCM-158710)
- **Dates**: 2026-11-18 → 2026-12-08 (Done); follow-ups open
- **Outcome**: Done 2026-12-08 (QA pass) — **vstage6 live on stage** with the per-user Okta (IDCS + PKCE) login flow and the 7 read-only OIC tools. Open follow-ups: QA evidence comment still unposted (4 of 7 tools lack live evidence); pod-affinity fix filed as OTCM-162010 (To Do); security PRs A #43 / B #44 open as drafts (flagged: they carry OTCM-161503's scope); C/D queued; row 10 waits on the live S2 probe. 2026-12-11: epic tech-plan review for Gabriel (3-agent adversarial panel) — OTCM-158710's plan matches the build; the unshipped pod-affinity hash is the one divergence and gates prod OIC enablement.
- **Notes**: [projects.OTCM-158442](projects.OTCM-158442.md)

## OTCM-138123 – WMS-I-1005: pick-confirmation idempotency + transaction_failures replay
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-138123
- **RICE**: WMS-I-1005
- **Dates**: 2026-11-10 → 2026-11-17
- **Outcome**: Done 2026-11-17 (QA) — WMS-I-1005 pick confirmations are idempotent on WMS retry: pick-terminal duplicates skip, replays post only the open work. PRs [#2900](https://github.com/WarbyParker/monocle_integrations/pull/2900) + [#2904](https://github.com/WarbyParker/monocle_integrations/pull/2904) merged; stage Run Evidence comment 986809 (14/15 pass, one ESS-cancel boundary disclosed, follow-up drafted).
- **Notes**: [projects.WMS-I-1005.OTCM-138123](projects.WMS-I-1005.OTCM-138123.md)

## OTCM-153073 – RMCS-I-3001: release the warranty PoD when a covered line is canceled pre-shipping
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-153073
- **RICE**: RMCS-I-3001
- **Dates**: 2026-11-03 → 2026-11-06
- **Outcome**: Done 2026-11-06 (QA) — the PoD DM releases the warranty .2 PoD + U record when a covered line is canceled pre-shipping; QA evidence comment 979116; oracle-integration-cloud #1184 (stack #1182) merges at prod promotion.
- **Notes**: [projects.RMCS-I-3001.OTCM-153073](projects.RMCS-I-3001.OTCM-153073.md)

## OTCM-151549 – spike: call Oracle Fusion with an IDCS token from Okta
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-151549
- **RICE**: — (no RICE; spike feeding the SCM/FIN MCP tickets OTCM-151536 / OTCM-151537)
- **Dates**: 2026-11-02 → —
- **Outcome**: In flight — mode B (Okta SSO → IDCS auth-code + PKCE) PROVEN live on dev1 2026-11-09: Fusion applies the person's data security (workers 5→0 rows, suppliers 200→403 vs the service-account baseline). ID-JAG track: trust `WP-OKTA-IPT-DEV1` + confidential exchange client created 2026-11-17 (scheme-less issuer, patch queued); Okta-side app in flight via TECHSERV-14930 (Caitlyn); redemption probe next. Report approved for Confluence.
- **Notes**: [projects.OTCM-151549](projects.OTCM-151549.md)

## OTCM-152262 – RMCS-I-3001: resolve the RMI text source_line_id in the PoD DM
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-152262
- **RICE**: RMCS-I-3001
- **Dates**: 2026-10-30 → 2026-11-04
- **Outcome**: Done 2026-11-04 (QA) — the PoD DM resolves text char5/char1 via lookups (no more ORA-01722), plus pickup and DELIVERY completion gates; QA evidence comment 978153 (7/7 ACs pass). oracle-integration-cloud #1181 stays open until prod promotion; canceled-line release spun off to OTCM-153073.
- **Notes**: [projects.RMCS-I-3001.OTCM-152262](projects.RMCS-I-3001.OTCM-152262.md)

## ON-CALL 2026-11-09 → 2026-11-16
- **Board**: [OEH list](https://warbyparker.atlassian.net/jira/software/c/projects/OEH/list?jql=project%20%3D%20%22OEH%22%0AAND%20created%20%3E%3D%20%222026-11-09%22%0AAND%20created%20%3C%3D%20%222026-11-16%22%0AAND%20status%20NOT%20IN%20(Rejected%2C%20Resolved)%0AORDER%20BY%20created%20DESC)
- **Tickets**: 1 so far — [OEH-91409](https://warbyparker.atlassian.net/browse/OEH-91409) Rejected 11-11 (IN-I-2019 serial mismatch, healed by the next daily run)
- **Top clusters**: IN-I-2019 serialized qty vs serial count (blank serials; 4th occurrence in two weeks — Alexis asked about the FedEx-side pattern)
- **Notes**: [oncall.2026-11](oncall.2026-11.md)

## ON-CALL 2026-10-19 → 2026-10-26
- **Board**: [OEH list](https://warbyparker.atlassian.net/jira/software/c/projects/OEH/list?jql=project%20%3D%20%22OEH%22%0AAND%20created%20%3E%3D%20%222026-10-19%22%0AAND%20created%20%3C%3D%20%222026-10-26%22%0AAND%20status%20NOT%20IN%20(Rejected%2C%20Resolved)%0AORDER%20BY%20created%20DESC)
- **Tickets**: 1,369 at close (11-03) — 876 Rejected · 483 Resolved · 10 open (none ours; [OEH-88666](https://warbyparker.atlassian.net/browse/OEH-88666) closed last — serial fix landed via the FedEx file itself)
- **Top clusters**: WMS-I-1005 pick-confirm bursts (overpick + Oracle-outage ×71) · Comerica ARCS dailies (dup of OEH-76395) · WMS-I-1031 discards/transients · stale feature-flag warnings · IN-I-2019 3FED outage → [OTCM-151550](https://warbyparker.atlassian.net/browse/OTCM-151550)
- **Notes**: [oncall.2026-10](oncall.2026-10.md)

## OTCM-151550 – IN-I-2019: fix cycle count outage (3FED)
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-151550
- **RICE**: IN-I-2019
- **Dates**: 2026-10-27 → 2026-11-03
- **Outcome**: Done 2026-11-03 (QA) — three PRs shipped the dual-create race serialization, the surviving error chain, and traceable event-route tickets (stage `vstage432`, QA evidence comment 977087: S1–S7 all Pass). Orphan-header review routed to functional (OEH-88850 comment 977051); monitor and self-heal parked as open questions.
- **Notes**: [projects.IN-I-2019.OTCM-151550](projects.IN-I-2019.OTCM-151550.md)

## OTCM-149231 – AP-I-3006: customer refund report fails on more than one order number
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-149231
- **RICE**: AP-I-3006
- **Dates**: 2026-10-27 → 2026-10-28
- **Outcome**: Done 2026-10-28 (QA) — DM fix live on dev1 + stage (scalar bind + `order_keys` CTE), proven by QA evidence comment 975346 + 8 console screenshots; oracle-integration-cloud #1169 stays open until prod promotion.
- **Notes**: [projects.AP-I-3006.OTCM-149231](projects.AP-I-3006.OTCM-149231.md)

## OMG-3162 – omg-ui: stage shipment table with fake-delivery modal
- **Ticket**: https://warbyparker.atlassian.net/browse/OMG-3162 (moved; now OTCM-151727)
- **RICE**: — (no RICE; OMG platform work)
- **Dates**: 2026-10-26 → 2026-10-28
- **Outcome**: Done 2026-10-28 (QA) — the stage Shipments tool is live behind the `shipmentsTool` flag: #337 (the tool) + #346 (stage enablement) in `v0.2.102`, QA-feedback #357 (sortable columns + "Actions" label) in `v0.2.114`. Prod keeps the flag off.
- **Notes**: [projects.OMG-3162](projects.OMG-3162.md)

## OTCM-149784 – AR-I-3019: refund unapplied exchange credit memos stranded by the zero-balance skip
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-149784
- **RICE**: AR-I-3019
- **Dates**: 2026-10-23 → 2026-10-27
- **Outcome**: Done — QA-passed 2026-10-27 (10/11, R11 cannot-test on a stage refund-limits outage). **#1147** (`f6079e7b`), **#1151** (`69ebcb3d`), and **#1125** (`129f399f`) merged to main 2026-11-24. #1151 carries #1174 and #1187. The prod applied data model, the refund-history objects, and OIC archive `01.00.0000` are on prod. Ticket file stays frozen.
- **Notes**: [projects.AR-I-3019.OTCM-149784](projects.AR-I-3019.OTCM-149784.md)

## OTCM-150190 – OM-I-3015: split the EasyPost tracker sync onto its own flag
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-150190
- **RICE**: OM-I-3015
- **Dates**: 2026-10-22 → —
- **Outcome**: In flight — PR #2821 open: tracker sync + delivery chain moved off `WMS-I-1006-roosevelt` onto `OM-I-3015-easypost-tracker-sync`; prod ships disabled, flip ticket owns catch-up.
- **Notes**: [projects.OM-I-3015.OTCM-150190](projects.OM-I-3015.OTCM-150190.md)

## OTCM-149147 – AR-I-3018: keep selecting pairs after creation dates fall behind the last run
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-149147
- **RICE**: AR-I-3018
- **Dates**: 2026-10-19 → 2026-10-22
- **Outcome**: **CLOSED (Jira Done 2026-10-22)** — PR #2795 **MERGED** (skip visibility live on stage). Stage QA 15/15 green (evidence comment 973195). **#1064** (`739b71f9`) and **#1143** (`d5238e3d`) merged to main 2026-11-24. The prod unapplied data model and report were created the same day. Ticket file stays frozen.
- **Notes**: [projects.AR-I-3018.OTCM-149147](projects.AR-I-3018.OTCM-149147.md)

## OTCM-146798 – RMCS-I-3001: CPU pickup PoD, QC-fail chain, warranty returns
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-146798
- **RICE**: RMCS-I-3001
- **Dates**: 2026-10-15 → 2026-10-23
- **Outcome**: **CLOSED (Jira Done 2026-10-23)** — round-8 PoD DM live and byte-verified on dev1 and stage; QA evidence complete (round-7 comment + round-8 comment 973591): R1/R2/R3/R9/REG all Pass, Boundary B7 closed by the TestPodQc1/Qc2 fixture. PR #1141 (stacked on #1105) merges at prod promotion after RMCS-I-3003. Residuals: Bugbot prepared replies await user posting; Q23/Q25/Q26 with functional; Guillermo warranty-return data; prod gates at promotion; exception-report ticket with Gabriel.
- **Notes**: [projects.RMCS-I-3001.OTCM-146798](projects.RMCS-I-3001.OTCM-146798.md)

## OTCM-143188 – AR-I-3018: cap credit memos at the invoice balance
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-143188
- **RICE**: AR-I-3018
- **Dates**: 2026-10-12 → 2026-12-02
- **Outcome**: **CLOSED (Jira Done 2026-10-21)** — shipped in #2730/#2731/#2732/#2746/#2747/#2772, stage-verified on vstage388 (8/8 Pass, evidence in Jira comment 971417). **#1134** reached main 2026-11-24 inside the #1064 squash `739b71f9`; **#1136** merged the same day (`3e2ce177`). The prod OIC import of `01.01.0000` was done 2026-11-25, and the **prod schedule was enabled 2026-11-30** (first fire 2026-12-01 04:00 UTC, bookmark flooring the first window at Dec 1 midnight UTC). First ~36h verified clean: 412 runs, all 200/201, all counters zero, no business errors or warnings. AR-I-3019 went live alongside. Ticket file frozen 2026-12-02.
- **Notes**: [projects.AR-I-3018.OTCM-143188](projects.AR-I-3018.OTCM-143188.md)

## OTCM-139198 – retire IN-I-2019L / FEDEX_LEGACY
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-139198
- **RICE**: IN-I-2019L
- **Dates**: 2026-10-12 → —
- **Outcome**: In flight — PR #2700 gates IN-I-2019L callbacks behind retire-in-i-2019l with a controlled 400; PR #2704 (draft) deletes the legacy path, merge-gated on deploy + 30 days; PR 3 (endgame) removes the flag machinery.
- **Notes**: [projects.IN-I-2019L.OTCM-139198](projects.IN-I-2019L.OTCM-139198.md)

## OTCM-139192 – transaction_failures read API
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-139192
- **RICE**: none (epic OTCM-106900 OIC Integration Error Handling)
- **Dates**: 2026-10-05 → 2026-11-11
- **Outcome**: Done 2026-11-11 (QA, Kaio comment 983402) — read API on the custom-auth Lambda, stage `vstage449`, evidence comment 982351 (21/21). Prod tag stays held for OTCM-139191.
- **Notes**: [projects.transaction_failures.OTCM-139192](projects.transaction_failures.OTCM-139192.md)

## OTCM-139313 – RMCS-I-3001 PoD data model: warranty split lines
- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-139313
- **RICE**: RMCS-I-3001
- **Dates**: 2026-09-22 → 2026-10-06
- **Outcome**: PoD DM handles warranty commission split lines (.1/.2/.3); validated ott→dev1 (ESS 117067194), ticket Done; U-row regression + monocle activation PR carried as follow-ups.
- **Notes**: [projects.RMCS-I-3001.OTCM-139313](projects.RMCS-I-3001.OTCM-139313.md)

## Update WMS-I-1021 to store failures into the new dynamo table

- ticket
	- https://warbyparker.atlassian.net/browse/OTCM-138124
- data
	- see integrations/
- test
```
# other credentials can't invoke function url
$(aws configure export-credentials --profile oic --format env)
curl -X POST "https://sjlqdgbb5mesmduz4pw5oj6fsa0ykkxk.lambda-url.us-east-1.on.aws/wms/pack-confirmation" \
  --aws-sigv4 "aws:amz:us-east-1:lambda" \
  --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
  -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
  -H "Content-Type: application/json" \
  -H "oic-instance-id: manual-test-to-global-001" \
  -H "created-timestamp: 2026-09-22T15:00:00" \
  --data-binary @integrations/WMS-I-1021/data/pack_conf_fail_to_unknown_order.json


curl -v -X POST 'https://sjlqdgbb5mesmduz4pw5oj6fsa0ykkxk.lambda-url.us-east-1.on.aws/fedex/pick-ship-confirmation' -H "x-amz-security-token: ${AWS_SESSION_TOKEN}" --aws-sigv4 "aws:amz:us-east-1:lambda" --user "${AWS_ACCESS_KEY_ID}:${AWS_SECRET_ACCESS_KEY}" -H 'Content-Type: application/json' -d @OTCM-118998_flare_to_oic_payload.json
```

## Oracle 26C update regression testing P1
- ticket
	- https://warbyparker.atlassian.net/browse/OTCM-137969
- info
	- sheet: https://docs.google.com/spreadsheets/d/1CLFVupfJpZIsa2F3UD6hB6rxz7vpzfmj

## IN-I-2019 – Consume Flare file via WP SFTP with updated mapping and Oracle Subinventory lookup
- ticket
	- https://warbyparker.atlassian.net/browse/OTCM-138416
- urls
	- s3 https://us-east-1.console.aws.amazon.com/s3/buckets/transfer-stage-data?region=us-east-1&prefix=vendors/fedex/In/&showversions=false
- [cloudwatch](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:logs-insights)
```
SOURCE "arn:aws:logs:us-east-1:844647875270:log-group:/aws/lambda/oic-monocle-integrations-lambda-ott-us-east-1" START=-30m END=0s |
SOURCE "arn:aws:logs:us-east-1:844647875270:log-group:/aws/lambda/oic-monocle-integrations-lambda-stage-us-east-1" START=-30m END=0s |
SOURCE "arn:aws:logs:us-east-1:844647875270:log-group:/aws/lambda/oic-monocle-integrations-events_handler_lambda-ott-us-east-1" START=-30m END=0s |
SOURCE "arn:aws:logs:us-east-1:844647875270:log-group:/aws/lambda/oic-monocle-integrations-events_handler_lambda-stage-us-east-1" START=-30m END=0s |
fields @timestamp, @message, @logStream, @log
| filter @message like /Starting IN-I-2019/
| sort @timestamp desc
| limit 1000
```
- data
	- https://docs.google.com/spreadsheets/d/1HY3LrmESXlm-laJtoIo3ZFAyabfzMRex
- info
```
## On my own words
The integration is used to syncrhonize inventory between what physically exists (fedex) vs what exist in Oracle (ours). It is one-directional, FedEx is the source of truth (it seems). Daily.

## Summary
Bridge between the "physical world" (a warehouse) and the "system of record" (Oracle). 

## Problem:
Warby Parker doesn't ship glasses from its own warehouse — a 3PL (third-party logistics company, in this case FedEx) stores the inventory and ships orders on WP's behalf.

That creates a classic problem: two versions of the truth.

- Oracle ERP thinks it knows how much inventory exists (based on receipts, shipments, adjustments it has processed).
- FedEx's warehouse floor is the physical reality (things get lost, damaged, mis-scanned, stolen...).

These drift apart over time. IN-I-2019 exists to reconcile them: FedEx counts what's physically there and tells Oracle, and Oracle corrects itself to match reality.

## Cycle count
Counting everything in a warehouse at once is called a full physical inventory — expensive, disruptive, usually done once a year (you literally stop operations).

A cycle count is the smarter alternative: you count a subset of items on a rotating schedule (daily/weekly), so everything gets counted eventually without shutting down. Think of it like a bank teller counting their cash drawer at the end of each shift instead of the bank closing for a day to count all its money.

In Oracle, a cycle count has two levels:

- Cycle count definition (header) — the "event": which organization, which subinventories, which items are in scope, plus tolerances (more below). In the code, this is `create_count_definition`.
- Count entries (lines) — the actual counted quantities per item, uploaded afterward. In the code, this is the FBDI CSV built by `__build_csv_data`.

Oracle then compares counted quantity vs. system on-hand quantity and, if the difference is within tolerance, posts an inventory adjustment (a transaction that adds/removes stock so the system matches reality).

## Terminology
Oracle Fusion Cloud ERP / SCM — Warby Parker's system of record. "SCM" = Supply Chain Management, the module family that owns inventory.

Inventory Organization — a logical warehouse inside Oracle. `organization_code = "3FED"` in the code is the org representing the FedEx facility. All inventory balances live under an org.

Subinventory — a subdivision _within_ an org, like labeled areas of the warehouse: `Active` (sellable), `Damaged`, `Quarantine`, `Shrink` (lost/stolen), `Cleaning`, `Rework`... That's why every count line is keyed by (item, subinventory) — this is also why the ticket cares about the `inventoryType → subinventory` mapping: Flare/FedEx tells you _where_ in the building the item was counted, and that must translate to Oracle's subinventory names.
> CORRECTION: glasses can exist in both simultaneoly... it's not the same physical unit in two places. It's the same item (SKU) having _different units_ in different areas: Item "Durand / Whiskey Tortoise / 52mm": 97 units in `Active`, 3 units in `Damaged`. Each physical pair of glasses is in exactly one place at a time.
> Think of subinventories as labeled rooms in the warehouse: sellable stock lives in Active; when a worker finds a scratched frame, they physically move it to the damaged area and record an inventory transaction moving 1 unit from Active → Damaged in Oracle.
> For serialized items it's even stricter: a given serial number lives in exactly one subinventory.

Item Number vs. UPC — Oracle's internal identifier is the item number; FedEx/Flare only knows the UPC (the barcode). The integration must translate UPC → item number before talking to Oracle (read_cycle_count_products with identifier_type = UPC does exactly this). If a UPC doesn't resolve, the line can't be counted — that's the "No counted lines matched ERP product identifiers" error you saw.

On-hand quantity — what Oracle currently believes the stock level is, per (item, subinventory).

Serialized item / serial number — some items are tracked individually (each unit has a unique serial, like frames with unique IDs), not just as a quantity. Rule of thumb in this codebase: if a line has serials, quantity must equal the number of serials — that's the validation in __validate_serialized_line_quantities. Serials also enable precise zeroing: if Oracle thinks serial ABC123 is on-hand but the file doesn't list it, the integration sends a zero-count line for that specific serial.

Tolerances — how much discrepancy Oracle will auto-approve. If the count differs from on-hand by more than the tolerance, the adjustment is held for human approval instead of posting automatically. The integration reads tolerances (`_tolerances_reader`) and attaches them to the count definition.

RICE ID — Warby Parker naming convention for custom components: Reports, Interfaces, Conversions, Extensions. `IN-I-2019` is just the catalog number of this interface ("Inventory – Interface – 2019"). You'll see it in logs as `rice_id`.

FBDI (File-Based Data Import) — Oracle publishes Excel/CSV templates per entity (here: "Cycle Count Import"). You fill the template, zip it, upload it, and Oracle loads it into interface tables (staging tables), validates it, and finally moves it into the real tables. The giant _build_csv_row function with ~100 columns is literally that Oracle template — that's why most columns are None.

UCM (Universal Content Management, a.k.a. WebCenter Content) — Oracle's built-in file server, think "Oracle's Dropbox". The zip is uploaded there first (that's the `savefile_path="scm$/cycleCount$/import$"` — the `$` are UCM path separators).

ESS job (Enterprise Scheduler Service) — Oracle's background job runner. After the file lands in UCM, you submit a job (here InvCcIntrfRecordsProcessJob) that reads the file from UCM and processes it. So the flow is: build CSV → zip → upload to UCM → submit ESS job → Oracle imports.

All of that is hidden behind one port call: import_bulk_data_action.import_data(...).

OIC (Oracle Integration Cloud) — Oracle's middleware/iPaaS. In the current design, OIC sits between FedEx and this service: it receives the FedEx snapshot, drops JSON files into S3 (hence the path vendors/OIC-Proxy/IN-I-2019/...), then calls our POST /fedex/cycle-count endpoint saying "N pages are ready". The ticket removes OIC from this flow — Flare will drop a CSV directly on WP's own SFTP server.

AI vs. non-AI items — items carry a class in Oracle (AI_Frames, AI_Accessories, AI_Consumables vs. everything else). The Roosevelt path splits lines by class and creates two separate cycle counts (FEDEX_AI and FEDEX providers) so the two populations can be approved/adjusted independently in Oracle.

Why zero-count lines matter — this is subtle and central to your ticket. In a file-based interface, absence of a line means "no information", not "zero". If Oracle thinks you have 5 units of item X in Active and the file simply doesn't mention X, Oracle will not zero it out — it assumes X just wasn't counted. To make Oracle correct the balance to zero, you must send an explicit line: item X, subinventory Active, counted quantity = 0. That's the entire purpose of _validate_and_complete_counts (and of the legacy __map_and_include_missing_zero_subinventory_lines): reconcile the file against Oracle's on-hand set and generate explicit zeros for anything missing. The ticket explicitly says to keep this behavior.

Lock codes — FedEx tags each counted transaction with a status (`Available` / `Unavailable`). The integration only trusts lines whose lock code is a known, consistent pair — a data-quality guardrail.

Line. A "line" is just one record in the count file we send to Oracle — one row saying: 
> "Item X, subinventory Y, we physically counted N units."
The critical subtlety: Oracle only processes the lines it receives. If a line is _absent_, Oracle interprets that as _"this item wasn't counted — no information"_ and leaves its balance untouched. It does not interpret absence as zero.


```


## Update lms-files-sync-queue to include origin execution details

- ticket
	- https://warbyparker.atlassian.net/browse/OTCM-138107
- test
```
WMS-I-1005 pick
Processing WMS pick confirmation request

WMS-I-1005 ship
Starting WMS ship confirmation process

WMS-I-1006 (queue consumer)
Processing file

WMS-I-1024
Starting WP WMS-I-1024 LR and Uncut Receipt Confirmation from WMS to LMS/Springfield
Backing up confirmation receipt

IN-I-2060
Starting IN-I-2060 processing for file
```
- [cloudwatch](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:logs-insights)
```
SOURCE "arn:aws:logs:us-east-1:844647875270:log-group:/aws/lambda/oic-monocle-integrations-lambda-ott-us-east-1" START=-30m END=0s |
SOURCE "arn:aws:logs:us-east-1:844647875270:log-group:/aws/lambda/oic-monocle-integrations-lambda-stage-us-east-1" START=-30m END=0s |
fields @timestamp, @message, @logStream, @log
| filter @message like /|Processing file/
| sort @timestamp desc
| limit 1000
```


## ON-CALL: AGO25-AGO31
- board
	- https://warbyparker.atlassian.net/jira/software/c/projects/OEH/list?jql=project%20%3D%20%22OEH%22%0AAND%20created%20%3E%3D%20%222026-08-24%22%0AAND%20created%20%3C%3D%20%222026-08-31%22%0AAND%20status%20NOT%20IN%20(Rejected%2C%20Resolved)%0AORDER%20BY%20created%20DESC
- important tickets:
	- https://warbyparker.atlassian.net/browse/OEH-75264

### WMS-I-1006 Alex wiley
- TO: 1152721
- TO ASN (shipment number): 1445306
- [cloudwatch](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:logs-insights)
```
SOURCE "arn:aws:logs:us-east-1:844647875270:log-group:/aws/lambda/oic-monocle-integrations-lambda-prod-us-east-1" START=-4w END=0s |
SOURCE "arn:aws:logs:us-east-1:844647875270:log-group:/aws/lambda/oic-monocle-integrations-events_handler_lambda-prod-us-east-1" START=-4w END=0s |
fields @timestamp, @message, @logStream, @log
| filter @message like /\b1152721\b|\b1445306\b/
| sort @timestamp desc
| limit 1000
```

## Fix OM-I-3028 to store the last success run, store the transmitted payload
- tickets
	- https://warbyparker.atlassian.net/browse/OTCM-137748

## Move FedEx-to-Oracle shipping method mapping to Oracle lookup table
- tickets
	- https://warbyparker.atlassian.net/browse/OTCM-137468
- logs
- [cloudwatch](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:logs-insights)
```
SOURCE "arn:aws:logs:us-east-1:844647875270:log-group:/aws/lambda/oic-monocle-integrations-lambda-ott-us-east-1" START=-30m END=0s |
SOURCE "arn:aws:logs:us-east-1:844647875270:log-group:/aws/lambda/oic-monocle-integrations-lambda-stage-us-east-1" START=-30m END=0s |
fields @timestamp, @message, @logStream, @log
| filter @message like /Retrieving FedEx shipping methods|Retrieving inventory type/
| sort @timestamp desc
| limit 1000
```

## Update AR-I-3005 query for partial cancellation and partial payments
- tickets
	- https://warbyparker.atlassian.net/browse/OTCM-137422
- 

## RMCS-I-3001 / RMCS-I-3003 – Detect Source Data Errors After Revenue Basis FBDI Validation

- ticket:
	- https://warbyparker.atlassian.net/browse/OTCM-136283
- query:
	- [projects.RMCS-I-3001.archive](projects.RMCS-I-3001.archive.md)
- logs:
- [cloudwatch](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:logs-insights)
```
SOURCE "arn:aws:logs:us-east-1:844647875270:log-group:/aws/lambda/oic-monocle-integrations-lambda-ott-us-east-1" START=-30m END=0s |
SOURCE "arn:aws:logs:us-east-1:844647875270:log-group:/aws/lambda/oic-monocle-integrations-lambda-stage-us-east-1" START=-30m END=0s |
fields @timestamp, @message, @logStream, @log
| filter @message like /Starting proof of delivery upload|Import verification callback - Start/
| sort @timestamp desc
| limit 1000
```


## AR-I-3005 - Pass pay group and remittance messages to Oracle refund SOAP
- ticket
	- https://warbyparker.atlassian.net/browse/OTCM-136458
- docs
```
WSDL
https://fa-evdi-dev1-saasfaprod1.fa.ocs.oraclecloud.com/fscmService/StandardReceiptService?WSDL

Service XSD (createActivityApplicationResponse.result → ActivityApplicationResult)
https://fa-evdi-dev1-saasfaprod1.fa.ocs.oraclecloud.com:443/fscmService/StandardReceiptService?XSD=/oracle/apps/financials/receivables/receipts/shared/standardReceiptService/commonService/StandardReceiptService.xsd

SDO XSD (ActivityApplicationResult.Value → ActivityApplication, including pay group and remittance)
https://fa-evdi-dev1-saasfaprod1.fa.ocs.oraclecloud.com:443/fscmService/StandardReceiptService?XSD=/oracle/apps/financials/receivables/receipts/shared/standardReceiptService/commonService/ActivityApplication.xsd

Prod is the same paths on https://fa-evdi-saasfaprod1.fa.ocs.oraclecloud.com.
```

## OM-I-3028 - ???

- tickets:
	- 
- report
	- `/Custom/WP Integrations/SCM/WP Get Uncuts PO Information by Date or PO Report.xdo`
	- [dev-1](https://fa-evdi-dev1-saasfaprod1.fa.ocs.oraclecloud.com/analytics/saw.dll?bipublisherEntry&Action=open&itemType=.xdo&bipPath=%2FCustom%2FWP%20Integrations%2FSCM%2FWP%20Get%20Uncuts%20PO%20Information%20by%20Date%20or%20PO%20Report.xdo&path=%2Fshared%2FCustom%2FWP%20Integrations%2FSCM%2FWP%20Get%20Uncuts%20PO%20Information%20by%20Date%20or%20PO%20Report.xdo)
	- 
- S3
	- `vendors/Manhattan/OM-I-3028/Archive/OM_I_3028_UNCUTS_PO_MTO_<MMddyyyyHHmmssffff>_<instanceId>.json`

## OM-I-3002 – Update Integration to Transmit B2B Order Type
- tickets:
	- https://warbyparker.atlassian.net/browse/OTCM-136039
- test data
```
y para probar es buscar alguna sales order, las que conozco ya las usamos, y te va a dar error fedex, indicando que ya existe la orden, por ejemplo la 160
162

<nstrgmpr:execute xmlns:mime="http://schemas.xmlsoap.org/wsdl/mime/" xmlns:ns2="http://xmlns.oracle.com/cloud/generic/rest/fault/REST/Outbound_TOs" xmlns:ns1="http://xmlns.oracle.com/cloud/adapter/REST/Outbound_TOs_REQUEST" xmlns:plnk="http://schemas.xmlsoap.org/ws/2003/05/partner-link/" xmlns:ns3="http://www.oracle.com/XSL/Transform/java/com.bea.wli.sb.resources.icsxpathfunctions.ICSInstanceTrackingFunctions" xmlns:nsmpr2="http://xmlns.oracle.com/types/CallReport/1658214879994/OutboundSOAPRequestDocument" xmlns:nsmpr3="http://xmlns.oracle.com/cloud/adapter/nxsd/surrogate/ReadFileIn_OIC" xmlns:nsmpr4="http://xmlns.oracle.com/cloud/adapter/stagefile/ReadReportFile_IN_OIC_REQUEST/types" xmlns:xml="http://www.w3.org/XML/1998/namespace" xmlns:nsmpr5="http://www.oracle.com/2014/03/ic/integration/metadata" xmlns:dvm="http://www.oracle.com/XSL/Transform/java/com.bea.wli.sb.functions.dvm.DVMFunctions" xmlns:nsmpr1="http://xmlns.oracle.com/oxp/service/PublicReportService" xmlns:nxsd="http://xmlns.oracle.com/pcbpel/nxsd" xmlns:orajs9="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath196296991" xmlns:orajs7="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath128480575" xmlns:orajs8="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath1493882859" xmlns:orajs5="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath162298817" xmlns:orajs6="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath737211451" xmlns:orajs3="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath691264191" xmlns:orajs4="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath1031972521" xmlns:orajs1="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath331242329" xmlns:orajs2="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath86288" xmlns:orajs0="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath746293685" xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/" xmlns:ns30="http://xmlns.oracle.com/cloud/adapter/connectivityproperties/REST/Outbound_TOs_REQUEST/RESTOUTRES" xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/" xmlns:orajs10="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath1137717541" xmlns:orajs11="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath1561472592" xmlns:orajs16="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath1083094489" xmlns:orajs17="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath543998698" xmlns:orajs18="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath961648758" xmlns:orajs19="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath1879359763" xmlns:soap12="http://schemas.xmlsoap.org/wsdl/soap12/" xmlns:orajs12="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath695453143" xmlns:orajs13="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath32568430" xmlns:orajs14="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath893301193" xmlns:orajs15="http://www.oracle.com/XSL/Transform/java/oracle.tip.pc.services.functions.JsExecutor_xpath1058324145" xmlns:nstrgdfl="http://xmlns.oracle.com/cloud/adapter/REST/Outbound_TOs/types" xmlns:ns28="http://xmlns.oracle.com/cloud/adapter/stagefile/ReadReportFile_IN_OIC_REQUEST" xmlns:nstrgmpr="http://xmlns.oracle.com/cloud/adapter/REST/Outbound_TOs_REQUEST/types" xmlns:ns29="http://xmlns.oracle.com/cloud/adapter/connectivityproperties/REST/Outbound_TOs_REQUEST/RESTOUTREQ">
  <nstrgdfl:request-wrapper>
    <nstrgdfl:order>
      <nstrgdfl:actionType>Create</nstrgdfl:actionType>
      <nstrgdfl:messageType>DistributionOrder</nstrgdfl:messageType>
      <nstrgdfl:dataSource>API</nstrgdfl:dataSource>
      <nstrgdfl:user>API</nstrgdfl:user>
      <nstrgdfl:customerOrderNumber>160</nstrgdfl:customerOrderNumber>
      <nstrgdfl:orderType>B2B</nstrgdfl:orderType>
      <nstrgdfl:orderDistributionType>Customer Order</nstrgdfl:orderDistributionType>
      <nstrgdfl:orderPriority />
      <nstrgdfl:orderDate>2026-08-06 09:06:29 EDT</nstrgdfl:orderDate>
      <nstrgdfl:deliveryStartDate>2026-08-06 19:59:59 EDT 2026-08-06 19:59:59 EDT 2026-08-06 19:59:59 EDT</nstrgdfl:deliveryStartDate>
      <nstrgdfl:deliveryEndDate>2026-08-06 19:59:59 EDT 2026-08-06 19:59:59 EDT 2026-08-06 19:59:59 EDT</nstrgdfl:deliveryEndDate>
      <nstrgdfl:dsgShipVia />
      <nstrgdfl:routeTo />
      <nstrgdfl:inventoryType />
      <nstrgdfl:residentialDeliveryRequired>C</nstrgdfl:residentialDeliveryRequired>
      <nstrgdfl:shipFrom>
        <nstrgdfl:businessUnit>WRBYUAT</nstrgdfl:businessUnit>
        <nstrgdfl:facility>WMDU</nstrgdfl:facility>
        <nstrgdfl:source>1</nstrgdfl:source>
        <nstrgdfl:companyID>WRBYUAT</nstrgdfl:companyID>
      </nstrgdfl:shipFrom>
      <nstrgdfl:customerInformation>
        <nstrgdfl:customerName>Google LLC</nstrgdfl:customerName>
        <nstrgdfl:shipTo>
          <nstrgdfl:name>Google LLC</nstrgdfl:name>
          <nstrgdfl:addressLine1>76 9th Ave</nstrgdfl:addressLine1>
          <nstrgdfl:addressLine2 />
          <nstrgdfl:addressLine3 />
          <nstrgdfl:city>New York</nstrgdfl:city>
          <nstrgdfl:countryCode>US</nstrgdfl:countryCode>
          <nstrgdfl:state>NY</nstrgdfl:state>
          <nstrgdfl:postalCode>10011</nstrgdfl:postalCode>
          <nstrgdfl:phone>1234567890</nstrgdfl:phone>
        </nstrgdfl:shipTo>
        <nstrgdfl:billTo>
          <nstrgdfl:billingMethod>PP</nstrgdfl:billingMethod>
        </nstrgdfl:billTo>
      </nstrgdfl:customerInformation>
      <nstrgdfl:lines>
        <nstrgdfl:lineNumber>1</nstrgdfl:lineNumber>
        <nstrgdfl:item>846864072971</nstrgdfl:item>
        <nstrgdfl:orderedQuantity>10</nstrgdfl:orderedQuantity>
        <nstrgdfl:inventoryType />
        <nstrgdfl:quantityUOM>EA</nstrgdfl:quantityUOM>
      </nstrgdfl:lines>
      <nstrgdfl:lines>
        <nstrgdfl:lineNumber>3</nstrgdfl:lineNumber>
        <nstrgdfl:item>846864072995</nstrgdfl:item>
        <nstrgdfl:orderedQuantity>30</nstrgdfl:orderedQuantity>
        <nstrgdfl:inventoryType />
        <nstrgdfl:quantityUOM>EA</nstrgdfl:quantityUOM>
      </nstrgdfl:lines>
      <nstrgdfl:lines>
        <nstrgdfl:lineNumber>4</nstrgdfl:lineNumber>
        <nstrgdfl:item>846864073008</nstrgdfl:item>
        <nstrgdfl:orderedQuantity>40</nstrgdfl:orderedQuantity>
        <nstrgdfl:inventoryType />
        <nstrgdfl:quantityUOM>EA</nstrgdfl:quantityUOM>
      </nstrgdfl:lines>
    </nstrgdfl:order>
  </nstrgdfl:request-wrapper>
</nstrgmpr:execute>
```
- ![](assets/Pasted%20image%2020260811114032.png)
- 

## WMS-I-1005 – Update Integration to Transmit Orders to OMG Only After Successful Oracle Processing - includes main/stage merge
- tickets:
	- https://warbyparker.atlassian.net/browse/OTCM-135592
- [cloudwatch](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:logs-insights)
```
fields @timestamp, @message, @logStream, @log
| filter @message like /Processing WMS pick confirmation request/
| sort @timestamp desc
| limit 1000
```

## AP-I-3006 – Update Credit Memo Report to Retrieve Only AR REFUND Payment Request Invoices
- tickets:
	- https://warbyparker.atlassian.net/browse/OTCM-135713

## RMCS-I-3001 Update Order Type naming convention
- tickets:
	- https://warbyparker.atlassian.net/browse/OTCM-135573

## AR-I-3005 Update payment method code
- tickets:
	- https://warbyparker.atlassian.net/browse/OTCM-135075
- oracle:
	- SCM : WP_GET_RECEIPT_REFUND_INFORMATION
	- Home > Receivables > Accounts Receivable, then in right menu Manage Receipts
		- ![](assets/Pasted%20image%2020260810111449.png)
		- ![](assets/Pasted%20image%2020260814151746.png)
	- Payables > Manage Invoices, use the transaction number of the application
		- ![](assets/Pasted%20image%2020260814151809.png)
		- 
- test
	- OIC
- [cloudwatch](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:logs-insights)
```
SOURCE "arn:aws:logs:us-east-1:844647875270:log-group:/aws/lambda/oic-monocle-integrations-lambda-stage-us-east-1" START=-172800s END=0s |
fields @timestamp, @message, @logStream, @log
| filter @message like /Starting unapplied receipt refund process/
| sort @timestamp desc
| limit 1000
```

## AP-I-3006 Update integration logic
- tickets:
	- https://warbyparker.atlassian.net/browse/OTCM-135373

## RMCS-I-3001 Update BIP report to include split lines 
- tickets:
	- https://warbyparker.atlassian.net/browse/OTCM-135308

## ON-CALL: JUL6-JUL12
- https://warbyparker.atlassian.net/jira/software/c/projects/OEH/list?jql=project%20%3D%20%22OEH%22%0AAND%20created%20%3E%3D%20%222026-07-06%22%0AAND%20created%20%3C%3D%20%222026-07-13%22%0AAND%20status%20NOT%20IN%20(Rejected%2C%20Resolved)%0AORDER%20BY%20created%20DESC
- self-heal maybe?
	- https://warbyparker.atlassian.net/browse/OEH-69691

## IN-I-2017B FLARE to OIC: Ship Confirmation (AI SRW)
- tickets
	- https://warbyparker.atlassian.net/browse/OTCM-118998
- s3:
	- https://us-east-1.console.aws.amazon.com/s3/buckets/transfer-stage-data?region=us-east-1&prefix=vendors/OIC-Proxy/IN-I-2017B/Archive/&showversions=false
	- https://us-east-1.console.aws.amazon.com/s3/object/transfer-stage-data?region=us-east-1&prefix=vendors/OIC-Proxy/IN-I-2017B/Archive/fedex_ship_conf_TO_1123866_07072026214943_v2G9LnpNEfGCVXfkx3ah-g.json
	- vendors/OIC-Proxy/IN-I-2017B/Archive/fedex_ship_conf_TO_1165860_07222026202940_C41fsYYMEfGdWMmnlTHzlw
- docs:
	- https://docs.google.com/document/d/1LRj62d2Dr8EMAyL275a3F4wCJlFQ58_f/edit
	- https://docs.google.com/document/d/1aV-YWDpvOCI7EvY5_e27J0iurPMAC5sT/edit
- notes
```
- SCAC = Standard Carrier Alpha Code — identifies the carrier (who ships it). Examples from this file: `UPS`, `FDEG` (FedEx Ground), `UPSW`, `BGLF`.
- SCSC = Standard Carrier Service Code — identifies the service level / ship method (how it ships). Examples: `GND`, `2DA`, `NDA`, `FEDEX_GROUND`.
```
- [cloudwatch](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:logs-insights)
```
SOURCE "arn:aws:logs:us-east-1:844647875270:log-group:/aws/lambda/oic-monocle-integrations-lambda-stage-us-east-1" START=-604800s END=0s |
fields @timestamp, @message, @logStream, @log
| filter @message like /Published Flare ship event to SNS/   -- Processing FedEx ship confirmation
| sort @timestamp desc
| limit 1000
```
- test
```
$(aws configure export-credentials --profile oic --format env)

# STAGE
curl -v -X POST 'https://sjlqdgbb5mesmduz4pw5oj6fsa0ykkxk.lambda-url.us-east-1.on.aws/fedex/pick-ship-confirmation' -H "x-amz-security-token: ${AWS_SESSION_TOKEN}" --aws-sigv4 "aws:amz:us-east-1:lambda" --user "${AWS_ACCESS_KEY_ID}:${AWS_SECRET_ACCESS_KEY}" -H 'Content-Type: application/json' -d @OTCM-118998_flare_to_oic_payload.json
```


## RMCS-I-3001 Create monocle-app domain integration
- tickets
	- https://warbyparker.atlassian.net/browse/OTCM-129762
- info:
	- This is the endpoint used to listen for callback events using SOAP (onJobCompletion) -> to create a new SOAP Connection
		- https://fa-evdi-dev1-saasfaprod1.fa.ocs.oraclecloud.com/ess/esswebservice?WSDL=ESSWebServiceAbstract.wsdl
	- After adding an integration that will acts as a Callback URL:
		- https://oictest2-axhxufzsltne-px.integration.us-phoenix-1.ocp.oraclecloud.com/ic/ws/integration/v1/flows/soap/ERP_RMCS_SOAP_CALLB_HANDL_TEST/1.0?wsdl
	- This is one similar, but uses internally the onJobCompletion operation
		- https://fa-evdi-dev1-saasfaprod1.fa.ocs.oraclecloud.com/ess/esswebservice?WSDL
	- Revenue guide from scribd
		- https://docs.google.com/document/d/12VRKsYwkh6lv4MtG9K0LKcpCtTPYzCfE/edit
	- Revenue data import guide
		- https://docs.oracle.com/en/cloud/saas/financials/26b/fafrm/how-revenue-basis-import-data-is-processed.html#s20057541
		- https://docs.oracle.com/en/cloud/saas/financials/26b/fafrm/import-additional-satisfaction-events-for-revenue-contracts.html#Suspend-Revenue-Recognition
		- https://docs.oracle.com/en/cloud/saas/financials/26b/fafrm/guidelines-for-working-with-additional-satisfaction-events.html
		- https://docs.oracle.com/en/cloud/saas/financials/26b/fafrm/revenue-recognition-for-additional-satisfaction-events.html
		- https://docs.oracle.com/en/cloud/saas/financials/25c/fafrm/how-revenue-basis-import-data-is-processed.html#How-Revenue-Data-Is-Processed
> You can import the fulfillment of additional satisfaction events using the VRM_SOURCE_DOC_ADDL_SUBLINES tab in the Revenue Basis Data Import template. Run the Validate Customer Contracts process to validate the additional satisfaction event data. You can view and correct validation and data errors using the Correct Contract Document Errors spreadsheet.

- test
	- data: https://fa-evdi-dev1-saasfaprod1.fa.ocs.oraclecloud.com/analytics/saw.dll?bipublisherEntry&Action=open&itemType=.xdo&bipPath=%2FCustom%2FWP%20Integrations%2FFIN%2FWP%20RMCS%20Order%20Details%20Additional%20Sub%20Lines%20Report.xdo&path=%2Fshared%2FCustom%2FWP%20Integrations%2FFIN%2FWP%20RMCS%20Order%20Details%20Additional%20Sub%20Lines%20Report.xdo
	- jobs: https://fa-evdi-dev1-saasfaprod1.fa.ocs.oraclecloud.com/fscmUI/faces/FuseOverview?fndGlobalItemNodeId=itemNode_tools_scheduled_processes_fuse_plus&_afrLoop=4032567672262117&_afrWindowMode=0&_afrWindowId=ymJiUJowDFqk&_adf.ctrl-state=VxVI2bFa4q27_6&_afrFS=16&_afrMT=screen&_afrMFW=1920&_afrMFH=993&_afrMFDW=1920&_afrMFDH=1080&_afrMFC=8&_afrMFCI=0&_afrMFM=0&_afrMFR=96&_afrMFG=0&_afrMFS=0&_afrMFO=0
```
Calling lambda API endpoint with OIC creds
$(aws configure export-credentials --profile oic --format env)
$(aws configure export-credentials --profile ott --format env)

# OTT
curl -v -X POST 'https://bocjed6ra6ycbe2wampw2idkiq0hihsg.lambda-url.us-east-1.on.aws/rmcs/proof-of-delivery-upload' -H "x-amz-security-token: ${AWS_SESSION_TOKEN}" --aws-sigv4 "aws:amz:us-east-1:lambda" --user "${AWS_ACCESS_KEY_ID}:${AWS_SECRET_ACCESS_KEY}" -H 'Content-Type: application/json' -d '{"sales_order_numbers" : ["19"]}' -H "OIC-Instance-ID: 1"

# STAGE
curl -v -X POST 'https://sjlqdgbb5mesmduz4pw5oj6fsa0ykkxk.lambda-url.us-east-1.on.aws/rmcs/proof-of-delivery-upload' -H "x-amz-security-token: ${AWS_SESSION_TOKEN}" --aws-sigv4 "aws:amz:us-east-1:lambda" --user "${AWS_ACCESS_KEY_ID}:${AWS_SECRET_ACCESS_KEY}" -H 'Content-Type: application/json' -d '{"sales_order_numbers" : ["19"]}' -H "OIC-Instance-ID: 1"
```

## RMCS-I-3001 Create monocle-app Customer Contract Source Data Import FBDI
- tickets
	- https://warbyparker.atlassian.net/browse/OTCM-129760

## RMCS-I-3001 Create BIP report to retrieve deliver and shipped date of SOs
- tickets
	- https://warbyparker.atlassian.net/browse/OTCM-129759

## RMCS-I-3001 - Proof of delivery upload in RMCS - FBDI Approach
- query
[projects.RMCS-I-3001.archive](projects.RMCS-I-3001.archive.md)
- flow:
	- callback: WP Revenue Basis Data Import Callback
	- https://design.integration.us-phoenix-1.ocp.oraclecloud.com/?root=monitoringTracking&oj_Router=1N4IgTg9hAuIFzAL6KA&integrationInstance=oictest2-axhxufzsltne-px
- info
```
Proof of Delivery upload (RMCS-I-3001) → Import Revenue Basis Data

> After importing your revenue data: 1) Run Validate Customer Contract Source Data, 2) correct errors, 3) run Identify Customer Contracts.

1. POD is an additional satisfaction event on `VRM_SOURCE_DOC_ADDL_SUBLINES` [https://docs.oracle.com/en/cloud/saas/financials/26b/fafrm/guidelines-for-importing-additional-satisfaction-events.html](https://docs.oracle.com/en/cloud/saas/financials/26b/fafrm/guidelines-for-importing-additional-satisfaction-events.html)
    
2. That sheet belongs to `RevenueDataImportTemplate.xlsm`; scheduled process is Import Revenue Basis Data [https://docs.oracle.com/en/cloud/saas/financials/26b/oefbf/revenuebasisdataimport-3195.html](https://docs.oracle.com/en/cloud/saas/financials/26b/oefbf/revenuebasisdataimport-3195.html)
    
3. Manual load steps: "Select Import Revenue Basis Data as the import process" [https://docs.oracle.com/en/cloud/saas/financials/26b/fafrm/how-revenue-basis-import-data-is-processed.html](https://docs.oracle.com/en/cloud/saas/financials/26b/fafrm/how-revenue-basis-import-data-is-processed.html)
    
4. Billing is a different process (for contrast) [https://docs.oracle.com/en/cloud/saas/financials/26b/fafrm/how-billing-data-import-data-is-processed.html](https://docs.oracle.com/en/cloud/saas/financials/26b/fafrm/how-billing-data-import-data-is-processed.html) [https://docs.oracle.com/en/cloud/saas/financials/26b/oefbf/billingdataimport-3228.html](https://docs.oracle.com/en/cloud/saas/financials/26b/oefbf/billingdataimport-3228.html)
    
5. Warby internal spec (section 1.2) `docs/RMCS-I-3001/RMCS-I-3001 - Proof of delivery upload in RMCS - FBDI Approach.docx.md`
    
6. Stage pod confirmation — ESS job `111610505`, argument1 = `54`, Import Process = Import Revenue Basis Data

---

|[Revenue Basis Data Import (FBDI catalog)](https://docs.oracle.com/en/cloud/saas/financials/26b/oefbf/revenuebasisdataimport-3195.html)|UCM account: `fin/revenueManagement/import`|
|[How Revenue Basis Import Data Is Processed](https://docs.oracle.com/en/cloud/saas/financials/26b/fafrm/how-revenue-basis-import-data-is-processed.html)|_"Select fin/revenueManagement/import as the account"_ in File Import and Export|
|[ERP Integrations REST API](https://docs.oracle.com/en/cloud/saas/financials/26b/farfa/op-erpintegrations-post.html)|`DocumentAccount` format with `$` escaping|

```
- CURSOR REQUEST ID: bcfca2bf-e172-41a0-bc62-89cc14a53c1f
```
RMCS stands for Revenue Management Cloud Service. It is an Oracle Fusion Cloud ERP module whose job is to decide when and how much revenue a company can recognize, according to accounting rules (especially ASC 606 / IFRS 15).
1. A B2C sales order is created on 05/29/2026.
2. Items ship on 06/03/2026.
3. The customer actually receives them on 06/05/2026.

OM: What did the customer order, ship, and receive?
AR: What do we bill and collect?
RMCS: When can we count that sale as revenue in the books?

OM knows about the order and shipment. RMCS needs to know that delivery happened before it can treat the revenue obligation as satisfied.
That is exactly what RMCS-I-3001 does: upload **Proof of Delivery** (POD) into RMCS so revenue can be recognized at the right time.

   Customer places order
        ↓
   Order Management (OM)     ← operational truth: order, ship, deliver
        ↓
   Revenue Management (RMCS) ← accounting truth: when revenue is earned
        ↓
   General Ledger (GL)       ← financial postings

Flow:
1. A sales order line is shipped and delivered in OM
2. Delivery date is stored on the shipment line (from EasyPost, in Warby’s case)
3. Integration finds new/changed delivered lines since last run
4. Integration maps OM/RMCS IDs into FBDI sheet 4
5. FBDI file is uploaded to Oracle Fusion
6. RMCS validates against existing contract lines
7. If valid → satisfaction event recorded → revenue recognition can proceed
8. If invalid → errors appear in “Correct Contract Document Errors in Spreadsheet”

|Document type|Module|Typical purpose|Relation to RMCS tickets|
|---|---|---|---|
|Sales order|OM|Customer buys product|3001 (fulfillment/POD), 3003 (order details)|
|RMA / return order|OM|Customer returns product|3003 (order details), not POD|
|AR invoice|AR|Bill the customer|3002 (billing lines)|
|AR credit memo|AR|Reverse/adjust billing|3002|
|Transfer order|OM/INV|Move stock between warehouses|Not in these RMCS tickets|
|Purchase order|Procurement|Buy from supplier|Not in these RMCS tickets|
|Work order|Manufacturing|Build/assemble items|Not in these RMCS tickets|

3003 → What was sold or returned? (master order data → RMCS contract/source doc)
3001 → Was the sale fulfilled? (POD → satisfaction event → earn revenue)
3002 → What was billed/credited? (AR invoice / credit memo → billing side)

> 3001 records proof that we delivered on a sales order so RMCS can recognize revenue.  
> 3003 supplies order and RMA master data so RMCS can create the contract/source document in the first place.  
> 3002 handles the billing and credit side in AR.  
> Returns are not negative POD; they are separate documents and events (3003 + 3002).

why not one report?
1. Different triggers — contract creation (3003) vs delivery date change (3001) vs invoice posted (3002).
2. Different RMCS FBDI targets — source documents vs additional satisfaction events vs billing lines.
3. RMA in 3003 only — product owners already split the domain.
4. POD is meaningless for RMA — returns use return/receipt/credit semantics, not “proof of delivery to customer.”
```
- tickets
	- https://warbyparker.atlassian.net/browse/OTCM-129759
	- 
- related tickets from others
	- 3002: https://warbyparker.atlassian.net/browse/OTCM-129764
	- 3003: https://warbyparker.atlassian.net/browse/OTCM-129771
	- callback 3001/3003: https://warbyparker.atlassian.net/browse/OTCM-105309
		- `monocle_integrations/_domain/_integrations/_wp_import_verification_callback/_wp_import_verification_callback.py`
```
RMCS-I-3001
“When was it shipped/delivered?” → feeds POD / fulfillment events in RMCS
RMCS-I-3003
“What was sold or returned?” → feeds contract / source document creation in RMCS
RMCS-I-3002
“What was billed or credited?” → feeds AR billing events in RMCS
```
- docs
	- FSD: https://docs.google.com/document/d/1BZInnIPHh0s6zG6n6Q6I93yGBVjl28Z8/edit
	- FSD mapping: https://docs.google.com/spreadsheets/d/1ZTlE9RFYYRHej9ZPCi3zxAwbA0hv9MoF/edit?gid=470165428#gid=470165428
	- FBDI sheet: https://docs.google.com/spreadsheets/d/19e-Ga-ryrvCWIXhlQ4JdYJaeDIcrCCik/edit?gid=2037721153#gid=2037721153
- test:
```
El reporte se encuentra en:  

- https://fa-evdi-dev1-saasfaprod1.fa.ocs.oraclecloud.com/analytics/saw.dll?bipublisherEntry&Action=open&itemType=.xdo&bipPath=%2FCustom%2FWP%20Integrations%2FFIN%2FWP%20RMCS%20Order%20Details%20Additional%20Sub%20Lines%20Report.xdo&path=%2Fshared%2FCustom%2FWP%20Integrations%2FFIN%2FWP%20RMCS%20Order%20Details%20Additional%20Sub%20Lines%20Report.xdo
  
- https://fa-evdi-test-saasfaprod1.fa.ocs.oraclecloud.com/analytics/saw.dll?bipublisherEntry&Action=open&itemType=.xdo&bipPath=%2FCustom%2FWP%20Integrations%2FFIN%2FWP%20RMCS%20Order%20Details%20Additional%20Sub%20Lines%20Report.xdo&path=%2Fshared%2FCustom%2FWP%20Integrations%2FFIN%2FWP%20RMCS%20Order%20Details%20Additional%20Sub%20Lines%20Report.xdo
```
## OM-I-3015 – Create Scheduled Sync for Tracking Numbers with EasyPost
- TODO: CREATE THE API KEY WE ARE GOING TO USE IN PROD
- tickets:
	- initial monolith: https://warbyparker.atlassian.net/browse/OTCM-120426
	- sqs: https://warbyparker.atlassian.net/browse/OTCM-125481
	- enqueue process: https://warbyparker.atlassian.net/browse/OTCM-125483
- test
```
$(aws configure export-credentials --profile oic --format env)

curl -v -X POST 'https://sjlqdgbb5mesmduz4pw5oj6fsa0ykkxk.lambda-url.us-east-1.on.aws/easypost/tracker/sync' -H "x-amz-security-token: ${AWS_SESSION_TOKEN}" --aws-sigv4 "aws:amz:us-east-1:lambda" --user "${AWS_ACCESS_KEY_ID}:${AWS_SECRET_ACCESS_KEY}" -H "OIC-Instance-ID: 1"
```

```
$(aws configure export-credentials --profile oic --format env)

python scripts_local/seed_tracking_references_stage.py --confirm stage --pending 1 --enqueued 0 --created 0 --failed 0 --skipped 0 --table oic-monocle-integrations-stage-tracking-references --single-write

```
- logs
```
fields @timestamp, @message, @logStream, @log
| filter @message like /OM-I-3015/
| sort @timestamp desc
| limit 1000
```

## AP-I-3006 – Create Report and Monocle Reader for Refund Information

- query:
	- [projects.AP-I-3006](projects.AP-I-3006.md)
- tickets:
	- https://warbyparker.atlassian.net/browse/OTCM-117265


## WMS-I-1005 – Update Pick Slip Confirmation Adapter to Send Short Pick Reason Only When Applicable
- tickets
	- https://warbyparker.atlassian.net/browse/OTCM-119708


## ON-CALL: MAY18-MAY25
- https://warbyparker.atlassian.net/jira/software/c/projects/OEH/issues?jql=project%20%3D%20%22OEH%22%20AND%20created%20%3E%3D%20%222026-05-18%22%20AND%20created%20%3C%3D%20%222026-05-25%22%20ORDER%20BY%20created%20DESC
- 2 tickets on hold

## OM-I-3015 – Create EasyPost Adapter to Create and Retrieve Trackers
- tickets:
	- adapter: https://warbyparker.atlassian.net/browse/OTCM-115284
- docs:
	- joshua&luis abrie: 
		- [day-20260508](day/day-20260508.md)
	- easypost: 
		- https://docs.easypost.com/docs/trackers
		- https://docs.easypost.com/guides/tracking-guide
	- usps 3.2: https://apis.usps.com/tracking/v3r2
	- usps legacy: https://apis.usps.com/tracking/v3
		- https://developers.usps.com/sites/default/files/apidoc_specs/tracking-v3r2_11.yaml


## AR-I-3019 – Create Integration to Perform Credit Memo Processing
- tickets:
	- integration: https://warbyparker.atlassian.net/browse/OTCM-112853
	- michael: https://warbyparker.atlassian.net/browse/OTCM-108251
- s3:
	- https://us-east-1.console.aws.amazon.com/s3/buckets/transfer-stage-data?region=us-east-1&prefix=vendors/credit_memos/AR-I-3019/Archive/&showversions=false
- test:
	- see Postman for CURL command
```
Calling lambda API endpoint with OIC creds
$(aws configure export-credentials --profile oic --format env)

curl -v -X POST 'https://sjlqdgbb5mesmduz4pw5oj6fsa0ykkxk.lambda-url.us-east-1.on.aws/ar/credit-memo-processing' -H "x-amz-security-token: ${AWS_SESSION_TOKEN}" --aws-sigv4 "aws:amz:us-east-1:lambda" --user "${AWS_ACCESS_KEY_ID}:${AWS_SECRET_ACCESS_KEY}" -H 'Content-Type: application/json' -d '{"start_date" : "2026-04-01T00:00:00", "end_date": "2026-05-15T00:00:00"}'

curl -v -X POST 'https://sjlqdgbb5mesmduz4pw5oj6fsa0ykkxk.lambda-url.us-east-1.on.aws/ar/credit-memo-processing' -H "x-amz-security-token: ${AWS_SESSION_TOKEN}" --aws-sigv4 "aws:amz:us-east-1:lambda" --user "${AWS_ACCESS_KEY_ID}:${AWS_SECRET_ACCESS_KEY}" -H 'Content-Type: application/json' -d '{"credit_memo_trx_numbers" : ["1001"]}'  -- 1001 / 300000820155229 / CM_Refund_Test1

dev1:
?
```
- logs
```
Starting AR-I-3019 credit memo processing
```
- notes
	- Credit memo number  e invoice tienen el mismo transaction reference
	- transaction reference es el Sales order creado
	- un Credit memo number  e invoice por transaction reference


## CM-I-3000P (CM-I-3004? CM-I-3007?) - PayPal SFTP Integration and File Sync to S3

- tickets:
	- integration: https://warbyparker.atlassian.net/browse/OTCM-109709
	- oic sched: https://warbyparker.atlassian.net/browse/OTCM-109710
- SFTP access (from Ivan Aguirre)
	- https://github.com/WarbyParker/order-management-gateway/pull/225/changes#diff-942100cadaf12f140d496e256bea7b5788e2b5371de32534279ea603d1c434b4R265-R267
- s3:
	- https://us-east-1.console.aws.amazon.com/s3/buckets/transfer-stage-data?region=us-east-1&prefix=vendors/external_transactions/CM-I-3005/In/&showversions=false
	- https://us-east-1.console.aws.amazon.com/s3/buckets/transfer-stage-data?region=us-east-1&prefix=vendors/cash_reconciliation/CM-I-3004/In/&showversions=false
- test:
```
Calling lambda API endpoint with OIC creds
$(aws2 configure export-credentials --profile oic --format env)
curl -v -X POST 'https://sjlqdgbb5mesmduz4pw5oj6fsa0ykkxk.lambda-url.us-east-1.on.aws/paypal/sftp-file-sync' -H "x-amz-security-token: ${AWS_SESSION_TOKEN}" --aws-sigv4 "aws:amz:us-east-1:lambda" --user "${AWS_ACCESS_KEY_ID}:${AWS_SECRET_ACCESS_KEY}" -H 'Content-Type: application/json' -d '{"target_date" : "2026-03-01"}'
```

## AR-I-3019 – Create SOAP Adapter for Credit Memo Refund Transaction Creation

- tickets:
	- https://warbyparker.atlassian.net/browse/OTCM-108230
- oracle soap api:
	- https://fa-evdi-dev1-saasfaprod1.fa.ocs.oraclecloud.com/fscmService/CreditMemoService?WSDL
- docs:
	- https://docs.oracle.com/en/cloud/saas/financials/25d/oeswf/receivablescreditmemo-d16509e18469.html#createOnAccountCreditMemoRefund
- test data:
	- Use this query: https://warbyparker.atlassian.net/browse/OTCM-108251

## WMS-I-1006 – Add Source Type Support and SNS Grouping (Ship)

- tickets:
	- https://warbyparker.atlassian.net/browse/OTCM-107354
- s3:
	- https://us-east-1.console.aws.amazon.com/s3/buckets/transfer-stage-data?prefix=vendors%2FManhattan%2FWMS-I-1006%2F&region=us-east-1
- query for new relic:
```
SELECT * FROM SpanEvent  where name = 'labs_integrations_transaction_handler' and helios.environment = 'stage'
 SINCE 10 days ago UNTIL now
```

## WMS-I-1020 – Add Source Type Support and SNS Grouping for Wave Release

- tickets:
	- main: https://warbyparker.atlassian.net/browse/OTCM-107351
	- SF global parent: https://warbyparker.atlassian.net/browse/WMS-964
	- OMG global parent: https://warbyparker.atlassian.net/browse/OMG-232
- test data:
	- check: https://warbyparker.atlassian.net/browse/WMS-1029
- s3 files:
	- stage: https://us-east-1.console.aws.amazon.com/s3/buckets/transfer-stage-data?prefix=vendors%2FManhattan%2FWMS-I-1020%2F&region=us-east-1
- expected error on production
	- We **might** encounter old orders that won't have the Source field: Alternatives: 1) fail the whole request (according Miguel, the whole request is needed) 2) Assume that records that don't have the Source field are from SF
		- ![](assets/Pasted%20image%2020260421165005.png)
- FTP error (`SFTP Connection Error: [Errno None] Unable to connect to port 22869 on 172.20.20.144 or 172.20.21.230`)
	- Channel: # lasvegas-wms-implementation
	- ![](assets/Pasted%20image%2020260422084043.png)

## CM-I-3007 - Event Listener and External Transaction Processing
- tickets:
	- https://warbyparker.atlassian.net/browse/OTCM-106697

## Update S3 paths for cash/insurance reconciliation
- tickets:
	- https://warbyparker.atlassian.net/browse/OTCM-106693
- s3 files:
	- https://us-east-1.console.aws.amazon.com/s3/buckets/transfer-stage-data?prefix=vendors%2Fcash_reconciliation%2FCM-I-3004%2F&region=us-east-1

## WMS-I-1005 - pick release line shipment
- tickets:
	- pickrelease adapter: https://warbyparker.atlassian.net/browse/OTCM-105690
	- update integration logic: https://warbyparker.atlassian.net/browse/OTCM-105694
- docs:
	- FSD: https://drive.google.com/file/d/1mbxE4J-vFY6PqVlBJw8J0eqashthZ4FH/
	- API: https://docs.oracle.com/en/cloud/saas/supply-chain-and-manufacturing/25d/fasrp/api-inventory-management-shipment-line-change-requests.html
- oracle erp:
	- oracle get shipment lines from transfer order: see [requests](requests.md)
- s3 files:
	- stage: https://us-east-1.console.aws.amazon.com/s3/buckets/transfer-stage-data?prefix=vendors%2FManhattan%2FWMS-I-1005%2F&region=us-east-1
- logs:
	- `https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:logs-insights$3FqueryDetail$3D~(end~0~start~-3600~timeType~'RELATIVE~tz~'LOCAL~unit~'seconds~editorString~'fields*20*40timestamp*2c*20*40message*2c*20*40logStream*2c*20*40log*0a*7c*20filter*20*40message*20like*20*2fWMS-I-1005*2f*0a*7c*20sort*20*40timestamp*20desc*0a*7c*20limit*201000~queryId~'adfba303-53c5-4036-95e6-792ef8f02d02~source~(~'*2faws*2flambda*2foic-monocle-integrations-lambda-stage-us-east-1)~lang~'CWLI~logClass~'STANDARD~queryBy~'logGroupName)`


---
## IN-I-2054 - update PO ASNs outbound
- tickets:
	- report+integration: https://warbyparker.atlassian.net/browse/OTCM-105519
- days:
	- [day-20260305](day/day-20260305.md)

---
## CM-I-3004 - payout bank statement import

- tickets:
	- S3 event listener: https://warbyparker.atlassian.net/browse/OTCM-104196
	- integration (upload zip): https://warbyparker.atlassian.net/browse/OTCM-104332
	- bank statement callback: https://warbyparker.atlassian.net/browse/OTCM-105215
- s3:
	- stage: https://us-east-1.console.aws.amazon.com/s3/buckets/transfer-stage-data?region=us-east-1&prefix=vendors%2Fcash_reconciliation%2FCM-I-3004%2F&tab=objects
- QA steps:
	- Live tail the Cloudwatch logs:
		- /aws/lambda/oic-monocle-integrations-events_handler_lambda-stage-us-east-1
		- /aws/lambda/oic-monocle-integrations-lambda-stage-us-east-1
	- Open OIC instances monitoring for WP Bank Statements Callback Integration:
		- https://design.integration.us-phoenix-1.ocp.oraclecloud.com/?root=monitoringTracking&oj_Router=1N4IgTg9hAuIFzAL6KA&integrationInstance=oictest2-axhxufzsltne-px
	- Then, upload CA-stripe-2026-03-15.zip to https://us-east-1.console.aws.amazon.com/s3/buckets/transfer-stage-data?region=us-east-1&prefix=vendors/cash_reconciliation/CM-I-3004/In/
	- See logs on events_handler_lambda
		- ![](assets/Pasted%20image%2020260325114609.png)
	- Open OIC to see the instance being run.
		- ![](assets/Pasted%20image%2020260325114257.png)
	- See logs on lambda
		- ![](assets/Pasted%20image%2020260325114442.png)
```
/aws/lambda/oic-monocle-integrations-events_handler_lambda-stage-us-east-1
fields @timestamp, @message, @logStream, @log
| filter @message like /CM-I-3004/
| sort @timestamp desc
| limit 1000

/aws/lambda/oic-monocle-integrations-lambda-stage-us-east-1
fields @timestamp, @message, @logStream, @log
| filter @message like /callback/
| sort @timestamp desc
| limit 1000
```
- classes:
	- WpCmI3004PayoutBankStatementFilesListener
- docs:
	- FSD: https://docs.google.com/document/d/1RWzYl3VdoZdHLroiwXv3aiXXo4kWqZ9l
- additional info about cash reconciliation report from Providers (Stripe, Paypal, Affirm)
	- [projects.cash-reconciliation](projects.cash-reconciliation.md)
- OIC: WP Bank Statements Callback Integration
```
'BANK-STATEMENTS-CALLBACK'
lookupValue('WP_CMN_INT_UTIL_LKP', 'IntegrationRICEId', VAR_RICE_ID, 'RESTApiURI', '')
curl --verbose -X POST https://sjlqdgbb5mesmduz4pw5oj6fsa0ykkxk.lambda-url.us-east-1.on.aws/{import-verification-uri} \ -H "Authorization: [authorization-value]" \ -H "Content-Type: application/json" \ -d '{ "import_event_response" : { "status" : "SUCCEEDED", "jobs" : [ { "id" : "12345", "name" : "Load Interface File for Imports", "status" : "SUCCEEDED", "document_name" : "EDI835-2025-12-16-CECEOB_Warby Parker_12162025_f50-Reimbursement.zip" }, { "id" : "98765", "name" : "Import Bank Statements from a Spreadsheet", "status" : "SUCCEEDED", "document_name" : null } ] }, "total" : 10 }'
```

---

## IN-I-2060 - OMA file dispatcher
- ticket:
	- s3 event listener: https://warbyparker.atlassian.net/browse/OTCM-100904
	- integration (transmit .oma to LMS ftp/queue): https://warbyparker.atlassian.net/browse/OTCM-100905
- S3 files
	- https://us-east-1.console.aws.amazon.com/s3/buckets/transfer-stage-data?region=us-east-1&prefix=vendors/hoya/In/compensated_rx/
	- https://us-east-1.console.aws.amazon.com/s3/buckets/transfer-stage-data?region=us-east-1&prefix=vendors/versant/In/compensated_rx/
- docs:
	- FSD: 
- classes:
	- WpInI2060OMAFileDispatcher

---

## SNS Adapter
- ticket:
	- https://warbyparker.atlassian.net/browse/OTCM-102781
- docs:
	- architecture: https://warbyparker.atlassian.net/wiki/spaces/Argon/pages/9663217730/Tech+Plan+OMG+-+Order+Fulfillment#Proposed-Architecture


---
## MFG-I-3021 - material issue

- ticket
	- timezone: https://warbyparker.atlassian.net/browse/OTCM-105191
	- oic integration: https://warbyparker.atlassian.net/browse/OTCM-94226
	- new integration: https://warbyparker.atlassian.net/browse/OTCM-87918
	- https://warbyparker.atlassian.net/issues/?jql=textfields%20~%20%22MFG-I-3021%22
- 4 days for main integration
	- [20260120: QA testing](day/day-20260120.md)
	- [20260119: PR API test](day/day-20260119.md)
	- [20260118: PR main monocle integration](day/day-20260118.md)
	- [20260115: start ticket](day/day-20260115.md)
- 4 days for OIC and skeleton
	- [20260114: PRs: OIC integration + Basic API skeleton](day/day-20260114.md)
	- [20260109: start ticket OIC integration](day/day-20260109.md)
- payloads: https://us-east-1.console.aws.amazon.com/s3/buckets/transfer-stage-data?region=us-east-1&pref[…]ors/Manhattan/MFG-I-3021/Archive/&showversions=false
	- en Backup se guarda una copia del payload "original", haya finalizado o no con errores
	- en Archive se guarda el resultado del API si es exitoso
	- en Error se guarda el resultado del API si es fallido
- original tickets: 
	- https://warbyparker.atlassian.net/issues?jql=textfields%20~%20%22MFG-I-3021%22%20AND%20reporter%20!%3D%20633e0a9afedc6169aed9dc30
	- https://github.com/WarbyParker/monocle_integrations/pull/1600
- screens
	- shared by Josué indicating that MFG-I-3021 finished successfully
	- ![](assets/Pasted%20image%2020260317150152.png)
