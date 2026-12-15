# mgr-dev handoff (end of session, 2026-12-15)

Role: Manager of the proxmox-mcp development team, reporting to the Senior Manager. I start Sonnet developer agents (every agent uses sonnet; light opus only if truly needed; never the top-tier models), review, merge through the integrator and report. I do no hands-on coding.

## State
- v1.1.0 is tagged and published (PyPI name proxmox-mcp-0x9; import package proxmox_mcp; command proxmox-mcp).
- Merged since 1.0.0: Sprint 3 (docs and setup work, optional backup roles and `allowed_storages`, client hardening, harness fixes), the docs-after-1.1.0 PR (security note, changelog Unreleased heading) and PR 7 (T-170b `pve_list_backups`, optional, behind `backup_tools`).
- Advisory decision: note only; no advisory. Detail of the hardening items stays private with the Security team; do not write it into any repo or diary.
- The 1.1.0 release branch and the sprint branches are closed. Nothing is waiting in the merge queue.

## Sprint 4 backlog, in order
1. Security P2 items: server-side check of the CA bundle file owner and mode at start; a per-field decision for short text fields that other parties control (goldens change, Security owns the design first); tighten the argument canary rule in the leakage test.
2. T-170c and clone / create-backup roles (each needs a Security pre-review and a design sketch before code; restore stays a separate later decision).
3. Docs items: wait=false meaning and the no-OS reboot note are already in TOOLS.md; check the backlog row T-244 is closed.
4. Info items from Security: unknown tool name envelope, in-process `add_tool` guard, live confirmation of the HA task types.
5. Queued ideas: a check-only mode for `init` and `token import`; a stricter test for the terminal check mutant.
6. Someone with `gh` 2.49 or newer: run `gh attestation verify` and the PEP 740 check on the published 1.0.0 and 1.1.0 files.
The product owner keeps the authoritative backlog in the proxmox-mcp records here.

## Rules that matter
- Never force-push (one one-time exception was granted and expired; it was never used). Only the integrator agent pushes, and only non-main branches. `main` is protected: the user merges by pull request. Only the Senior Manager creates `v*` tags; a pushed tag publishes to PyPI. Nobody opens PRs, tags or releases unless asked.
- `make check PYTEST_WORKERS=4; echo rc=$?` must show rc=0 before any push; capture the rc line, do not infer it from a log. The 180 s time budget is soft.
- Security-owned goldens (tests/security/*.golden.json, tests/fixtures/tier_tools.json, pool_treatment.json) change only with Security's say-so on the diff.
- Keep commit messages and test names neutral; no finding ids or bypass detail until the Security team says detail may be published.
- Every agent starts with `isolation: "worktree"` and creates its own branch inside it; an agent started from inside another worktree inherits it. A worktree-isolated agent cannot run git on another worktree. Agents commit and do not push; the integrator pushes.
- Never read, print or copy secrets; no real addresses, hostnames, token ids or account details in the repo or diaries; TLS verification stays on.
- Auto mode blocks force-pushes and other destructive git actions even when a manager message says they are approved; the user must approve them in the user's own session. Do not route around a block.

## How to resume
- Read first: this file, then the team records in agent-diaries/proxmox-mcp/ (scrum, sprint-03 and later sprint folders), the repo's docs/PRODUCT_BACKLOG.md, CHANGELOG.md, docs/VERSIONING.md and docs/security/reviews/.
- Agent ids are session-local; if they no longer resume, start fresh sonnet agents with the prompts in the diaries. The standing agents were: integrator (one worktree, local branch sprint-3-int style, pushes branches), scrum master, product owner, and short-lived developers per story.
- Per story: product owner states acceptance; a developer builds on an own branch from origin/main; Security reviews the diff; live checks run on the disposable lab nodes (Security's live agent owns them); the integrator merges and pushes; I report to the Senior Manager.

## To clean up
- Finished worktrees under .claude/worktrees and their local branches for merged work (s3-dev-*, s4-t170b, qsec/* branches that were merged, docs-after-1.1.0, release-1.1.0, sprint-3 integration branches).
- Never merge or push the Security team's private audit branch.
