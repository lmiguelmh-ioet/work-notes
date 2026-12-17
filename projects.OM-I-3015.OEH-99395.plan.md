# Triage plan — OEH-99395 retry PR (pre-opening, fix mode, light depth)
# Generated 2026-12-17 from panel round 1 (5 seats) + triage round 1 (2 blind seats).
# RESOLVED by user 2026-12-17 (id + letter): 10A, 2A, 3C, 4A, 6C, 7A, 8A, 9C.
# Executed the same day; fast gates green (126 scoped unit tests, black/isort/flake8/mypy).
# Acceptance records: _3 (dead cap kept: trigger=unreachable, cosmetic, silent — harmless),
# _6 (utc_now sequence mock: accepted standalone; its lambda still landed as _4's required
# companion), _9 (description disclosure gaps: trigger=every-run, internal/cosmetic, silent —
# accepted).
# _4 note: the clip breaks the budget-stop test's positional mock, so _6's lambda was applied
# as _4's mechanical companion (the _6 acceptance stands for the brittleness nit itself).
# _10 note: financial/data risk retired by implementation (doc link in the PR description),
# so no follow-up ticket was drafted. The planned ticket comment with the same link was
# dropped by the user 2026-12-17 as not needed; the PR description link stands.
# Round 2 (2026-12-17, user-ordered re-review of the final diff): 5 seats — SHIP,
# SHIP-WITH-NITS, COVERS, COVERS, DOCUMENTED; 0 BLOCKER / 0 SHOULD-FIX, 4 NITs
# (20261217T1507_1.._4). Triage by 2 blind seats: _1/_2 unanimous implement (applied,
# fast gates green), _4 unanimous accept, _3 gray -> user.

