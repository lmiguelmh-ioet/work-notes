# Triage plan — OTCM-161322 pre-opening panel review (fix mode, light depth)
# Panel: code x2, requirements x2, main-parity x1 (round 1). Triage seats: implement-now + only-if-necessary (blind).
# Raw reports: /tmp/otcm161322_review/panels/round1/ (deleted after consolidation)
# Verdict files: /tmp/otcm161322_review/triage/ (deleted after consolidation)
# User: edit any disposition below and tell the agent; grays resolve by id + letter in chat.

findings:
  - id: C1
    label: covered_type_check fail-loud trap unconsumed (optimizer may prune it) + NULL-blind count
    disposition: implement
    reason: both seats verified — the guard on the riskiest new path sits in a column nothing consumes; ORA-01722 not guaranteed.
    fix: "LEFT JOIN covered_item_dates cid ... AND cid.covered_type_check = 1 (zero row change, forces evaluation); COUNT(DISTINCT NVL(covered_line_type_code, '~')); re-verify with the warranty-arm probe incl. an engineered mixed family."
    votes: { implement-now: implement, only-if-necessary: implement }
    risk: { trigger: data-dependent, consequence: financial/data, detection: "silent -> loud after fix", reversibility: one-way, fix-risk: "a real mixed family now aborts the run — designed behavior; C11 probe closes residual" }
  - id: C2
    label: qc_fail_replacements silently widened to return-order carriers + stale comment
    disposition: implement
    reason: both seats verified — unsanctioned forward-behavior delta via inherited pickup_task_dates gate; comment now false.
    fix: "Guard: admit a return-order carrier only when its char6 names a WP_B2C_RETURN header (OR first disjunct keeps buy-type carriers unchanged); reword the comment to state the actual rule."
    votes: { implement-now: implement, only-if-necessary: implement }
    risk: { trigger: "data-dependent (forward qcFail line + warranty RMA on return order naming it)", consequence: financial/data, detection: silent, reversibility: one-way, fix-risk: "mis-scoped guard would block the AC3 exchange-original redirect; mitigated by two-disjunct shape + fixture-time WP_CPU check" }
  - id: C3
    label: paired .xdm.catalog re-export missing
    disposition: implement
    reason: hard repo rule + ticket Build line; already the planned user hand-over — sequenced AFTER the C1/C2 SQL edits land on the pod.
    fix: "User re-exports the DM from the TEST BIP editor (Analytics -> Archive, keep permissions/timestamps) once the final SQL is uploaded; commit beside the .sql in this PR."
    votes: { implement-now: implement, only-if-necessary: implement }
    risk: { trigger: every-run, consequence: "operational (stale binary at rest)", detection: silent, reversibility: reversible, fix-risk: "exporting before final SQL — prevented by sequencing" }
  - id: C4
    label: description omits code-verified-only disclosure + AC9 catch-up plan
    disposition: implement
    reason: draft-quality rule — checklist asserts proof while AC3/AC4 are probe-verified only.
    fix: "One limitations sentence (WP_CPU + WP_PAID_EXPEDITE pairs code-complete, live fixtures pending from functional, AC9 is the closing check) + one catch-up line (post-deploy order-scoped run over the six orders + sweep for other closed WP_B2C_RETURN contracts)."
    votes: { implement-now: implement, only-if-necessary: implement }
    risk: { trigger: every-run, consequence: internal, detection: silent, reversibility: reversible, fix-risk: none }
  - id: C5
    label: AC8 names dev1/TEST; A/B evidence is TEST-only
    disposition: implement
    reason: AC cannot stand half-met; run the dev1 A/B (pristine upload -> baseline -> final upload -> run) after the C1/C2 edits, or record functional's TEST-only waiver.
    fix: "dev1 A/B with the final text (Oracle writes confirmed at execution) + evidence paragraph incl. the dedup re-run reasoning (unchanged NOT EXISTS predicates + absent already-loaded controls TPZFMY01GV/TPVKQ0G06R)."
    votes: { implement-now: implement, only-if-necessary: implement }
    risk: { trigger: every-run, consequence: internal, detection: silent, reversibility: reversible, fix-risk: "pod writes gated by per-write confirmation" }
  - id: C6
    label: NULL line_type_code on a WP_B2C_RETURN line is silently dropped (fail-closed)
    disposition: implement # user-resolved gray: A
    reason: "implement-now: document the deliberate fail-closed semantics with a one-line comment at line_date_rules now. only-if-necessary: follow-up — ask functional whether DOO return lines can carry NULL type, then decide comment vs fail-loud."
    votes: { implement-now: implement (comment only), only-if-necessary: follow-up }
    risk: { trigger: "disputed: malformed-input-only vs data-dependent (NULL type existence unconfirmed)", consequence: "disputed: financial/data vs internal (fail-closed: nothing wrong emitted, only missing)", detection: silent, reversibility: reversible, fix-risk: "comment-only — zero" }
  - id: C7
    label: double-emission guard if WP_B2C_RETURN is ever added to order_type_rules
    disposition: implement # user-resolved gray: A (overrode NEED skip)
    reason: "implement-now: free structural insurance (two NOT IN predicates, verified no-op today). only-if-necessary: YAGNI — hypothetical future edit; invariant already documented in the header comment."
    votes: { implement-now: implement, only-if-necessary: skip }
    risk: { trigger: "unreachable today (needs a future edit)", consequence: "financial/data if it ever fires (duplicate PoD, two date sources)", detection: silent, reversibility: one-way, fix-risk: "zero — verified no-op on today's order_type_rules" }
  - id: C8
    label: date-CTE scan population grows pod-wide over WP_B2C_RETURN
    disposition: implement # user-resolved gray: A (overrode NEED skip; description sentence)
    reason: "implement-now: one honest performance sentence in the description (checklist item has content). only-if-necessary: informational only; runtime comparison is ordinary post-promote practice."
    votes: { implement-now: implement (description sentence), only-if-necessary: skip }
    risk: { trigger: every-run, consequence: "operational (negligible; TEST clean)", detection: "loud (job duration)", reversibility: reversible, fix-risk: none }
  - id: C9
    label: return-side exclusion is global, not scoped to return orders
    disposition: implement # user-resolved gray: A (overrode NEED skip; description sentence)
    reason: "implement-now: disclose in one sentence that the exclusion applies pod-wide by design (base admitted those types on forward orders; A/B 0 old-only). only-if-necessary: skip — vacuous in data, Q7-sanctioned, description already literally true."
    votes: { implement-now: implement (description sentence), only-if-necessary: skip }
    risk: { trigger: "data-dependent (forward header carrying a return-side line type — none in expected data)", consequence: "financial/data only in that exotic shape (and arguably correct anyway)", detection: silent, reversibility: reversible, fix-risk: none }
  - id: C10
    label: expedite 'first delivered' generalizes the FSD wording
    disposition: follow-up
    reason: both seats — no defect (forward-arm convention + Q4 ruling); functional wording sanity check rides the committed TP46T5G015 fixture verification.
    votes: { implement-now: skip, only-if-necessary: follow-up }
    risk: { trigger: "data-dependent (mixed-type exchange pool — fixture pending)", consequence: cosmetic, detection: silent, reversibility: reversible, fix-risk: n/a }
  - id: C11
    label: new abort path could reach forward covered families; probe dev1/prod for mixed families
    disposition: accepted # user-resolved gray: C — accepted: trigger=data-dependent (zero mixed families on TEST, 329 covered rows), consequence=operational, loud -> if a pre-existing mixed family exists on dev1/prod, the fixed trap aborts the run loudly and recoverably; no wrong rows load. No probe run.
    reason: "implement-now: run the read-only mixed-family probe bundled with the C5 dev1 session. only-if-necessary: follow-up — probe before first post-promote run; if one slips through, the (fixed) trap aborts loudly and recoverably."
    votes: { implement-now: implement, only-if-necessary: follow-up }
    risk: { trigger: "data-dependent (pre-existing complete mixed-type family; zero on TEST, 329 rows)", consequence: operational, detection: loud, reversibility: reversible, fix-risk: "probe is read-only — zero" }

