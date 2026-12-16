# Sprint 7 retrospective

Written 2026-12-16 by the Scrum Master, from the dailies and diaries, with the Manager's and the Senior Manager's input folded in.

## Went well
- **Reviewers on different questions found different things.** The Security Engineer read every code branch for the guard. The Manager's 520 permission combinations, compared before and after T-268 on exit status and refusals, led to the narrower filter (R25) after the first cut hid a warning too often. QA's second read found that no test fed hostile text to the pending reads. Security's note on one description led the developer to the same error in a text that 18 tools share (S7O-3). The closing reader found only wording. Two readers with different questions found more than one would have.
- **The branch order kept Security from being a queue.** T-281 went first so the smallest certain golden entered the queue in the first hour; each golden had its own short branch; test-only branches ran no full gate of their own (dated change, planning.md); M4 took `s7-config` with it (the integrator's merge record for 0d6bfcb lists it); `s7-corpus` and `s7-docs` were cut early from `s7-output` once the digest form was final. Every finding Security raised was fixed in the same branch within hours.
- **Agents reported their own slips unasked:** a lost edit (`s7-small`, restored from a saved copy and reported in its hand-back of cbc2526), mutants that did not die, an example string taken from a private note and swapped before commit, a note that claimed more than its test proved.
- **The records errors of Sprint 6 were corrected next to the old text**, and the count rule was settled at planning (R1) instead of at the close.
- Ordering was fixed on paper before any build (T-277 (a) after T-273; a changelog test that would have failed on T-284's `## Unreleased`; the dead guard moved into the T-273 branch) (Manager).
- Each batch's check ran at least one mutant of the reviewer's own choosing, not only the developer's list; a conditional go with a stated condition (`s7-config`) worked: fix, glance, go (Manager).
- QA's audit was done (R29, R30): one duplicate digest test removed and one trimmed (`s7-tests2`); the three failures in QA's timed run were not load but a real dependency on how the run starts (a parent that ignores SIGHUP), reproduced by the Senior Manager and ticketed (T-287). Rows T-286 to T-289 carry the rest.
- 1.3.0 was cut, tagged and verified on the day the owner merged.

## Did not go well
- **The single test lock is the real limit.** QA's timing run held up the release run for about five minutes; several gates were queued behind one lock, which is why test-only branches stopped running their own (dated change). The Security Engineer is the narrow pipe by design; the lock is the narrow pipe by machine.
- **An equality the sprint did not need.** The brief for T-282.1 said the origin of a value must never appear in an equality check between two configurations; the developer wrote `__eq__` and `__hash__` on the settings class to satisfy that line. The Manager found it untested (made it ignore one field and 1139 tests still passed); Security had it deleted, since nothing in `src` compares settings (R22). The brief named how, not the outcome wanted, and gave no reason.
- **Review and docs drift.** The first T-268 text over-claimed that the zone line was "the same grant" (true only for propagated grants); the Haiku-written change needed a line-by-line read. Doc drift: for T-279 the same old sentence stood in `CHANGELOG.md` and the SR-23 Verify line beyond the three files searched; for T-268 a passage of `PROXMOX_SETUP.md` became untrue. Four doc places in two stories were found by a reviewer, not the author. Several new tests do not kill every mutant their commit names (T-279's fourth test; one-step masking), though the suite does; the commit bodies said so.
- **T-283 reads fewer pointer shapes than it looks** (ranges, bracketed, bold, possessive). None occurs in the tree; the gap is named in the script's docstring and the Known-limits line (the digest-form limit is in the changelog draft too), so it is documented, not an action.
- **Run time is over the soft budget again:** 215.67 s at 4 workers against 180 s (D-31 keeps it soft; 223 s in Sprint 6, 215.67 s at M5 and 212.30 s on the last batch, so no longer growing; T-286 carries it).
- One agent left the main checkout detached from its branch at 14:59; no file changed and the Senior Manager put it back. **For the Sprint 8 standing brief: never switch branches in the main checkout** (work in your own worktree).
- A public backlog row about an open security item was written in more detail than our rule for public files allows, and it was missed when the batch was merged. For the Sprint 8 standing brief: Security words every public row about an open security item.
- A wait on the pull request's checks used an option the installed `gh` 2.45 lacks and never ended; found by looking directly. Batch order was a plan: M2 merged before M1 because it was ready first.
- My own slip, from Sprint 6: a literal count (11) and a "check not run" that was wrong. Both are corrected.

## Impediments recurring
IMP-003 and IMP-011 (usage limits): none recorded this sprint. IMP-004 (run time): see above.

## Actions (four; each has a check that can fail)
| Action | Owner | Due sprint | Check | Added to RETRO_ACTIONS.md |
|--------|-------|------------|-------|---------------------------|
| A story brief states the outcome wanted; a constraint on how names its reason. The Manager reads each story brief before the developer starts | Senior Manager, Manager | 8 | The Manager's read is noted per story brief, one line each; fails if a brief has no line | RA-40 (proposed) |
| Before a docs story the developer greps the whole tree (`docs`, `README.md`, `CHANGELOG.md`, `src` comments) for the old sentence and lists each hit as "changed" or "history" (in the prompt) | Manager | 8 | The reviewer's own grep finds no hit that is not listed; fails if it finds one | RA-41 (proposed) |
| A change written by a Haiku developer is read in full by the Manager; it goes into the staffing note for the next sprint | Manager | 8 | The staffing note exists and each Haiku hand-back records the full read; fails if either is missing | RA-42 (proposed) |
| At each batch the reviewer runs one mutant the developer did not list, and, for a change that must not alter exit status or refusals, one before-and-after behaviour comparison (the 520-case pattern) | Manager | 8 | Each hand-back check names the reviewer's mutant (and the comparison where it applies); fails if absent | RA-43 (proposed) |

Not carried as actions, kept as watch items: the single test lock (QA's timing run held up the release run for about five minutes) and run time (215.67 s against the soft 180 s, IMP-004; QA's audit measures it). T-286 (test run time, QA's proposal) carries the run-time item. If the lock delay recurs it becomes an action in Sprint 8.

## Previous actions (RA-34 to RA-39)
| RA | Held? | Evidence |
|----|-------|----------|
| 34 | Held | Every code branch read by Security (not its author) and merged the same day; the closing read added a fresh reader; no Medium open at any gate. Second readers of the test-only branches: `s7-tests` and `s7-refcheck` the Manager, `s7-corpus` QA, `s7-small-tests` and `s7-tests2` Security (Senior Manager) |
| 35 | Held | T-277 (b) rewrote the older fuzz property and wrote the grep into its commit; T-274's table is enumerated, not drawn; the corpus branch states its reasons. Not verified: the grep output itself |
| 36 | Held | `planning.md` "Changes after approval" holds seven dated lines (test-only gates, stretch start, M4 batching, cut points, others), each before the merge it affects |
| 37 | Held | Ruled at planning (R1), applied in this review, velocity row names the rule |
| 38 | Held | T-283 merged in M1; traceability and the check run in `make check`; no wrong pointer was found in the tree |
| 39 | Held | Every hand-off diary line has branch, sha and next step; no usage-limit pause was reported to me, so nothing was entered in IMPEDIMENTS.md |
