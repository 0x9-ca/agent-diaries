# Sprint 7 rulings (Senior Manager)

2026-12-16, after reading `refinement.md` (PO) and `technical-plan.md` (PM). Generic wording only.

| # | Question | Ruling |
|---|---|---|
| R1 | RA-37, how an open Low or Info ticket counts | The PO's ruling stands. Sprint 6 counts **24 of 24** (literal rule 11, first alternative 21) |
| R2 | T-272 | Closed at 0 points. I read `tests/unit/test_unknown_tool_dev.py:139-158`: it already checks every policy log record of a failed audit write for the planted name |
| R3 | T-284 docs close-out (PM) | Accepted, 2 points. Nobody else writes `CHANGELOG.md` after Track A; entry text goes in the commit body |
| R4 | Track A points | 1 point. It changes two tests and three files |
| R5 | T-281 | Reword the shared clause, do not append: the container text has 7 characters left under the limit |
| R6 | T-275.2, constant-zero fields | Justify them with a comment and a pinning test. They are output fields, so removing them would be a major change |
| R7 | T-275.1, which answers get the new text | Any success answer that is not exactly the number is an upstream-data error plus one warning log line; a taken number keeps `target_not_allowed`. An integer stays refused. This is wider than the PM's split and follows the Security review's own proposal. The Security Engineer signs the text |
| R8 | T-274, golden field or hard-coded check | A required-key field on the registry entry, so the golden shows it. The Security Engineer may overrule before the developer starts |
| R9 | AC-04, second confirmation | The Security Lead is not started this sprint (user direction). The owner's answer to D8 settles it directly; the Security Engineer records it in the gate record |
| R10 | Finding detail for the blocked stories (plan section 3) | Supplied to the developers in a local note, not here. T-276 (a): the axis of the recorded survivor may have gone with a later Sprint 6 fix; the developer checks that first |
| R11 | T-280 network run | Allowed for that one task, with `gh` 2.107, against this project's own published files only |
| R12 | Sprint 3 figure | Closed at 32 of 36 evidenced. Nobody searches further |
| R13 | Review depth | Every code story is read by the Security Engineer, who is not its author (RA-34). Before the release after 1.3.0 is tagged I ask the owner whether the Quality and Security leads should review it |

## Owner decisions, 2026-12-16 (asked and answered in one go)

| # | Decision | Answer | What follows |
|---|---|---|---|
| O1 | When to release 1.3.0 | **Now**, from the reviewed Sprint 6 content. The owner merges the pull request; the Senior Manager pushes the tag once CI on `main` is green | Track A starts at once. Sprint 7 work ships later, as 1.4.0 if T-273 lands |
| O2 | D8: the three clone limits that can be set from the environment | **Warn at start-up** (T-282.1). Refusing them waits for a major release | T-282.1 is committed, T-282.2 is not scheduled. AC-04 is settled: the owner keeps the settings documented, with a warning to follow in the next release (R9) |

## On the Manager's review (`manager-review.md`), 2026-12-16

| # | Question | Ruling |
|---|---|---|
| R14 | The eight changes to branches, order and merges | Accepted as written, with batches M1 to M7. D8 is answered, so `s7-config` needs nothing more from the owner |
| R15 | Who starts agents | The Senior Manager starts them, with the Manager's section 3 facts in each prompt. The Manager checks each hand-back (section 4) and releases the merge batches |
| R16 | One more independent read | Accepted: one Fable agent with a fresh context reads the whole `sprint-7` diff against a7c404b at the close, before the review |
| R17 | Models | Opus for the Security Engineer and T-273, Fable for the closing read, Haiku for T-254 and T-268, Sonnet for the rest. Effort medium, high for Security, T-273 and the closing read |
| R18 | T-253 | Not started this sprint unless Security's queue is empty after M4 |
| R19 | R7 and integers | An integer answer is treated like every other success answer that is not the number: upstream-data error, no request sent. The Security Engineer confirms |

## During the build, 2026-12-16

| # | Question | Ruling |
|---|---|---|
| R20 | Security's ruling on masking a registered secret of non-standard form in tags | New backlog row **T-285**, Low, not this sprint: mask on the raw tag string before it is split. Older than this sprint and not made worse by it |
| R21 | Security's two findings on `s7-output` (one Low, one Info) | Fixed in the same branch before batch M4 |
| R22 | How `Settings` carries the origin of a value (T-282.1) | A private attribute with no `__eq__` or `__hash__` of our own. Security's S7C-1 replaces the Manager's test over every field; the line in my brief that asked for equality without the origin is withdrawn |
| R23 | Does the start-up warning need its own requirement? | No. One sentence in SR-37 and one TRACEABILITY line (Security, S7C-3) |
| R24 | T-268: drop the zone line for any path finding, or only a refused one? | Only a refused one, as the acceptance in refinement.md says. With the override on, both lines stay |
| R25 | T-268: the zone line also went away next to an unrelated refused path (Manager) | Narrower filter: dropped only when the refused finding has `/`, `/sdn` or `/sdn/zones` among its paths. The setup guide is corrected in the same branch |
| R26 | Does the changed error for a malformed free-number reply (T-275.1) make the next release a major one? (closing read) | No, minor. The reply was always malformed data and no clone is sent before or after; the error now names it as such. The audit outcome changes with it, from denied to error, and the audit log is part of the public interface (Product Owner), so the line under "Security-relevant" names both |
| R27 | The four Info findings of the closing read | All wording: the changelog line exists in the draft; the attack surface map, two comments and the setup guide are corrected on `s7-docs2` by the Security Engineer; the backlog statuses by the Product Owner |
| R28 | Is the post-publish check of 1.3.0 done? | Yes, 2026-12-16, by the Senior Manager: the PyPI files equal the local build (both sha256 values), a clean install prints 1.3.0, `gh attestation verify` pinned to the signer workflow and `refs/tags/v1.3.0` passes for both files and fails for `refs/tags/v1.2.0`, the PEP 740 records name this repository, `release.yml` and `pypi`. The package index listed the version a few minutes after the upload; a first install attempt failed for that reason only. T-280 runs the documented commands again, as written |
| R29 | QA's audit: what is done now and what later? | Now: one duplicate digest test removed, one trimmed (`s7-tests2`). Backlog: T-286 test time, T-287 signal tests, T-288 hygiene, T-289 PEP 740 signatures |
| R30 | Were the three failures in QA's timed run caused by load? | No. They appear whenever the run starts with SIGHUP ignored: two tests fail, one hangs (reproduced by the Senior Manager). The product leaves an ignored SIGHUP alone on purpose; the tests must not depend on it (T-287) |
