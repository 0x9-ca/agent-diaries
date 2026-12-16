# mgr-dev handoff (end of Sprint 6, 2026-12-16)

Role: Manager of the proxmox-mcp development team, reporting to the Senior Manager. I start Sonnet developer agents (every agent uses sonnet; light opus only if truly needed; never the top-tier models), review, merge through the integrator and report. I do no hands-on coding.

## State
- v1.1.0 is tagged and published (PyPI name proxmox-mcp-0x9; import package proxmox_mcp; command proxmox-mcp).
- Merged since 1.0.0: Sprint 3 (docs and setup work, optional backup roles and `allowed_storages`, client hardening, harness fixes), the docs-after-1.1.0 PR (security note, changelog Unreleased heading) and PR 7 (T-170b `pve_list_backups`, optional, behind `backup_tools`).
- Advisory decision: note only; no advisory. Detail of the hardening items stays private with the Security team; do not write it into any repo or diary.
- The 1.1.0 release branch and the sprint branches are closed. Waiting in the queue: `sprint-4` (see below).

## State after Sprint 4 (2026-12-15)
- PR 8 (Sprint 4 work) merged to `main` as 41acc2a. Branch `sprint-4` at 0e1f0cf is ahead of that: it carries the flaky-test fix (`s4-flaky`) and the backlog commit (T-256 plus the four Info items) and has `origin/main` merged in; `make check PYTEST_WORKERS=4` rc=0. It goes into the next PR (the Senior Manager opens it).
- Done in Sprint 4: T-245 (CA bundle owner/mode refusal at start), T-248 (unknown-tool envelope), T-249 (add_tool guard), T-247 (tighter canary rule), T-244 and T-250 (docs; HA hastart/hastop confirmed live), T-246 design note (option B, signed off by Security with 7 conditions), T-251 and T-252 sketches (Security pre-reviewed; conditions are in the sketch files).
- Lab nodes are STOPPED; restart on demand (ask the user first; they cost money).

