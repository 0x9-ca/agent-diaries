# Sprint 6 review

Written 2026-12-16 by the Scrum Master from the sprint records, the agent diaries, the Security gate record (`docs/security/reviews/sprint-06-gate.md` on `sprint-6`, final pass, verdict PASS WITH CONDITIONS), the close verification and `git log origin/sprint-6` (tip e5d0aec). Facts only. Anything I did not read or re-run is marked "not verified". Return codes are as the agents and the gate record report them; I did not run a gate.

Goal met: **mostly**. The clip half of output scoping, the `dropped` count, the task ID input limit, the renewed backup check and the clone free-number pre-check are built, merged to `sprint-6` and reviewed. The hidden-guest occupancy finding (S6L-1) is closed only in the sense the owner decided; a remainder is documented and accepted by the owner. No tag, PR or release was made (as planned). The 1.3.0 candidate is on `sprint-6`; version number and date are still open.

## Story by story (committed 24)
Counting rule given for the close: a story whose Security finding was open at close counts as not Done unless closed. I applied it literally, mapping each finding to a story by the "Area" column of the gate record. The PO owns acceptance and may rule otherwise; the alternative is shown under the table.

| Story | Pts | Merged | Open finding or gap at close | Counted |
|-------|-----|--------|------------------------------|---------|
| T-256.2a clip design note | 2 | yes (note signed, 17 conditions) | none; the signed cap condition that was only in a diary is closed (S6L-3) | **2** |
| T-256.2b clip half (caps, tag class, marker) | 5 | yes | S6L-4 and HD-07 (a cut tag case), QT-S6-06 (a size bound not pinned): Low, ticket | 0 |
| T-258.1 create-backup renewed check | 2 | yes | AC-02 (renewed check untested in the most common set-up and with wait): Low, ticket | 0 |
| T-256.1 `dropped` count on ten list outputs | 2 | yes | none mapped to it; docs gap HD-08 closed | **2** |
| T-267.1 live check of the free-number read | 2 | table done in the one lab window (Block A, both versions, five identities, three repeats each) | none mapped to it; the live-lead diary lists what it could not verify (a real 5xx read, 9.3 maxima). QT-S6-09 (no repeatable live test) is a ticket and I did not map it here | **2** |
| T-267 clone pre-check, either kind | 3 | yes, after the table; Block B re-checked the first build (sha 367a478), not the final rule | S6L-1 (Medium) closed by the owner's decision, remainder accepted by the owner; S6L-7, QT-S6-05, QT-S6-12, QS6-LIVE-3, QS6-LIVE-4, AC-04: Low or Info, ticket | 0 |
| T-256.3 UPID input limit | 2 | yes | none | **2** |
| T-266 fuzz assertion hardening | 1 | yes | none | **1** |
| T-269 backlog and release-checklist hygiene | 2 | yes | HD-11 closed; two backlog corrections owed (a done item still listed in T-279, rows for SCV-3 and AC-04) | **2** (with the two corrections owed) |
| T-255 attestation and PEP 740 check | 1 | docs only (4 lines in `TEST_REPORT.md`) | The check itself was not run (needs `gh` 2.49 or newer; HD-16, AC-03 open, Low, ticket) | 0 |
| T-270 docs close-out | 2 | yes | Three docs corrections open before the tag (SCV-1, SCV-2, Known-limits line); AC-06 open | 0 |

**Counted 11 of 24** under the literal rule (T-256.2a 2, T-256.1 2, T-267.1 2, T-256.3 2, T-266 1, T-269 2). **Merged 24 of 24** in the sense that every story has its change on `sprint-6` (T-267.1 is a lab table; T-255 is merged as a docs line without the check run).
Alternative for the PO: if open Low and Info tickets with a backlog row are not held against a story, only the before-the-tag gaps count, and the figure is **21** (24 minus T-255 1, T-270 2). I do not choose between them; the velocity row carries 11 and names the 21.
Not verified: the mapping of a finding to a story is mine from the "Area" column; a finding may belong to a story I did not link it to.

Points that were not counted are not lost work: nothing is reverted, and the open items have backlog rows T-273 to T-280 (gate record section 6, item 3, with two corrections owed).

## Reserve and unplanned (reserve of 6, unpointed)
- Security and quality review by five reviewers (security, test, live, docs, critic) and the fix and re-verification cycle: eight fixes attempted, five merged after a second lead's re-check, three not closed on first re-check (QT-S6-01, QT-S6-03, HD-04), then closed at the close-out.
- Close-out work: the argument check for S6L-1 (five source lines, no golden), the `boot` and `cpu` cap rise to 256 (one golden, four lines, Security), second-reader tests, backlog rows, docs and the final gate record.
- Stretch (T-268, T-253, T-254): not started.

## Findings of the review
59 findings by five reviewers (about 51 distinct issues), **no High, 12 Medium**. Five were closed before the close started; at the final pass 28 are closed, 24 are tickets, 7 are accepted, none is open before the tag except three small docs and process items (gate record section 6). Of the 12 Medium: 11 closed with evidence; S6L-1 closed in the owner's sense (the set-up an argument check closes is shut in code and re-verified; the rest is documented and accepted by the owner, not by Security). Three Low findings were raised after the review (SCV-1 to SCV-3). Detail of open findings stays private.