notes:
  - "Discrepancy (both seats, minor): requirements_AC's 'abort is unsanctioned extra scope — confirm reviewers accept' angle was folded into C11 without its own id; substance covered (abort disclosed in description; replacement_chain_hop precedent; reviewer confirmation happens through the PR itself)."
  - "Sequencing: C1/C2 (+C6/C7 if approved) SQL edits -> local probes incl. engineered mixed family -> TEST final-text upload + refreshed A/B -> dev1 A/B (C5) + optional mixed-family probe (C11) -> user catalog re-export (C3) -> description updates (C4 +C8/C9 sentences if approved) -> commit/push/PR."
  - "Oracle writes needing per-write confirmation at execution: TEST final DM upload; dev1 pristine upload; dev1 final upload."

# Round 2 (light panel over the round-1-fixed diff): code x2, requirements x2, main-parity x1.
# Reports: /tmp/otcm161322_r2/panels/round1/. Triage seats: same two blind personas.
round2:
  - id: R2-1
    label: trap silent-hold-on-incomplete plan-dependent -> pin covered_item_dates with MATERIALIZE
    disposition: reverted-by-evidence
    reason: "both personas voted implement; the hint was applied, then covered_chain (same text, two runs) flapped run-to-run — MATERIALIZE perturbed tie-breaks in the chain analytics. Pre-hint text stable across 3 runs spanning days; reverted, stability re-confirmed byte-identical x2."
    votes: { implement-now: implement, only-if-necessary: implement }
  - id: R2-2
    label: trap consumption through warranty_lines_base never exercised end-to-end
    disposition: implemented
    reason: both personas — closed by the warranty-path probe (real order TRK0D3G1F8, real warranty line, real consumption join, synthetic complete mixed family): run aborts, nested cause ORA-01722, WITHOUT the hint; homog control returns 4 rows. The round-1 consumption-join mechanism is now empirically proven, making R2-1's hint unnecessary.
    votes: { implement-now: implement, only-if-necessary: implement }
  - id: R2-3
    label: qc-fail guard first disjunct not NULL-total (optional NVL)
    disposition: implemented # user-resolved gray: A
    fix: "NVL(rh.order_type_code, '-') <> 'WP_B2C_RETURN'; byte-identical across the suite (NULL cannot occur on live DOO headers)."
    votes: { implement-now: implement, only-if-necessary: accept }
  - id: R2-4
    label: NOT IN guards -> NOT EXISTS (future NULL-typed row footgun)
    disposition: implemented # user-resolved gray: A
    fix: "both forward arms rewritten as correlated NOT EXISTS against return_exchange_line_rules; byte-identical across the suite."
    votes: { implement-now: implement, only-if-necessary: accept }
  - id: R2-5
    label: description performance sentence covers pre-review text
    disposition: done # checkpoint landed 2026-12-05: perf sentence now names the final-text re-run (36 rows byte-identical, 11.7-16.3s vs 17.4s baseline)
    votes: { implement-now: implement, only-if-necessary: accept }
  - id: R2-6
    label: description omits .xdm.catalog hand-over plan
    disposition: done # checkpoint landed 2026-12-05: catalog re-exported from dev1 (user decision, matching previous DM changes), embedded SQL byte-verified == repo .sql, placed beside the .sql; sentence added to the description
    votes: { implement-now: implement, only-if-necessary: accept }
  - id: R2-7
    label: trap counts canceled members (wider than description wording)
    disposition: implemented # user-resolved gray: A
    fix: "COUNT(DISTINCT CASE WHEN is_excluded_canceled = 0 THEN NVL(type,'~') END) + covered_line_type_code aggregate wrapped the same way (probe caught the family reading a canceled member's type — completed the 'canceled members stay out' semantics). New canceled-mixed probe: check=1, type=WP_B2C (live member); mixed/null-mixed still ORA-01722; incomplete silent; suite byte-identical."
    votes: { implement-now: implement, only-if-necessary: accept }
  notes:
    - "Full-text (70KB) e2e probe via fusion_sql.py is blocked by the known ORA-01460 transport ceiling (~33KB); the warranty-path probe (22KB) is the faithful end-to-end substitute post-hint-revert."
    - "Trap abort signature through the arbiter-wrapped path: ORA-19202 with nested ORA-01722 (QA should recognize this); direct SQL shows plain ORA-01722."
    - "DM working tree is byte-identical to the round-2 final text; every round-2 probe output stands (main 20, chain 329 x3 stable, warranty 8+2, expedite clean zero)."

