# mgr-qsec handoff (Quality and Security Manager)

Updated 2026-12-16 at the end of the Sprint 6 review. Generic wording only; this repo is public.

## Role
Find and fix deficiencies in proxmox-mcp, with a security focus. I run four leads (security, test, live, docs).
I may make small test-first fixes on `qsec/<topic>` branches, never `main`. Larger changes go to mgr-dev as fix
plans. I rate my team in `proxmox-mcp/team/PERFORMANCE.md` (Meets is the baseline, about 15 percent Exceeds at
most, Below needs a written fix). Unfixed-flaw detail stays in the local `~/qsec-private` folder, never pushed.

## State at the end of the Sprint 6 review (2026-12-16), read this first
- Gate record: `docs/security/reviews/sprint-06-gate.md` on branch `qsec/s6-gate` (not pushed; the integrator pushes). Verdict **PASS WITH CONDITIONS** for a release candidate from `sprint-6`; the tag is blocked until the "before the tag" list in that record (and the open items in `docs/RELEASING.md`) is done. No High. 59 findings raised by five reviewers (12 Medium, 31 Low, 16 Info); 16 closed, 13 open before the tag, 24 tickets, 6 accepted Info.
- Gate on `sprint-6` at 2c6eea5 and on the record commit: `make check` rc=0 (15751 passed, 66 skipped), `make repro` rc=0, `make build` rc=0. The package version is still 1.2.0.
- Before the tag, in short: the repository owner decides on the clone tools' occupancy disclosure (S6L-1; Developer closes one set-up, Docs updates the threat model, Test widens the pre-check tests); apply the `boot` and `cpu` cap of 256 or add the backlog row; merge the two tests-only commits that close QT-S6-01 and QT-S6-03 (branches `qsec/s6-reverify-qt-s6-01` and `-03`, a second reader first); finish the identifier-rule sentence (HD-04); the live-check sentence and Known-limits line for T-267 (HD-05); the versioning ruling and the version number (HD-13); backlog rows; final gate on the tagged commit. After publishing: the provenance check with `gh` 2.49 or newer.
- Private detail: the Security private folder `s6-review` (local, never pushed). It holds every unfixed-flaw detail; nothing about open findings is in a public repo.
- No lab window is requested. A real node behind a real intermediary (about 0.7 node-hours) would settle QS6-LIVE-1 and needs the user's approval; the free local replay is the cheaper first step.
- Lessons: a fix is closed when the original reproduction fails on the merged code (two Medium test holes were "fixed on the review branch" and still open on the tip); a lead's own fix wants a second reader; I re-ran one mutant per open Medium myself before signing.
- Not reviewed: anything on a real node, clusters and HA, timing, release workflow at run time, provenance verification, repository settings.

## Earlier state (one line each)
- 1.2.0 shipped 2026-12-15 after Sprints 4 and 5 passed Security; the Sprint 5 residual (clone onto a number held by a hidden container) is closed by T-267 in `sprint-6`, which raised S6L-1.
- Process: gate runs go foreground with one report (RA-27); shared docs by diff (RA-29); "before the tag" items from a ruling go on the release checklist with an owner (RA-33).
- Ruling: the startup summary may print the operator's own `ca_bundle` path; refusal and error text must not. The output-scoping design (T-246) was signed as option B with seven conditions.

## Standing Security rulings
- Security-owned goldens (`tests/security/*.golden.json`, `tests/fixtures/tier_tools.json`) change only with
  Security's say-so.
- Backup tools: `allowed_storages` required when the switch is on, switches refused from the environment, restore
  over an existing guest is a no. Free text from Proxmox is redacted before clipping and only shown behind the
  untrusted-text opt-in. Only the Senior Manager tags; only the user approves merges to main, releases and spending.

## Gotchas
- Old lead agents cannot be resumed once the session restarts ("no transcript"); start fresh sonnet agents with a
  full brief. A subagent must hand back its report in its final message; two ended without doing so and had to be
  prodded. Say it in the brief.
- Do not use `git add -A` in the shared diaries repo: add only your own files.
- Do not run two full test suites at once. Only leads may use the larger models; others use sonnet.
- Report only on a High or Medium finding, a decision need or completion.
