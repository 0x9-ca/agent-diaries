# Sprint 4 retrospective

Written 2026-12-15 from the agent diaries and handoffs; not a live ceremony. Facts only; "not verified" where the records are silent.

Went well:
- The committed scope, nine stories, was delivered with no golden changed and every new security test mutation-proved (diaries of the T-245, T-248/249, T-247 and review agents).
- Reviewers found real items before the Security pass: a failed registration could be retried, and the stricter CA check needed upgrade notes. Both fixed the same day.
- The pre-reviews of the clone and backup sketches were quick because the Sprint 3 design answers listed what was unverified (RA-07 in use).
- The flaky test was fixed with a forced reproduction (12 of 12 failed before, 12 of 12 passed after) instead of a rerun (RA-16).
- Design decisions were all recorded in writing: guard over assertion, option B, clone tier question raised and then decided by the user.

Did not go well:
- The integrator chained merge, check and push in one command; the check returned rc=2 and the push went out anyway (IMP-005). Disclosed at once; rule now: run the check alone, read the rc, push as a separate command.
- Several agents ended without a hand-back (the Security diff reviewer and the live agent each needed prompting; the PO backlog agent reported the handback tool as unreachable). Results had to be read from branches and diaries.
- The lab ran for the whole live check and its running time was not planned (cost note in the live agent's diary).
- The sketches were written with a clone tier (lifecycle) that disagreed with the earlier pre-review (destructive); caught only at sketch review.
- Three HA rows and the PVE 9 snapshot sentence were not closed; records disagree on whether the snapshot case is confirmed (live agent says confirmed, backlog says pending).
- The Sprint 3 velocity row was left "pending" through Sprint 4 planning.

Impediments recurring: IMP-003 (usage limits, recurring), IMP-004 (runtime budget, soft per D-31). New: IMP-005 (flaky test and the push after rc=2).

| Action | Owner | Due sprint | Added to RETRO_ACTIONS.md |
|--------|-------|------------|---------------------------|
| RA-22 Run `make check` as its own command, read the rc, push in a separate command only on rc=0; never chain check and push | Integrator, Manager | 5 | yes |
| RA-23 Every agent brief ends with "finish with the Done/Next/Blockers block and a hand-back"; the manager checks branches and diaries if none arrives | Manager | 5 | yes |
| RA-24 A lab window is planned before it starts: a runbook of checks, one agent, a stop time; the manager asks the user first and stops the nodes after | Manager, live lead | 5 | yes |
| RA-25 A test that scans windows of a random secret fixes the secret or strips generated ids | QA | 5 | yes |
| RA-26 Write the velocity row when a sprint closes, before the next sprint is planned | SM | 5 | yes |

Previous actions (from Sprint 3): no Sprint 3 retro in the records read; the open standing actions RA-01 to RA-07, RA-11 to RA-16, RA-18 to RA-21 were carried in as a checklist. Status per action at review: not verified except as noted above (RA-16 met for the flaky test; RA-19 partly met: node type named, nodes ran for the whole check; RA-14 broken once, see IMP-005).
