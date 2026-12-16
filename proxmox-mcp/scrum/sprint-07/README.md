# Sprint 7 (finish Sprint 6's release items, then the review follow-ups)

Status: closed 2026-12-16 (see review.md and retro.md); opened the same day by the Senior Manager. Pull request to `main` merged by the user as 61e7267 (pull request 13), CI green. Generic wording only; flaw detail stays in the Security team's private folder.
Work branch: `sprint-7`, to be cut from `origin/main` (a7c404b) by the integrator.

## Starting state (checked 2026-12-16 by the Senior Manager)
- PR 11 (Sprint 6) is on `main` as a7c404b; the CI run on that commit is green. No open PR, no open issue.
- `pyproject.toml` says 1.2.0; `CHANGELOG.md` is headed "Unreleased". The user ruled the next release a minor (1.3.0).
- Lab nodes are torn down. No window is approved; the user declined one for Sprint 6.
- **Correction to the Sprint 6 records:** T-255 was run. `docs/TEST_REPORT.md` ("Release provenance check") records hashes and
  `gh attestation verify` (gh 2.107, user-local) passing for all six files of 1.0.0, 1.1.0 and 1.2.0. The handoff, the Sprint 6
  review and the velocity row say it was not run. The gate record's HD-16 and part of AC-03 therefore need re-reading, and
  T-280 may be mostly done.

## Who is in this sprint
Main team only (user direction, 2026-12-16): Senior Manager, Manager, PO, PM, Scrum Master, developers, the team's own Security
Engineer and QA, writer, integrator. The four Quality and Security leads are not started. Mostly Sonnet; Opus, Fable and Haiku
where the Senior Manager judges the task needs or allows it.

## Two tracks
- **Track A, Sprint 6 completion (first):** everything still open in `docs/RELEASING.md` "Open items for the next release" and in the
  Sprint 6 gate record section 6, the owed record corrections, and RA-34 to RA-39.
- **Track B, Sprint 7 stories:** `../sprint-07-candidates.md` plus the older open rows, as far as capacity allows.

## Records
- [x] refinement.md (PO)
- [x] technical-plan.md (PM)
- [x] manager-review.md (Manager)
- [x] planning.md (SM)
- [x] daily-NN.md (one per batch of reports; RA-12): daily-01 to daily-04
- [x] review.md
- [x] retro.md
- [x] VELOCITY.md row (RA-26), naming the counting rule (RA-37)
