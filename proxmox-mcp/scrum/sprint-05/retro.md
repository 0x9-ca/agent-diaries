# Sprint 5 retrospective

Written 2026-12-15 from the agent diaries, the handoffs and the sprint records; not a live ceremony. Facts only; "not verified" where the records are silent.

Went well:
- Nine of ten committed stories were delivered as written (T-256 in part) and all ten passed Security, with required changes closed by one commit each (diaries of the developers and the reviewers).
- Every new security test had a named mutant in its commit body; survivors were turned into tests (RA-06).
- The lab check (RA-07) turned the sketches' unverified lines into facts before the code, and the second window checked the built tools and found three real defects that were fixed the same day.
- Both lab windows named node types first, were scripted, and ended with a full teardown and a sweep of all regions (RA-19, RA-24). Nested virtualisation made the second window realistic (a real guest agent saw freeze and thaw).
- Goldens: changed only after Security's diff, one commit each, sha256 checked after every merge (RA-03).
- Docs were verified by running the commands where possible (RA-02) and the writer listed what could not be run.
- The flaky test was fixed with its cause, not a rerun (RA-16, RA-25).

Did not go well:
- Reviewers' reports were delivered more than once when a background `make check` finished after the report; one agent ended after starting `make check` in the background and had no hand-back. One review diary notes the shell moved the gate to the background after 180 s. Count of repeats: not verified.
- Backlog IDs collided: T-264 was the HA rows in planning and a new fuzz-hardening row in the backlog; it was renumbered to T-266 only at the third integration. The T-258.x rows collided on rank numbers and were renumbered at merge.
- The integrator took a Security-owned doc by whole-file checkout in one round; applying the review diff instead kept a paragraph that the checkout would have removed (s5-int-3). Later rounds applied patches (`git apply --3way`).
- The lab ran in more windows than planned: planning allowed one plus a second only on Security's request. Records show two held; the brief names a second and third unplanned window and a pending re-check; the number actually held and the running hours of each: not verified. Cost per window is not in the records.
- RA-14 (rc captured in the same foreground command) was mostly met; the last integration diary has no rc line.
- A stale bytecode file in a mutation runner made two tests fail for no visible reason; twenty minutes and all earlier mutants re-run.
- Two older tests that asserted "no audit record" for an unknown tool failed only when the full suite ran; found late.
- A test that runs only on the protocol flow that re-runs every check could not see a missing re-check (T-257 F-1); caught by review.
- The release is not ready: a MUST lab re-check, the version bump and the PR remain, and the T-256 clip half is open against "release waits for all stories".
- No daily record exists for the sprint (RA-12).
- Sprint 3 completion is still not recorded in the velocity table.

Impediments recurring: IMP-003 (usage limits), IMP-004 (runtime budget, soft per D-31). New this sprint: none logged; the background-run problem is covered by RA-27.

| Action | Owner | Due sprint | Added to RETRO_ACTIONS.md |
|--------|-------|------------|---------------------------|
| RA-27 Gate runs (`make check`) run in the foreground in one command with the rc line; an agent reports once, after the rc is read; a run that outlives the tool timeout is waited for to its end before any report | Manager, all reviewers | 6 | yes |
| RA-28 A backlog ID is grepped for in the tracker and in the sprint records before it is used; sub-items are `ID.n` and keep their own rank; the PO or SM owns the ID list | PO, SM, integrator | 6 | yes |
| RA-29 A shared or Security-owned document is merged by applying the diff (`git apply --3way` or a merge), never a whole-file checkout; whole-file checkout is for goldens only, with a sha256 check | Integrator | 6 | yes |
| RA-30 A mutation runner restores a file with a later mtime and clears bytecode caches; sources are not edited while a run is in progress | QA Lead, developers | 6 | yes |
| RA-31 Each lab window is listed in the plan with a reason, an approval and a stop time; an unplanned window needs the user's approval and a line in TEST_REPORT with node-hours; the review states windows planned versus held | Manager, live lead | 6 | yes |
| RA-32 Before a story changes what is audited or refused, grep the tests for the old behaviour; a re-check test runs on both protocol flows | Developers, QA | 6 | yes |
| RA-33 Every "before the tag" item from a ruling goes to the release checklist with an owner when the ruling is written | PO, SM | 6 | yes |

Previous actions: status of each open action with evidence is in `RETRO_ACTIONS.md` (Sprint 5 notes).
