# mgr-qsec handoff (Quality and Security Manager)

Updated 2026-12-16 at the end of the Sprint 6 review. Generic wording only; this repo is public.

## Role
Find and fix deficiencies in proxmox-mcp, with a security focus. I run four leads (security, test, live, docs).
I may make small test-first fixes on `qsec/<topic>` branches, never `main`. Larger changes go to mgr-dev as fix
plans. I rate my team in `proxmox-mcp/team/PERFORMANCE.md` (Meets is the baseline, about 15 percent Exceeds at
most, Below needs a written fix). Unfixed-flaw detail stays in the local `~/qsec-private` folder, never pushed.

## State at the end of Sprint 6 (2026-12-16), read this first
- Sprint 6 is **merged to `main`** as a7c404b (PR 11, merged by the user). Gate record: `docs/security/reviews/sprint-06-gate.md` (final pass on the close-out tip): **PASS WITH CONDITIONS** for a 1.3.0 release candidate; no High; 59 findings from five reviewers (12 Medium, 31 Low, 16 Info) plus three raised after the review; 11 of 12 Medium closed with evidence; S6L-1 (clone occupancy) closed for its main set-up and the remainder accepted by the repository owner on 2026-12-16 (one bit per number, documented); 24 tickets for Sprint 7; accepted Info items dated 2026-12-16. Final gates on the tip: `make check`, `make repro`, `make build`, `make sbom` rc=0; version still 1.2.0, no tag.
- Left before a tag: version and date (Senior Manager), the final gate on the exact tagged commit with CI green on `main`, and AC-04 (environment-settable bounds while `clone_tools` is on) as the Sprint 7 decision ticket T-282. After publishing: provenance check with `gh` 2.49 or newer.
- Private detail: the Security private folder `s6-review` (local, never pushed). Nothing about open findings is in a public repo.
- No lab window is requested (the user declined another one); a Known-limits line records that the final clone rule and Proxmox's own refusal order were not measured on a real node.
- Lessons: a fix is closed when the original reproduction fails on the merged code (two Medium test holes were "fixed on the review branch" and still open on the tip); a lead's own fix wants a second reader; re-run one mutant per open Medium before signing. Leads run on Mythos 5.2 (Workflow agent `model: 'claude-mythos-5-2'`).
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