## Lab
One window was planned and held (two single nodes, PVE 8.4 and PVE 9.3; block 0 caps gap check, block A the T-267.1 table, block B re-check of the first T-267 build): **0.7 node-hours used of 8 approved** (hard stop 9, read from the lab diary), torn down and swept the same day (confirmed by the Live Lead from the cloud's records). No second window: on 2026-12-16 the user declined any further one. Windows planned versus held (RA-31): planned 1, held 1. The order of Proxmox's own clone refusals and the free-number read behind a real intermediary are unmeasured; a Known-limits line is owed.

## User decisions of the sprint
D-D lab approval (8 node-hours, hard stop 9): given 2026-12-15. 2026-12-16: S6L-1, close the main set-up with an argument check and document the rest, do not revert T-267; next release is a minor (1.3.0, number and date the Senior Manager's, no tag now); no lab window (Known-limits line instead); `boot` and `cpu` caps at 256. D-A to D-C: the answers are not in the records I read; the work shows the marker-only clip (D-A), the `dropped` count built (D-B) and T-255 present (D-C). Not verified: the exact answers.

## Checks
- Gates: per the gate record, `make check PYTEST_WORKERS=4` rc=0 on `f147186` (16016 passed, 66 skipped) and rc=0 again on `94e1d25` (16017 passed, 66 skipped); `make repro` rc=0 (hashes identical), `make build` rc=0 (version string still 1.2.0), `make sbom` rc=0. Close-verification trial merges rc=0. One earlier unforced rc=2 in a clone test (a chance assertion, S6L-8), traced and fixed; see IMP-010.
- These runs are on the tip of `sprint-6`, not on the commit to be tagged; the merge to `main` and CI on `main` are not verified.
- Goldens: moved only by Security, one commit each (six surface goldens for T-256.3; output model golden for the clip half, for `dropped` and for the cap rise; registry golden for T-267). sha256 of the cap golden before and after as in the gate record. I did not recompute them.
- Test runtime: the final gate took 223 s at 4 workers, above the 180 s soft budget (D-31 makes it soft). QA lead: no new test takes 5 s.
- Daily records: two (`daily-01.md`, `daily-02.md`); RA-12 asks one per batch of reports, so it is partly met (the number of batches is not verified).

## Before the tag (from the gate record, owners named there)
1. Version and date: pyproject still 1.2.0, change notes headed Unreleased (Senior Manager).
2. Three docs corrections: clone check 6 wording (SCV-2), SR-41 pointer (SCV-1), Known-limits line for the unmeasured order of refusals and the intermediary (Docs).
3. Backlog corrections (PO): rows for SCV-3 and for closing AC-04 in code; drop the done HD-17 from T-279.
4. AC-04 confirmation by the Security Lead and the Senior Manager that the owner's "document the rest" covers the environment-settable bounds.
5. Final gate on the exact commit (`make check`, `make repro`, `make build`), CI green on `main` first (Integrator; QSec Manager reads).
6. After publishing: attestation and PEP 740 check with `gh` 2.49 or newer (Senior Manager; T-255, AC-03, HD-16).
One integrator note recorded in the close verification: an add/add conflict on `tests/tools/test_precheck_configurations.py` was resolved by keeping the argument-check version; its gate was rc=0 (integrator diary).

## Not verified by me
Every rc above is as reported. I did not re-run any gate, mutant or golden hash. Anything on a real node. The merge to `main`. The exact D-A to D-C answers. The finding-to-story mapping beyond the "Area" column.

## Manager performance data
Facts only, for the Senior Manager's ratings; the ratings are in `team/PERFORMANCE.md`.
- Delivery: 24 of 24 points have their change on the branch, 11 counted under the stated rule; no High finding; the final gate rc=0 twice; nothing pushed to `main`, no tag.
- Process hits: gates run in the foreground with an rc line in the integrator's diary for every merge (RA-27); goldens by Security one commit each; an unforced gate failure traced to its cause instead of rerun (RA-16).
- Process misses: the final form of the T-267 rule was changed after the lab window and never run live (a Known-limits line is owed); two Medium test holes reported fixed on a review branch were not closed on the tip; the review and the close were interrupted twice by usage limits (IMP-011); a flaky chance assertion failed a full gate once unforced (IMP-010); the two open docs pointers (SCV-1) repeated an older wrong pointer.

## Corrections (2026-12-16, SM, Sprint 7 planning; the text above is left as written)
- T-255 row and "Before the tag" item 6: the check **was run**. `docs/TEST_REPORT.md` lines 656-658 ("Release provenance check", 2026-12-15) records matching PyPI hashes and a passing `gh attestation verify` (gh 2.107, user-local) for all six files of 1.0.0, 1.1.0 and 1.2.0. Not done, and the report says so: no independent check of the PEP 740 signatures. T-255 is counted 1. HD-16 and AC-03 remain a Low ticket (T-280, remaining scope).
- "Not counted although merged": under the RA-37 ruling (Sprint 7 R1) the open Low and Info tickets do not hold their stories back. T-255 (1) and T-270 (2, its three before-the-tag docs items closed on `main`) count, as do T-256.2b (5), T-258.1 (2) and T-267 (3). **Counted 24 of 24.** The 11 and the 21 stay above as the literal and first-alternative figures.
- Checks: the merge to `main` is a7c404b (PR 11) and CI on it is green (Senior Manager, Sprint 7 README). "The merge to `main` and CI on `main` are not verified" no longer holds. The final gate on the exact commit to be tagged is still open (Track A).