## State after Sprint 6 (2026-12-16), read this first
- Sprint 6 is **merged to `main`** as a7c404b (PR 11, merged by the user 2026-12-16) with the Quality and Security review merges and the gate record `docs/security/reviews/sprint-06-gate.md` (PASS WITH CONDITIONS). **No tag.** The Senior Manager opens PRs and tags; the user merges. Branch `sprint-6` and the `s6-*` / `qsec/s6-*` branches are merged and can be cleaned up with the user's say-so.
- Merged: T-266, T-258.1, T-256.3, T-256.2a/b, T-256.1, T-267.1, T-267, T-269, T-255 (docs line only), T-270 and the QA audit; review fixes; close-out (argument check refusing `pool` without a pool list, `boot` and `cpu` caps 256, second-reader tests, backlog rows T-273 to T-280, docs). Stretch (T-268, T-253, T-254) not started.
- Lab: one window, 0.7 of 8 node-hours, torn down and swept. No further window (user's decision). Build new nodes only on demand and after asking.
- Counted 11 of 24 (strict rule), 21 by the alternative; the PO rules (RA-37). Retro actions RA-34 to RA-39 are new.
- Before a tag (owners are in the gate record, section 6): version and date (Senior Manager); AC-04 is a decision ticket (T-282, Sprint 7); final gate on the exact tagged commit with CI green on `main` first (integrator). The three docs corrections and backlog corrections were done after the gate (merged in PR 11). After publishing: attestation check with `gh` 2.49 or newer.
- Sprint 7 candidates are in `proxmox-mcp/scrum/sprint-07-candidates.md` (T-274, T-276, T-277, T-280, T-273, T-275, T-279, T-278).
- Rules unchanged: only the integrator pushes, plain pushes, never `main`, never force, no tags, no PRs; run `make check PYTEST_WORKERS=4; echo rc=$?` as its own foreground command and read the rc; goldens change only with Security; neutral commit wording; failing test first with the named mutant in the commit body; a fix that closes a Medium is verified by a second reader before it is called closed (RA-34).
- Lessons that bite: chance assertions on random ids in text (IMP-010, RA-35); merge reviewed test commits the day they close a Medium; the add/add conflict on `tests/tools/test_precheck_configurations.py` was resolved by keeping the argument-check version; cross-references to numbered requirement items are checked against the target (RA-38); two usage-limit pauses hit the review and the close, so keep a one-line state at each hand-off (RA-39).

## State after Sprint 5 (2026-12-15), history
- 1.2.0 is tagged (`v1.2.0` on `main` dfabd93) and on PyPI. Sprint 5 delivered T-256 (identifier half), T-257 clone, T-258 create-backup, T-259 lab check, T-260 to T-262 and the I-4 doc item, T-263 config patterns, T-264 HA rows, T-265 docs, the flaky fuzz test fix and the live-check fixes. 36 of 39 points counted.
- Release path that worked: release developer branch from the sprint branch (docs, tests, version bump, gates `check`/`repro`/`build`/`sbom`), integrator merge and push on rc=0, then the PR to `main` for the user, CI green on `main`, then the annotated tag and the Release workflow.

## Sprint 5 candidates, in order
1. T-256: build story for the output-scoping outcome (option B; identifier fields never clip and drop per row; caps need the live schema check; goldens only with Security; minor release with a Security-relevant entry).
2. Clone and create-backup code (T-257, T-258) only after the decisions on the sketches and the Security conditions.
3. The four Info items: removing a tool leaves its name registered; unknown-tool call has a log line but no audit record; comment on the add_tool private-API limit; CA check-then-load gap is accepted risk.
4. Queued: check-only mode for `init` and `token import` (T-253), stricter terminal-check mutant test (T-254), attestation and PEP 740 check with `gh` 2.49+ (T-255).
5. Restore stays a separate later decision.

## Rules that matter
- Never force-push (one one-time exception was granted and expired; it was never used). Only the integrator agent pushes, and only non-main branches. `main` is protected: the user merges by pull request. Only the Senior Manager creates `v*` tags; a pushed tag publishes to PyPI. Nobody opens PRs, tags or releases unless asked.
- `make check PYTEST_WORKERS=4; echo rc=$?` must show rc=0 before any push; capture the rc line, do not infer it from a log. The 180 s time budget is soft.
- Security-owned goldens (tests/security/*.golden.json, tests/fixtures/tier_tools.json, pool_treatment.json) change only with Security's say-so on the diff.
- Keep commit messages and test names neutral; no finding ids or bypass detail until the Security team says detail may be published.
- Every agent starts with `isolation: "worktree"` and creates its own branch inside it; an agent started from inside another worktree inherits it. A worktree-isolated agent cannot run git on another worktree. Agents commit and do not push; the integrator pushes.
- Never read, print or copy secrets; no real addresses, hostnames, token ids or account details in the repo or diaries; TLS verification stays on.
- Auto mode blocks force-pushes and other destructive git actions even when a manager message says they are approved; the user must approve them in the user's own session. Do not route around a block.

## How to resume
- Read first: this file, then the team records in agent-diaries/proxmox-mcp/scrum/ (sprint-04 folder has the plan, design notes and sketches), the other handoffs in handoffs/, and diaries/<agent type>/ for per-agent diaries, the repo's docs/PRODUCT_BACKLOG.md, CHANGELOG.md, docs/VERSIONING.md and docs/security/reviews/.
- Agent ids are session-local; if they no longer resume, start fresh sonnet agents with the prompts in the diaries. The standing agents were: integrator (one worktree, local branch sprint-3-int style, pushes branches), scrum master, product owner, and short-lived developers per story.
- Per story: product owner states acceptance; a developer builds on an own branch from origin/main; Security reviews the diff; live checks run on the disposable lab nodes (Security's live agent owns them); the integrator merges and pushes; I report to the Senior Manager.

## To clean up
- Finished worktrees under .claude/worktrees and their local branches for merged work (s3-dev-*, s4-t170b, qsec/* branches that were merged, docs-after-1.1.0, release-1.1.0, sprint-3 integration branches).
- Never merge or push the Security team's private audit branch.

## Sprint 4 notes
- Records: proxmox-mcp/scrum/sprint-04/ (README, refinement, technical-plan, planning, design notes, security-eng review). Per-agent diaries: diaries/<type>/s4-*.md. Ratings: proxmox-mcp/team/PERFORMANCE.md.
- Impediment IMP-005: a flaky test (random id colliding with a canary fragment) failed once, and the integrator pushed after that rc=2. Fixed; the rule is now: run the check as its own command, read the rc, push in a separate command only on rc=0.
- Quirk: subagents often end without a handback; check branches and diary files. A resumed agent keeps running after SendMessage, so wait on the remote ref instead of the reply.
- Cleanup still to do: worktrees under .claude/worktrees and local branches s4-*, worktree-agent-*, qsec/* that are merged.
