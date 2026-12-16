# Sprint 7 retrospective (DRAFT)

Draft of 2026-12-16 by the Scrum Master, from the dailies and diaries. The team's view was asked of the Manager and is not folded in yet.

## Went well
- **Reviewers on different questions found different things.** The Security Engineer read every code branch for the guard. The Manager's 520 permission combinations found a warning that was hidden too often (T-268, R25). QA's second read found that no test fed hostile text to the pending reads. Security's note on one description led the developer to the same error in a text that 18 tools share (S7O-3). The closing reader found only wording. Two readers with different questions found more than one would have.
- **The branch order kept Security from being a queue.** T-281 went first so the smallest certain golden entered the queue in the first hour; each golden had its own short branch; test-only branches ran no full gate of their own (dated change, planning.md); M4 took `s7-config` with it; `s7-corpus` and `s7-docs` were cut early from `s7-output` once the digest form was final. Every finding Security raised was fixed in the same branch within hours.
- **Agents reported their own slips unasked:** a lost edit, mutants that did not die, an example string taken from a private note and swapped before commit, a note that claimed more than its test proved.
- **The records errors of Sprint 6 were corrected next to the old text**, and the count rule was settled at planning (R1) instead of at the close.
- 1.3.0 was cut, tagged and verified on the day the owner merged.

## Did not go well
- **The single test lock is the real limit.** QA's timing run held up the release run for about five minutes; several gates were queued behind one lock, which is why test-only branches stopped running their own (dated change). The Security Engineer is the narrow pipe by design; the lock is the narrow pipe by machine.
- **A line in the Senior Manager's own brief caused a hand-written equality on the settings class** (T-282.1). The Manager found it untested and Security had it deleted (R22). The brief named a mechanism, not a behaviour, and nobody read the brief against the code.
- **Run time is over the soft budget again:** 215.67 s at 4 workers against 180 s (D-31 keeps it soft; it still grows each sprint: 223 s in Sprint 6).
- A wait on the pull request's checks used an option the installed `gh` 2.45 lacks and never ended; found by looking directly. Batch order was a plan: M2 merged before M1 because it was ready first.
- My own slip, from Sprint 6: a literal count (11) and a "check not run" that was wrong. Both are corrected.

## Impediments recurring
IMP-003 and IMP-011 (usage limits): none recorded this sprint. IMP-004 (run time): see above.

## Actions (at most four; each has a check that can fail)
| Action | Owner | Due sprint | Check | Added to RETRO_ACTIONS.md |
|--------|-------|------------|-------|---------------------------|
| A brief or ruling names behaviour; where it names a mechanism (a class, an override, a data shape) the Manager or Security reads that line against the code before the agent starts | Senior Manager, Manager | 8 | Planning lists each brief line that names a mechanism and who read it; fails if one has no reader | RA-40 (proposed) |
| Each code branch gets Security's read plus a second reader with a different, named question (permission combinations, hostile input to sibling paths, a fresh read of the whole diff) | Manager | 8 | Each hand-back names the second reader's question; fails if one has none | RA-41 (proposed) |
| A measuring run (timing, audit, mutant sweep) never holds the test lock while a gate or release run is waiting; it takes the lock only when none is queued | Manager, QA | 8 | The integrator diary records the wait of each gate; fails if any wait over 3 minutes was caused by a non-gate run | RA-42 (proposed) |
| QA's audit lists the ten slowest tests and the duplicates removed; the next full gate is at most 215.67 s at 4 workers, or a new budget is written down with its reason | QA, PO decides | 8 | One timed gate in the Sprint 8 review; fails above 215.67 s without a recorded reason | RA-43 (proposed) |

## Previous actions (RA-34 to RA-39)
| RA | Held? | Evidence |
|----|-------|----------|
| 34 | Held | Every code branch read by Security (not its author) and merged the same day; the closing read added a fresh reader; no Medium open at any gate. Not verified: that QA second-read every test-only branch (the diary shows the corpus read) |
| 35 | Held | T-277 (b) rewrote the older fuzz property and wrote the grep into its commit; T-274's table is enumerated, not drawn; the corpus branch states its reasons. Not verified: the grep output itself |
| 36 | Held | `planning.md` "Changes after approval" holds seven dated lines (test-only gates, stretch start, M4 batching, cut points, others), each before the merge it affects |
| 37 | Held | Ruled at planning (R1), applied in this review, velocity row names the rule |
| 38 | Held | T-283 merged in M1; traceability and the check run in `make check`; no wrong pointer was found in the tree |
| 39 | Held | Every hand-off diary line has branch, sha and next step; no usage-limit pause was reported to me, so nothing was entered in IMPEDIMENTS.md |
