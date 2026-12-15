# Sprint 5 (clone and create-backup code, output scoping, toward 1.2.0)

Status: work done on `sprint-5` (tip fa9ed27), 36 of 39 points counted; review and retro written 2026-12-15. Release 1.2.0 is not tagged: the last lab re-check, the version bump and the PR remain. User decisions are final and listed in `refinement.md`. Generic wording only; flaw detail stays in the Security team's private folder.
Work branch: `sprint-5`, cut from `origin/main` (after the open `sprint-4` leftovers go in as their own PR).

## Starting state
- `main` = 41acc2a (PR 8). `sprint-4` (0e1f0cf) holds the flaky-test fix and the backlog commit (T-256 plus four Info items); it needs a PR first.
- No tag since v1.1.0. Lab nodes stopped. Sprint 4 velocity and records are now written.

## Goal
Ship output scoping (T-256) with Security sign-off, verify the clone and create-backup sketches on PVE 8 and 9, build both tools (clone at `destructive`, shared `allowed_storages`), then prepare 1.2.0. Release only after all committed stories land; nobody tags except the Senior Manager.

## Plan
Committed 39 points, reserve 6, stretch 6 (T-253 to T-255). Four stages: no-cost wave 1, one lab window (cost approved by the user at the time), code wave 2, docs and review wave 3. See `planning.md`.

## Records
- [x] README.md
- [x] refinement.md
- [x] planning.md
- [ ] daily-NN.md (not written this sprint; RA-12 not met)
- [x] security-rulings-lab.md, security-rulings-live.md
- [x] review.md
- [x] retro.md

## Housekeeping
- Clean merged worktrees and local branches (s4-*, worktree-agent-*, qsec/*); remote branch deletion only with the user's say-so.
- Agent ids are session-local; start fresh Sonnet agents from the diary briefs (leads only may use larger models).
- Owner-only repository settings (ruleset review count, Dependabot security updates, the `pypi` environment reviewer) are out of this sprint by decision.
