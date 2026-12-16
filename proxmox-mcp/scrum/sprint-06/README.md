# Sprint 6 (output-scoping clip half, clone pre-check, toward the next minor)

Status: closed 2026-12-16 (see review.md and retro.md); planned 2026-12-15. Generic wording only; flaw detail stays in the Security team's private folder.
Work branch: `sprint-6`, cut from `origin/main` (dfabd93, 1.2.0) by the integrator.

## Starting state
- 1.2.0 is tagged and on PyPI. Lab nodes are torn down; nothing is billing.
- Carried in from Sprint 5: clip half of T-256 (now T-256.2), T-256.1, T-256.3, T-258.1, T-266, T-267; Sprint 3 completion still not recorded.

## Goal
Close the output-scoping gap that 1.2.0 shipped with and make the clone tools refuse any taken number up front. No tag, PR or release in this sprint; the user merges, the Senior Manager tags.

## Plan
Committed 24 points (PM sizing), reserve 6, stretch 6 (T-268, T-253, T-254). Waves: no-cost wave 1, one proposed lab window (8 node-hours, hard stop 9, user approval needed), no-cost wave 2b, docs and review wave 3 with the lead team's adversarial review and attack-surface map. See `planning.md`.

## Records
- [x] README.md
- [x] refinement.md (PO)
- [x] technical-plan.md (PM)
- [x] planning.md (SM)
- [x] daily-NN.md (one per batch of reports; RA-12)
- [ ] T-256.2a design note (Security signature)
- [ ] security rulings (lab, live, review), with "before the tag" items on the release checklist with an owner (RA-33)
- [x] review.md
- [x] retro.md
- [x] VELOCITY.md row (RA-26)

## Checklist for the sprint
- [ ] D-A, D-B, D-C, D-D answered by the user (AskUserQuestion)
- [ ] `sprint-6` cut from `origin/main`
- [ ] RA-28: any new backlog ID grepped first
- [ ] RA-27: gates in the foreground, one report
- [ ] RA-29: shared docs by diff; goldens by checkout with sha256
- [ ] RA-30: mutation runner clears bytecode and restores mtime
- [ ] RA-31: lab windows planned versus held, node-hours in TEST_REPORT
- [ ] RA-32: grep for old behaviour, both flows named (T-256.3, T-267)
- [ ] `make check PYTEST_WORKERS=4; echo rc=$?` rc=0 before every push
- [ ] Security gate PASS, goldens signed, sha256 checked
- [ ] QA duplicate audit and slowest tests named

## Housekeeping
- Clean merged worktrees and local branches; remote branch deletion only with the user's say-so.
- Owner-only repository settings stay out of scope by decision.
