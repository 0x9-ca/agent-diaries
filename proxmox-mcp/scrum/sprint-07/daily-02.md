# Daily scrum 02 (Sprint 07)

Date: 2026-12-16. Sources: the s7 diaries, `planning.md`, `rulings.md`, and the Senior Manager's facts. rc values and counts are as reported; I re-ran nothing. A story counts as done here only when it is merged to `sprint-7` (Track A, on its own branch and PR, when the owner has merged it).

| Agent | Done | Next | Blockers |
|-------|------|------|----------|
| `s7-int`, M1 | `s7-refcheck` + `s7-tests` merged to `sprint-7` as 50d9cbc (T-283; T-277 (b), (c)); gate rc=0, 16137 passed, 66 skipped | Further merges on request | none |
| `s7-int`, M3 | `s7-registry` (T-274), its golden, `s7-hygiene` (T-275.2 list half) and `s7-backlog` merged no-ff as 6c6c83e, no conflict; registry golden hash matched, no other golden moved; gate rc=0, 16209 passed, 66 skipped | M4 | none |
| `s7-dev-output`, `s7-sec` | T-273 (a), (b), (c) and the T-275.2 guard on `s7-output` at 5a01ba1; golden commit f72b6a3; both reviews passed (R21: one Low and one Info fixed in the branch) | Waits for the merge (M4); then one more test, the SR-23 join (`sprint-7` merged into the branch after M3), and T-271 | Merge slot |
| `s7-dev-config`, `s7-sec` | T-282.1 on `s7-config` at e7eb7bc, signed; the hand-written equality on the settings class was dropped in fix commit 26d1cd1 (R22, S7C-1); wording says "takes precedence" | Merge with M4 if both are signed in time, else M6 | Merge slot |
| `s7-small` | Stretch T-254 (051feb1) and T-268 (af86b65) built; T-268 follows the refinement ("refused"), not the brief's looser "exists" | Hand back; Security's queue, last | none |
| `s7-sec` | Golden and reads above; ruling R20 (a masking gap older than this sprint becomes T-285, Low, not this sprint) | Gate record on `s7-gate-record`; AC-04 entry | Is the pipe |
| not started | T-277 (a) (after M4), T-279, T-280 (needs 1.3.0 published), T-284, the closing read | | T-280 waits for the owner's merge of PR 12 |

**Counted so far (merged to `sprint-7`): 10 of 25.** T-281 1, T-276 2, T-275.1 2, T-283 2, T-274 3. Part merged, not counted: T-275.2 (2; lists merged, guard on `s7-output`), T-277 (3; (b), (c) merged, (a) not started). Built and reviewed, not merged: T-273 (3), T-282.1 (2). Track A (1): PR 12 open, CI green, waiting for the owner. Not started: T-279 1, T-280 1, T-284 2. Stretch built, not merged: T-254 1, T-268 1; T-271 in progress.

Plan changes and rulings: R20 to R23 in `rulings.md`; the dated lines in `planning.md` under "Changes after approval" now also cover test-only branches without their own gate, stretch starting before M4, and M4 taking `s7-config`. `planning.md` has a new section of inputs for the docs close-out (T-284).
New impediments: none. Escalated: the owner's merge of PR 12.

Worth keeping for the retro:
- One line in the Senior Manager's own brief asked for a hand-written equality on the settings class. The Manager found it untested and Security had it deleted. Two reviewers with different questions found more than one would have.
- The two diaries that read as handed back in daily-01 were agents waiting for the test lock; asking was right.
- The brief for T-268 and the refinement worded the condition differently ("exists" and "refused"); the developer chose the refinement and said so.
