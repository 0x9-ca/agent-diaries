# Sprint 4 (Security P2 items, info items, clone and create-backup design)

Status: planning (2026-12-15). Detail of Security findings stays private with the Security team;
records use neutral names only.
Work branch: `sprint-4`, cut from `origin/main` (not from a release branch). Sprint branches are not
pushed by developers; only the integrator pushes non-main branches. Nobody opens PRs or tags.

- **Sprint goal (draft):** close the Security P2 items (CA bundle file owner and mode check at start,
  design note for scoping short text fields that other parties control, tighter argument canary rule in
  the leakage test), fix the P3 and info items, and produce design sketches for clone and create-backup
  that pass a Security pre-review before any code.
- **Committed vs reserve:** set in `planning.md` (PO refinement plus PM technical plan). Reserve is for
  Quality and Security findings; no new scope without the PO.
- **Not in this sprint:** restore (separate later decision), any clone or create-backup code before
  its pre-review and sketch are accepted.
- **Sources:** `../mgr-dev-handoff` backlog (items 1 to 6), `refinement.md`, `technical-plan.md`,
  `../RETRO_ACTIONS.md`.

## Definition of Done (additions to WORKING_AGREEMENT.md)

- `make check PYTEST_WORKERS=4; echo rc=$?` run on the merged result shows `rc=0`; capture the rc line,
  do not infer it from a log. The 180 s budget is soft.
- Security-owned goldens (`tests/security/*.golden.json`, `tests/fixtures/tier_tools.json`,
  `pool_treatment.json`) are untouched unless Security has said so on the diff; sha256 checked after any
  merge.
- Every new security test has a mutation proof noted in the commit body; QA sign-off; Security gate PASS
  for registry, policy, tier or output-model changes; docs verified against code.
- Commit messages and test names neutral: no finding ids or bypass detail.
- No secrets, real addresses, hostnames, token ids or account details in repo or diaries; TLS verify on.
- Agents commit in their own worktree and branch; they do not push.

## Records

- [x] README.md
- [x] refinement.md (PO)
- [x] technical-plan.md (PM)
- [x] planning.md
- [ ] daily-NN.md (one per batch of reports, RA-12)
- [x] review.md
- [x] retro.md
- [ ] sm-diary.md

Impediments: `../IMPEDIMENTS.md`. Retro actions: `../RETRO_ACTIONS.md`.

## Open retro actions: checklist for the manager (apply during Sprint 4)

Standing (every agent, put in each agent prompt):
- [ ] RA-01 self-review shell scripts for xtrace secret leaks and destructive flags before reporting
- [ ] RA-02 verify docs against code and run the check before reporting
- [ ] RA-03 regenerate Security-owned goldens after a merge only with Security; check sha256
- [ ] RA-04 own scratch subdirectory; RA-05 stay in own worktree
- [ ] RA-06 mutation proof per new test; QA asserts the exact error category
- [ ] RA-13 commit small and early (usage-limit pauses)

Process, with a check at the review:
- [ ] RA-07 upstream source or lab spike before building anything that depends on Proxmox behaviour (clone and backup sketches: yes)
- [ ] RA-11 live check scheduled before sprint end; live suite restores what it changes
- [ ] RA-12 each report ends Done/Next/Blockers and reaches the SM; one daily-NN.md per batch
- [ ] RA-14 full `make check` on the merged result before every push; `gh run list` shows no red at review
- [ ] RA-15 every CI tool runs locally pinned; `pytest -rs` shows no "not installed" skip
- [ ] RA-16 random failure or hang gets traceback/seed and a tracker row the same day; no test process older than 30 min at review
- [ ] RA-18 manager delegates code, tests, scripts and lab work; each src/tests/scripts commit traced to an agent report
- [ ] RA-19 live runs on on-demand nodes; node type named before first result; one commit per block
- [ ] RA-20 each user-visible story ships docs text; docs writer starts at the first merge
- [ ] RA-21 a refused command is not retried another way; leftovers listed with outcome at review

Closed (no action): RA-08, RA-09, RA-10, RA-17.
Open impediments: IMP-003 (usage limits, recurring), IMP-004 (budget soft per D-31).
