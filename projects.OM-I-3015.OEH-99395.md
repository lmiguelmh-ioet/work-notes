# OEH-99395 — OM-I-3015: retry transient EasyPost failures creating return trackers

- **Ticket**: https://warbyparker.atlassian.net/browse/OEH-99395
- **RICE**: OM-I-3015
- **Repos**: monocle_integrations
- **Status** (as of 2026-12-17): Resolved — fix merged and live in prod as v1.0.60; file frozen
- **Plan**: [projects.OM-I-3015.OEH-99395.plan](projects.OM-I-3015.OEH-99395.plan.md) (verbatim archive of the review triage plan)

## Outcome

- The prod incident self-healed by hand on 2026-12-17: order TS3ZZWG24Q's return tracker row went from terminal VENDOR_UNCERTAIN back to CREATED (trk_735e59a2…) after a row repair plus a FIFO re-drive.
- The follow-up PR makes that class self-heal on its own: a transient create failure (any 5xx, 408/425/429, timeout) retries up to 3 attempts with jittered backoff inside a 60-second budget.
- An unparseable 200 body (null, or a failed required-field parse) now records at once instead of burning the retry budget on a local failure.
- The fix shipped to prod on 2026-12-17: #3109 merged (065071a46), tagged v1.0.60, deployed 22:37 UTC after a green stage E2E, and the ticket moved to Resolved with closing comment 1003544.

## What shipped

- [monocle_integrations#3109](https://github.com/WarbyParker/monocle_integrations/pull/3109) — MERGED 2026-12-17 (065071a46). Retry loop with full-jitter backoff, 10-second EasyPost request timeout, non-transient classification of unparseable 200s. Commits: 075f6014e (retry), 2329467bb (bounds tightened after author review), 9ce3dac80 (comment and docstring drops), cbb62c731 (first human review round).
- Prod deploy 2026-12-17: tag v1.0.60; CD pipeline green through terraform-apply-prod plus both prod health checks (22:37 UTC); prod events Lambda LastModified 22:37:14 UTC.
- Prod repair 2026-12-17 (no PR): row restored to REGISTERED, the seven-field message re-driven to the tracking-reference FIFO, tracker recreated by the worker.

## Decisions

### Functional clarifications (Q&A)

None — incident follow-up with no functional open questions.

### Design decisions (ours)

1. Retry any 5xx, not only 503: 5xx is the server-side transient class, the incident was a 503, and vendor dedup makes a repeat safe (Luis confirmed in review, 2026-12-17).
2. Every attempt sends the identical body; EasyPost's documented 3-month dedup on tracking_code + carrier + is_return returns the original tracker, so a repeat never bills twice. The vendor doc is linked in the PR description (PR review, 2026-12-17).
3. Bounds are 3 attempts, 10s timeout, 1s/10s backoff, 60s budget: worst case ~33s against the 240s events Lambda timeout. Luis tightened the initial 4 / 20s / 2s / 120s values after opening (2026-12-17).
4. The events Lambda receives one message per invocation on the main queue: Terraform pins batch_size = 1 for tracking_reference_sync (verified in infrastructure/us-east-1/main.tf, 2026-12-17).
5. A 200 the tracker factory cannot parse raises with http_status = 200 (non-transient): the vendor answered, so the failure is local (panel finding 20261217T1457_1, implemented 2026-12-17).
6. A REJECTED vendor outcome vetoes even a transient-looking status and records FAILED; pinned by test rows although no adapter sets REJECTED today (panel finding _2, implemented 2026-12-17).

## Evidence

- Repair evidence comment on OEH-99395 (2026-12-17): row CREATED with trk_735e59a2…, webhook healthy; text at tickets/OEH-99395/evidence_comment.md.
- Pre-push gates 2026-12-17, re-run before each of the three pushes: full unit suite at 100.00% coverage (10,656 passed); scoped event suite _wp_om_i_3015_process_tracking_reference_test.py 12/12 against the local stack.
- Review: two light panels (5 seats each) plus blind triage seats; verdicts and dispositions in the triage plan (Artifacts).
- Human review round 2026-12-17 (miguel-munoz-wp): 9 threads, 6 fixed in cbb62c731, 3 answered with rationale. Replies posted, threads left for the reviewer to resolve. Drafts at monocle_integrations `tmp/oeh-99395-wt/tmp/pr_comment_replies.yaml` (not committed).
- Stage E2E 2026-12-17 (pre-prod gate): a synthetic OMG return sent to the stage tracking-reference FIFO reached CREATED with the fake-EasyPost deterministic tracker id trk_6792c3f5…; full chain in the stage events log in one invocation (~0.7s, no retries).
- Prod deploy verification 2026-12-17: pipeline all green; ~45 OMG returns in the 6h around the deploy all CREATED; no EasyPost errors. The only ERROR noise in the log group (Manhattan LMS callbacks, PIM frame KeyError) predates the deploy. The retry branch had not fired as of 22:48 UTC — no transient EasyPost failure since the deploy.
- Closing comment on OEH-99395 (2026-12-17, comment id 1003544): text at tickets/OEH-99395/closing_comment.md.

## Test data

- Colocated unit tests only: processor status matrix, backoff bounds, budget stop with sleep clip, both parse shapes, REJECTED veto rows.

## Open items

- Pre-existing, flagged in review (unchanged by this ticket): the tracking_reference_sync DLQ event mapping sets no batch_size (AWS default 10), so a DLQ redrive burst could exceed the 240-second timeout even with the new bounds.
- Prod observation at close: the retry branch has not fired since the deploy (no transient EasyPost failure yet); a background log watch ran at close time.

## Artifacts

- Triage plan (audit trail): monocle_integrations `tmp/oeh99395_review/triage_plan.yaml` (not committed).
- Repair runbook: `~/.cursor/skills/repair-omg-return-tracker/SKILL.md` (updated 2026-12-17: the re-drive goes directly to the FIFO; credentials map per operation).