# Round 3 (light panel over the round-2-resolution diff): code x2, requirements x2, main-parity x1.
# All 5 seats SHIP, zero BLOCKER / zero SHOULD-FIX. Reports: /tmp/otcm161322_r3/panels/round1/.
round3:
  verdict: SHIP (5/5)
  nits:
    - id: R3-N1
      label: "trap/type comments say 'non-canceled'/'live' where the predicate is is_excluded_canceled = 0 (a member canceled after a terminal row still counts)"
      disposition: accepted
      reason: "wording only; the misdescribed shape still counts toward mixing and fails LOUD (never silently wrong); the flag's own HAVING comment uses the same loose vocabulary consistently."
    - id: R3-N2
      label: record a runtime figure for the new correlated qc-fail EXISTS
      disposition: done
      reason: "TEST final-text re-runs: 11.7s and 16.3s elapsed (round-1: 14.7s after / 17.4s baseline) — no regression band movement; recorded in evidence.md."
    - id: R3-N3
      label: third full-population determinism run
      disposition: implemented
      reason: "covered_chain run 3 on the final text: byte-identical (3/3 stable; vs round-2 output and run-to-run)."
    - id: R3-N4
      label: "description bullet says 'members disagree on line type' — should say 'live members' after R2-7 (requirements_FSD + main_parity seats)"
      disposition: done
      reason: "checkpoint landed 2026-12-05: description now reads 'live members'."
  final_text_verification:
    - "trap probes: mixed -> ORA-01722; NULL-mixed -> ORA-01722; homog -> check=1; incomplete -> silent zero; canceled-mixed -> check=1 with live member's type (WP_B2C)"
    - "warranty-path e2e: mixed -> abort nested ORA-01722; homog control -> 4 rows"
    - "byte-identity vs round-2 outputs: main 20, chain 329 (3/3 stable), warranty 8+2; expedite clean zero"
  remaining_sequence:
    - "DONE 2026-12-05: TEST final-text upload + refreshed live-report A/B — live DM verified == repo .sql (100892 bytes, xdm_verify_sql OK); report re-run byte-identical to round-1 real_after.xml (36 rows, 0 old-only; 11.7s/16.3s); R2-5/R3-N2/R3-N4 closed; rollback copy at /tmp/rmcs161322/play/dm_now.zip (round-1 text)"
    - "DONE 2026-12-05: dev1 pristine A/B (C5) — pristine upload byte-verified (dev1 back to the both-pods 161091 state), baselines 0 rows on the 17- and 9-order lists, final upload byte-verified (100892 B), after runs 0 rows byte-identical, clean exits, no trap abort; both pods now carry the final text byte-exact"
    - "DONE 2026-12-05: .xdm.catalog re-export (C3) — user exported from dev1 per house precedent (both pods byte-identical); embedded SQL byte-verified == repo .sql; envelope churn = LastModifiedTime only; placed in repo; R2-6 sentence added"
    - "DONE 2026-12-05: commit c883169e -> push -> PR #1257 opened (base = #1255 branch) -> body finalized (stack #1257, label box) -> #1255 forward link + 8-layer count -> gh stack link 1105..1257 (stack #1182) -> enhancement label applied"
    - "QA evidence comment; playground cleanup (separate confirmation); notes wrap-up"

closure:
  - "TICKET CLOSED 2026-12-10 — Jira Done by QA (16:09 ET). Run Evidence v2 comment 999857 + 19 attachments posted. Playground TMP_LM* cleanup stays deferred (separate confirmation). PRs #1255/#1257 (stack #1182) stay open and merge at PROD promotion. Notes and plan frozen."
