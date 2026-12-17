# OTCM-162010 — monocle-mcp: pod affinity and session sharing between pods

- **Ticket**: https://warbyparker.atlassian.net/browse/OTCM-162010
- **RICE**: — (no RICE; OIC track of the MCP epic OTCM-158710)
- **Repos**: monocle-mcp
- **Status** (as of 2026-12-17): **Done** (QA moved the ticket 2026-12-17, code merged and evidence posted). Stage runs **vstage17** (`5c55180`, the pre-squash build of the merged content). Scope change posted on the ticket (comment 1003344): session sharing between pods replaced the affinity-only design, tested as SC-AC1–7.
- **Plan**: [projects.OTCM-162010.plan.md](projects.OTCM-162010.plan.md) (the 8-PR split plan, abandoned when the whole stack merged directly — archived verbatim). The ticket draft that originated the work is `tickets/OTCM-158442/ticket_draft_pod_affinity.md`.

## Outcome

- vstage7 (2026-12-11) pinned each caller's IP to one pod with an Istio consistent hash on `CF-Connecting-IP`, fixing the intermittent login and burst failures.
- The design then pivoted: vstage17 (2026-12-17) lets any pod serve any login — pods locate, adopt, and invalidate Oracle sessions between themselves over STRICT mTLS on an own-SA-only internal API.
- Verified on stage twice (2026-12-11 affinity, 2026-12-17 sharing). Scope-change comment and both Run Evidence comments posted on the ticket.

## What shipped

- PR [#53](https://github.com/WarbyParker/monocle-mcp/pull/53) — pod affinity: `trafficPolicy.loadBalancer.consistentHash.httpHeaderName: CF-Connecting-IP` on the canary call — MERGED; deployed as **vstage7** (tag on `f5a1ea9`) 2026-12-11.
- PR [#55](https://github.com/WarbyParker/monocle-mcp/pull/55) — mesh plumbing: peers DestinationRule (ISTIO_MUTUAL), headless Service `:8001`, AuthorizationPolicies, STRICT mTLS — MERGED 2026-12-17 (`47e1e14`).
- PR [#67](https://github.com/WarbyParker/monocle-mcp/pull/67) — session-sharing app: internal `/internal/sessions/*` server, peers client, session adoption, re-login invalidation broadcast, audit lines, `peers.enabled` kill switch — MERGED 2026-12-17 (`2fc778e`; conflict with #72 resolved as config-test union + mesh.tf `/locate` path, merge commit `85088f3`).
- PR [#75](https://github.com/WarbyParker/monocle-mcp/pull/75) — docs: AGENTS.md Session sharing section, guide's Oracle sign-in section — MERGED 2026-12-17 (`7ec038b`).
- **vstage17 deployed 2026-12-17 02:46Z** (tag on `5c55180`, the #67 branch tip over #55) — the evidence build; squashed main carries the same content, not yet re-tagged.
- Split slices #77/#78/#79 — CLOSED 2026-12-17 as superseded when the whole stack merged directly (8-PR split abandoned).

## Decisions

### Functional clarifications (Q&A)

1. Original scope: Istio consistent hashing on `CF-Connecting-IP`, from the 2026-12-10 ticket draft. Chosen over an encrypted login state (fixes login only, adds the app's first shared secret) and over a durable shared store (re-opens the memory-only session decision and the no-AWS charter). Passed a two-seat adversarial review.
2. Scope change to pod-to-pod session sharing (SC-AC1–7): documented and posted on the ticket as comment 1003344 (Luis, 2026-12-17). The consistent hash stays as the first line; sharing removes the re-login when a caller changes pods.

### Design decisions (ours)

1. Sharing is per-region by design (cluster-local DNS discovery of peers); a region failover means one new login.
2. The internal session API is reachable only from the app's own service account with STRICT mTLS; plaintext is refused at the mesh (`Connection reset by peer`). Verified with probe pods on stage.
3. `oic_auth_status` locates a peer session read-only (no adoption); only a tool call that needs the session adopts a copy.
4. Re-login broadcasts invalidation so peer copies retire promptly (~1 ms measured).
5. Kill switch: `peers.enabled: false` builds no peers client, no internal server and no broadcast.
6. The approved 8-PR split of #67 was abandoned 2026-12-17: the user chose to merge the whole stack (`gh stack merge` atomic squash) so the ticket could move to Review (user, chat, 2026-12-17).
7. Stack-merge mechanics: resolved the #67↔#72 conflict locally (config-test section union; mesh.tf kept the `/internal/sessions/locate` path), pushed merge commit `85088f3`, got a fresh code-owner approval, then `gh stack merge 67 --yes --squash`.

## Evidence

- Stage QA 2026-12-11 (vstage7): 3/3 first-attempt logins; 18/18 burst calls returned data across the three OIC tools; consistent hash verified on both DestinationRules in both regions. Run Evidence comment [1003456](https://warbyparker.atlassian.net/browse/OTCM-162010?focusedCommentId=1003456) with `S2_live_pod_affinity_burst.log`.
- Stage QA 2026-12-17 (vstage17, window 02:50–02:56Z, audit re-capture 11:59–12:01Z): non-holder pod adopted and served (SC-AC1); public 403, foreign-SA 403, plaintext reset (SC-AC2); mesh config in both regions (SC-AC3); re-login invalidation ~1 ms (SC-AC4); read-only locate (SC-AC5); smoke all-pass plus kill switch (SC-AC6); docs shipped (SC-AC7). Run Evidence comment [1003457](https://warbyparker.atlassian.net/browse/OTCM-162010?focusedCommentId=1003457) with 3 attachments.
- Original-AC4 refusal count 2026-12-17: zero refusals of all three kinds across all live pods, but only a ~80-minute retained window (kubectl rotation) vs the AC's week — declared boundary. SRE follow-up: ship stdout to New Relic.
- Scope-change comment [1003344](https://warbyparker.atlassian.net/browse/OTCM-162010?focusedCommentId=1003344).

## Test data

- Caller identity `ext.lmamani@warbyparker.com`; OIC instance oictest2. Evidence pods `qftrm` / `zjpdx` / `28pjz` (us-east-1). Harnesses and logs: `tickets/OTCM-162010/qa/`.

## Open items

- Decide whether to tag a new vstageN off merged main (stage runs vstage17, the pre-squash build of the same content).
- SRE follow-up (no ticket yet): ship or retain monocle-mcp container stdout — rotation erases evidence windows (~75 minutes at healthcheck rate).
- Prod rollout belongs to the OTCM-158708 track.

## Artifacts

- Origin ticket draft: `tickets/OTCM-158442/ticket_draft_pod_affinity.md`.
- Comment drafts (posted): `monocle-mcp/tmp/otcm162010_scope_change_comment.md`, `monocle-mcp/tmp/otcm162010_qa_evidence_comment.md`.
- Abandoned split plan: [projects.OTCM-162010.plan.md](projects.OTCM-162010.plan.md) (frozen copy; working copy at `monocle-mcp/tmp/otcm162010_split_plan.md`).
- QA harnesses and logs: `tickets/OTCM-162010/qa/`.
- Related note: [projects.OTCM-158442](projects.OTCM-158442.md).
