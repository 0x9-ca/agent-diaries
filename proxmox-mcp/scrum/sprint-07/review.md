# Sprint 7 review

Written 2026-12-16 by the Scrum Master from the dailies, the s7 diaries and `rulings.md`. Facts only; "not verified" marks what I did not read or re-run. Open at the close: the pull request to `main` from `sprint-7` (00c32f2) is open, waiting for the user to merge it. QA's audit is done (R29, R30; rows T-286 to T-289).

Goal met: **yes**. 1.3.0 was cut from the reviewed Sprint 6 content (tag `v1.3.0`, PyPI files equal our build, R28). The Low and Info follow-ups of the Sprint 6 review are built, merged to `sprint-7` and read by someone other than their author. T-280 and the changelog close-out are merged in batch M7; the release question for 1.4.0 and the pull request to `main` are the user's.

## Counting rule used
RA-37 as ruled in R1: an open Low or Info finding with a backlog row does not hold its story back; a story is held only by an open Medium or High, an open before-the-tag item at the sprint's merge to `main`, or a Low or Info finding that shows one of its own acceptance lines unmet. A story counts when merged. **The literal rule gives the same figure this sprint**: every finding raised against a story was fixed in its own branch, and the only open items are tickets about something else (T-285, Low, older than this sprint; HD-16 and AC-03 wait for T-280 itself).

## Story by story (committed 25)
| Story | Pts | Merged | Evidence | Counted |
|-------|-----|--------|----------|---------|
| Track A, 1.3.0 | 1 | yes, to `main` by the owner (PR 12); tag `v1.3.0` | final gate on 286feea rc=0 (16018 passed, 66 skipped); release workflow green; post-publish check R28 | **1** |
| T-281 clone descriptions | 1 | M2, 75f9bec | surface golden 498ae65; gate rc=0 (16110 passed) | **1** |
| T-276 clone pre-check tests | 2 | M2 | same gate; the recorded surviving mutant no longer existed, what the code reads today is pinned | **2** |
| T-275.1 free-number answer | 2 | M2 | R7, R19; audit outcome moves from denied to error, named in the notes (R26) | **2** |
| T-274 registry key and fuzz | 3 | M3, 6c6c83e | registry golden e6e7d29; gate rc=0 (16209 passed) | **3** |
| T-273 output shaping | 3 | M4, 0d6bfcb | output golden f72b6a3; two findings (S7O-1 Low, S7O-2 Info) fixed in branch (R21); gate rc=0 (16393 passed) | **3** |
| T-275.2 hygiene | 2 | lists in M3, guard in M4 | guard shown dead by an equivalent mutant; constant-zero fields kept and pinned (R6) | **2** |
| T-277 test hardening | 3 | (b), (c) in M1 50d9cbc; (a) in M5 37115b1 | gate rc=0 (16137, 16671 passed); two walls on the digest field found when the first mutants survived | **3** |
| T-283 reference check | 2 | M1 | script runs in `make check`; two quoted old pointers counted, not hidden | **2** |
| T-282.1 start-up warning | 2 | M4 | S7C-1 and S7C-2 (Low), S7C-3 (Info) fixed in 26d1cd1; signed e7eb7bc | **2** |
| T-279 cut-length sentence | 1 | M5 | each clause checked against the code and pinned | **1** |
| T-284 docs close-out | 2 | part 1 in M6 403eccc; changelog half in M7 (`s7-docs3` ab0345c) | M7 gate rc=0 | **2** |
| T-280 release verification | 1 | M7 (`s7-docs3` ab0345c) | the check ran on 1.3.0 (R28); the documented commands pin repository, workflow and tag | **1** |
| T-272 | 0 | closed at 0 (R2) | the test exists | 0 |

**Counted 25 of 25** under the RA-37 rule (Track A merged to `main` by the owner; the other 24 points merged to `sprint-7`). The literal rule gives the same figure. Stretch merged and kept apart (not in the 25): T-271 1, T-254 1, T-268 1 (the T-268 filter was narrowed by R25 after the Manager found it hid a warning next to an unrelated refusal). Reserve (4): used, unpointed, for the review fixes, the second and third output goldens, the S7O-3 wording branch and the T-268 tests. Sizing basis for Sprint 8: counted 36, 24, then this figure; the last three counted figures are 36, 24 and 25 (average 28).

## Security gate
Verdict: **PASS** (the Security Engineer's record `docs/security/reviews/sprint-07-gate.md` at dffe781). She names two limits: the Sprint 7 changes were not run on a live node (no lab window), and there was one security reader during the build (the closing read is a second, fresh reader). Every code branch was read and passed; no High, no Medium. The Low findings (S7O-1, S7C-1, S7C-2) were fixed the same day in the branch; Info findings were tests or wording. Closing read (fresh context, whole diff a7c404b to 37115b1): no High, Medium or Low, four Info on wording, handled (R26, R27). One Low carried as a ticket: T-285 (R20). AC-04 settled by the owner's D8 answer. HD-16 and AC-03 close with T-280.
Goldens (one commit each, Security): surface 498ae65; registry e6e7d29; output f72b6a3, bb23767, 42dc39b. Hash checks by the integrator at each batch (as reported).

## Checks (as reported, not re-run)
Batch gates rc=0: M1 16137, M2 16110, M3 16209, M4 16393, M5 16671, M6 16672 passed, 66 skipped each; M7 (tip `sprint-7` 00c32f2: `s7-docs3` ab0345c, `s7-tests2` 5349255, `s7-gate-record4` dffe781, `s7-backlog3` c1841fe, no conflict) rc=0, 16669 passed, 66 skipped, coverage 99%, 212.30 s; `make repro`, `make build`, `make sbom`, `make audit-canary` rc=0 (three tests fewer than M6: one duplicate of four cases removed in `s7-tests2`, one release-docs test replaced by two); final gate on the tagged commit 286feea rc=0 (16018 passed). Test run time 215.67 s at 4 workers (M5) and 212.30 s (M7), over the soft 180 s budget (D-31); T-286 carries it. Four daily records (RA-12 met). Lab: no window, none asked.

## User and owner decisions of the sprint
O1 release 1.3.0 now; O2 warn at start-up, refuse only in a major (T-282.1); owner merged PR 12 and 1.3.0 is published. Rulings R1 to R28 in `rulings.md`.

## Not done and why
T-253 not started (R18; Security's queue was never empty). T-278, T-282.2, T-258.2, T-263.x left out as planned. T-285 raised (Low, not this sprint).

## Not verified by me
The Security Engineer's full finding list (I counted from the diaries); every rc and count is as reported to me. The merge to `main` came after this review was written: merged by the user as 61e7267 (pull request 13), CI green.

## Backlog changes
T-285 added (R20); T-283 and the splits added by the PO; statuses corrected under R27 (PO).
