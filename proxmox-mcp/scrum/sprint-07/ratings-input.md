# Sprint 7 input for the ratings (input, not ratings; the ratings are in team/PERFORMANCE.md)

By the Scrum Master, 2026-12-16, for the Senior Manager and the Manager, who set the ratings (Exceeds at most about 15%). Counts come from the diaries and dailies; "not verified" where I did not see the evidence. Severity is the Security Engineer's where she graded it; "Info" or "Low" in brackets means found in that agent's work, not necessarily its fault. The Security Engineer's full finding list in the gate record was not read.

| Agent | Delivered | Findings in the work (Low or above / Info) | Own slips reported unasked |
|-------|-----------|--------------------------------------------|----------------------------|
| `s7-int` | Track A to a tagged 1.3.0 (gate rc=0 on 286feea); merges M1 to M6 with a gate rc read each time, hash checks, docstring-only diff checks | none seen / none | Stopped its own gate run to take the changelog test change and reran on the final commit; first pytest run outside the venv (environment, not code) |
| `s7-dev-clone` | T-281, T-276, T-275.1 (5 points); found the recorded mutant no longer existed | 0 Low / 1 Info (a pointer in a dated live record) | none seen |
| `s7-dev-registry` | T-274 (3) | 0 Low / 1 Info (a write table, a test commit) | none seen |
| `s7-dev-output` | T-273 (3), T-275.2 guard, T-271, the S7O-3 wording; eleven mutants each with its killing row | 1 Low (S7O-1) / S7O-2 Info, the empty-tag test, S7O-3 wording | Example string lifted from a private note, caught before commit |
| `s7-dev-tests` | T-277 (b), (c); T-283 (5 points total) | none seen (QA's read of its branches not verified) | none seen |
| `s7-dev-hygiene` | T-275.2 lists; T-277 (a) corpus (4 points total across the two) | QA found two weak spots in the corpus tests (a set of paths, an untested pattern), not graded | First mutants survived (two walls on one field); said so |
| `s7-dev-config` | T-282.1 (2) | 2 Low (S7C-1 the equality override, which the brief asked for; S7C-2 the Manager's) / 1 Info (S7C-3) | Dropped the override on review |
| `s7-small` (stretch) | T-254, T-268, two tests (3 stretch points) | 1 defect found by the Manager (the first cut over-claimed the zone line was the same grant and hid it next to an unrelated refusal, R25; text needed a line-by-line read); two surviving mutants found by Security, killed by new tests | Noted that the brief and the refinement worded T-268 differently |
| `s7-writer` | T-279 (1), T-284 part 1, T-280 and the changelog (3 points, all merged in M7) | 0 / 1 Info (masking not named, T-279); the old sentence also stood in two more places, found by a reviewer | Corrected its own test note when a mutant survived; lesson: a command chain ending in a commit commits after a failed lint |
| `s7-sec` | Four rulings; five golden commits with hashes; reads of every code branch (about a dozen reads); the gate records; the SR-23 clause; closing-read wording fixes | 4 Info from the closing read, all in its own texts; none above | The CloneHandle sentence that overstated "every value is an argument" (old text), sent with the golden |
| `s7-reader` | The closing read of the whole diff | none | none |
| `s7-qa` | Second read of the corpus; the audit is done (R29, R30) | not applicable | none seen |
| `s7-mgr` | The delivery review (eight changes accepted, R14); the 520 permission combinations; found the untested equality and the hidden warning | not applicable | none seen |
| `s7-pm` | The technical plan; four small differences from the PO listed | records error (the T-272 sizing) closed by R2 | none seen |
| `s7-po` | The refinement with the RA-37 ruling and the Sprint 3 evidence; backlog rows; statuses corrected under R27 | statuses fixed after the closing read | none seen |
| `s7-sm` (me) | Planning, record corrections, four dailies, these drafts | the Sprint 6 count and the "check not run" line were mine, corrected | Reported both |

Not for the ratings: S7C-1 (an equality the sprint did not need) came from a line in the Senior Manager's brief for T-282.1 (R22 withdraws the line); the developer followed the brief. It is process feedback, in the retro.