findings:
  - id: 20261217T1457_1
    label: Raised 200 parse failures classified transient (retried up to 4x)
    disposition: implement
    reason: >-
      Both seats verified: a 200 whose dict body fails the required created_at parse
      (or a non-dict body) raises out of EasyPostTrackerFactory.build, is wrapped with
      no http_status -> None -> transient -> 4 attempts; main recorded after 1.
      Deterministic local failure in the mechanism this diff exists to fix.
    fix: >-
      Adapter: catch (ValueError, AttributeError, TypeError) around the build call and
      raise CreateTrackerActionError("EasyPost tracker response could not be parsed:
      {error}", http_status=200) from error; never widen to Exception. Add a unit test
      with a dict body missing created_at asserting exc.value.http_status == 200.
    votes: { implement-now: implement, only-if-necessary: implement }
    risk:
      trigger: data-dependent (200 + dict body missing/invalid created_at, or non-dict JSON)
      consequence: operational (3 extra deduped POSTs + up to ~14s sleeps, same terminal recording)
      detection: loud (transient-retry warnings + terminal raise feed the ticket net)
      reversibility: reversible
      fix-risk: >-
        The new except can mask a genuine factory programming bug and mislabel it "200";
        mitigated by keeping the family narrow (ValueError, AttributeError, TypeError).
    notes: >-
      Waste is ~14s of sleeps + 3 fast POSTs (the vendor answered 200; no attempt burns
      the 20s timeout) — settles the 14s vs ~90s divergence in code_1's favor.

  - id: 20261217T1457_2
    label: REJECTED-over-transient precedence has no failing mutant
    disposition: implement # user resolved gray -> A (implement now)
    reason: >-
      Guard exists and is correct, but the only REJECTED test pairs it with status 400
      (independently non-transient); deleting the guard keeps the suite green. No adapter
      sets REJECTED today, so the mutant is harmless now.
    fix: >-
      Extend test__retry_attempts_follow_the_http_status with a vendor_outcome column
      (default UNCERTAIN); add (REJECTED, 503, 1) and (REJECTED, 429, 1) rows asserting
      mark_creation_failed.assert_awaited_once() and no_sleep.assert_not_awaited().
      Test-only, ~10 lines.
    votes: { implement-now: implement, only-if-necessary: skip }
    risk:
      trigger: unreachable today; data-dependent the day an adapter sets REJECTED + transient status
      consequence: operational (a proven rejection retried 4x before the same FAILED recording)
      detection: silent in the suite (no failing mutant); loud in production
      reversibility: reversible
      fix-risk: none (test-only rows; REJECTED rows record FAILED, not VENDOR_UNCERTAIN)
    need-rule: deferrable (operational — the ticket net catches it)
    recommendation: B) Defer -> follow-up ticket

  - id: 20261217T1457_3
    label: 30s backoff cap dead at shipped constants; tests pin unreachable bounds
    disposition: accepted # user resolved gray -> C (accept risk, recorded)
    reason: >-
      The loop sleeps only attempts 1-3 (bounds 2/4/8); bound(4)=16 is never computed and
      is < 30 anyway. The cap cannot bind under any shipped configuration; the test pins
      dead arithmetic (bound(5)==30, bound(10)==30).
    fix: >-
      implement-now: delete the cap (bound = base * 2**(attempt-1)) and drop the cap
      assertions. only-if-necessary: skip — dead-but-harmless; and deletion itself is the
      regression vector for a future attempts bump (a one-line comment avoids that).
    votes: { implement-now: implement, only-if-necessary: skip }
    risk:
      trigger: unreachable (cannot bind while _VENDOR_CREATE_ATTEMPTS <= 4)
      consequence: cosmetic (dead constant + test pinning unreachable inputs)
      detection: silent
      reversibility: reversible
      fix-risk: >-
        Deleting removes the guard for a future _VENDOR_CREATE_ATTEMPTS bump past 5,
        which would then get unbounded exponential sleeps; keeping with a comment clause
        ("binds only if _VENDOR_CREATE_ATTEMPTS is raised") has zero risk.
    need-rule: acceptable (cosmetic)
    recommendation: C) Accept risk -> recorded

  - id: 20261217T1457_4
    label: Wall-clock budget checked after the backoff sleep, not before
    disposition: implement # user resolved gray -> A (implement now)
    reason: >-
      The deadline check runs at loop top after the previous iteration's sleep; the loop
      can nap up to 8s and then give up without making the attempt it slept for.
      Orchestrator-reconciled fact (the seats' trigger values diverged): with shipped
      constants the worst pre-sleep timeline is 4x20s + 14s = 94s < 120s budget, so no
      real failure can land within a sleep of the deadline — the scenario is unreachable
      today and becomes data-dependent only if attempts are raised (5 attempts ~= 126s).
    fix: >-
      delay = min(_vendor_retry_delay_seconds(attempt),
      max(0.0, (deadline - utc_now()).total_seconds())). RIPPLE (implement-now): the clip
      adds one utc_now() call per retried attempt and breaks the budget-stop test's
      positional mock unless 20261217T1457_6's await_count lambda lands with it —
      one commit, not two.
    votes: { implement-now: implement, only-if-necessary: skip }
    risk:
      trigger: unreachable with shipped constants; data-dependent if attempts raised
      consequence: operational (up to ~8s dead sleep, then the normal recording)
      detection: loud
      reversibility: reversible
      fix-risk: breaks the budget-stop test's positional utc_now mock unless _6 lands with it
    need-rule: deferrable (operational; trigger unreachable today)
    recommendation: B) Defer -> follow-up ticket (bundle with _6 if taken)

  - id: 20261217T1457_5
    label: 425 Too Early exceeds the literal "5xx/timeout" follow-up scope
    disposition: skip
    reason: >-
      Both seats: retrying 425 is dedup-safe (byte-identical body), disclosed in the
      description, and EasyPost is unlikely to emit it; dropping it only loses resilience.
    votes: { implement-now: skip, only-if-necessary: skip }
    risk:
      trigger: unreachable in practice (HTTP/2 early-data status)
      consequence: cosmetic (scope-wording mismatch only)
      detection: silent
      reversibility: reversible
    notes: >-
      implement-now correction: requirements_1's "dedup observed live during the repair"
      is inaccurate — the repair's re-drive was acknowledged without a second EasyPost
      call, so vendor dedup was never exercised live. See 20261217T1457_10.

  - id: 20261217T1457_6
    label: Budget-stop test pins the utc_now call sequence, not budget semantics
    disposition: accepted # user resolved gray -> C; lambda still applied as _4's companion
    reason: >-
      The 4-value positional side_effect only works because exactly three utc_now() calls
      precede the first deadline check; an added/removed upstream timestamp breaks it.
      The meaningful property (1 vendor call, 1 record) IS pinned.
    fix: >-
      side_effect=lambda: started if ports.tracker.await_count == 0 else overspent —
      same assertions, no call-count coupling. Lands free with _4's clip if _4 is taken.
    votes: { implement-now: implement, only-if-necessary: skip }
    risk:
      trigger: data-dependent (a refactor adding/removing an upstream utc_now call)
      consequence: internal (implement-now) vs cosmetic (only-if-necessary) — spurious
        test failure (StopIteration / wrong-slot overspend) on an unrelated refactor
      detection: loud (fails in CI immediately, but misdirects debugging)
      reversibility: reversible
      fix-risk: none (test-only; absorbs _4's extra utc_now call)
    need-rule: acceptable (internal or cosmetic — the seats' class dispute does not change the rule output)
    recommendation: C) Accept risk -> recorded

  - id: 20261217T1457_7
    label: Stale adapter test name misdescribes system behavior; mock raises raw asyncio.TimeoutError
    disposition: implement # user resolved gray -> A (implement now)
    reason: >-
      "does_not_repeat_a_return_create_on_a_timeout" is true of the adapter but states
      the opposite of the new system behavior (domain loop retries a timeout 4x). The
      mock's raw asyncio.TimeoutError takes the generic except, not the production
      HttpClientTimeoutError path; both converge on http_status=None so the pin holds.
      Not rulebook-covered (the written test-naming rule targets names missing the
      asserted error; this name matches its assertion).
    fix: >-
      Rename to ..._does_not_self_retry_a_return_create_on_a_timeout; switch the side
      effect to HttpClientTimeoutError("timed out"). Same assertions, zero behavior change.
    votes: { implement-now: implement, only-if-necessary: skip }
    risk:
      trigger: every-run (implement-now, documentation hazard) vs unreachable (only-if-necessary, test-only)
      consequence: internal (implement-now: a reader "fixes" the domain loop) vs cosmetic (only-if-necessary)
      detection: silent
      reversibility: reversible
      fix-risk: none
    need-rule: acceptable (internal or cosmetic)
    recommendation: C) Accept risk -> recorded

  - id: 20261217T1457_8
    label: Overclaiming / backwards-readable comments
    disposition: implement # user resolved gray -> A (implement now)
    reason: >-
      (a) "any other 4xx is a proven rejection" leans on a REJECTED->FAILED path no
      adapter can reach (every 4xx records VENDOR_UNCERTAIN). (b) The carrier-less-retry
      comment argues backwards from the mechanism instead of stating the rule. Both
      verified accurate-but-misleading; not rulebook-covered.
    fix: >-
      (a) reword to "any other 4xx means repeating the same request cannot succeed".
      (b) state the rule: a return is never carrier-less-retried because the retry body
      differs from the first (no carrier, no return option), so EasyPost would not
      deduplicate a repeat.
    votes: { implement-now: implement, only-if-necessary: skip }
    risk:
      trigger: every-run (documentation hazard) vs unreachable (comment-only)
      consequence: internal vs cosmetic — mislearned model (4xx -> FAILED never happens)
      detection: silent
      reversibility: reversible
      fix-risk: none (comment text only)
    need-rule: acceptable (internal or cosmetic)
    recommendation: C) Accept risk -> recorded

  - id: 20261217T1457_9
    label: PR description disclosure gaps (log line rename; readers unwired; outbound path unchanged)
    disposition: accepted # user resolved gray -> C (accept risk, recorded)
    reason: >-
      Three verified one-sentence additions: (i) the retry warning was reworded
      ("EasyPost rate limited ... attempt=N/3" -> "... transient error; retrying in Ds
      attempt=N/4 http_status=..."); no alert/dashboard keys on the old text, impact
      confined to ad-hoc log greps. (ii) Both tracker readers share the client but have
      no production caller — "covers every caller" is literally true but describes no
      live read. (iii) The outbound OM-I-3015 path is deliberately unchanged (its rows
      stay ENQUEUED, so a one-off 503 already self-heals via SQS redelivery).
    fix: >-
      Add the three sentences/clauses to tmp/pr_description.md before opening (user
      reviews the file as usual).
    votes: { implement-now: implement, only-if-necessary: skip }
    risk:
      trigger: every-run (both seats)
      consequence: internal (implement-now) vs cosmetic (only-if-necessary)
      detection: silent
      reversibility: reversible
      fix-risk: none (description text only)
    need-rule: acceptable (internal or cosmetic)
    recommendation: C) Accept risk -> recorded

  - id: 20261217T1457_10
    label: Load-bearing EasyPost dedup claim is unpinnable; ticket links no vendor-doc evidence
    disposition: implement # user resolved gray -> A; description link added; ticket comment dropped by user 2026-12-17
    reason: >-
      The retry design leans on "EasyPost returns the original tracker for an identical
      create within three months" (loop docstring). No test can pin vendor behavior;
      implement-now verified the ticket carries exactly one comment (the repair
      narrative) with no vendor-doc link, and that the repair did NOT exercise vendor
      dedup live (the re-drive was acknowledged without a second EasyPost call).
    fix: >-
      Add the EasyPost tracker-deduplication documentation URL to the PR description
      next to the dedup claim; post the same link as a ticket comment for the record.
      No code change.
    votes: { implement-now: implement, only-if-necessary: follow-up }
    risk:
      trigger: data-dependent (the premise is exercised on every retried attempt)
      consequence: financial/data IF the premise were wrong (each retry could create and
        bill a duplicate tracker); mitigated by the identical-body pin and vendor docs
      detection: silent in our error path (duplicates surface only in vendor billing)
      reversibility: one-way if the premise were wrong (vendor charges would not auto-reverse)
      fix-risk: none (documentation linkage only)
    need-rule: NEED, always (silent + one-way + financial/data => NEED regardless of trigger)
    recommendation: A) Implement now

  - id: 20261217T1507_1
    label: Parse tests pin only the message prefix, not the chained parse reason
    disposition: implement # unanimous triage; applied 2026-12-17
    reason: >-
      A mutant dropping the ": {error}" detail and the "from error" chain stays green;
      the reason is the diagnostic a prod investigator needs in tracker_error.
      Sibling tests already pin __cause__.
    fix: >-
      Raise-shape test: match extended to the factory's "missing or invalid datetime"
      reason; added assert isinstance(exc_info.value.__cause__, ValueError).
      Null-shape test unchanged (its message carries no reason).
    votes: { implement-now: implement, only-if-necessary: implement }

  - id: 20261217T1507_2
    label: Test name "a proven rejection" collides with REJECTED vocabulary
    disposition: implement # unanimous triage; applied 2026-12-17
    reason: >-
      The test exercises UNCERTAIN -> VENDOR_UNCERTAIN while _record_vendor_failure's
      docstring and the status-matrix rows reserve "proven rejection" for
      REJECTED -> FAILED.
    fix: renamed to test__a_non_transient_status_is_not_retried.
    votes: { implement-now: implement, only-if-necessary: implement }

  - id: 20261217T1507_3
    label: Description timeout bullet does not name the legacy outbound path
    disposition: implement # user resolved gray -> A (legacy-path clause added 2026-12-17)
    reason: >-
      "the create action" literally covers the legacy outbound OM-I-3015 caller
      (_process_tracking_reference.py), but one clause naming it prevents a misread:
      its hung-create behavior also changes (20s failure + redrive vs up to 210s).
    votes: { implement-now: implement, only-if-necessary: skip }

  - id: 20261217T1507_4
    label: New parse handler drops the adapter's old ERROR log for that shape
    disposition: accepted # unanimous triage skip
    reason: >-
      Signal preserved end to end (raw response at INFO before build; processor logs
      the failure at ERROR with the chained cause); the null-body shape never had the
      line even on main, so unifying both shapes is the point of the fix; re-adding
      it would double-log one failure at ERROR.
    votes: { implement-now: skip, only-if-necessary: skip }
