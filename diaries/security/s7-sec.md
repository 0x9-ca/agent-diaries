# Sprint 7, Security Engineer (s7-sec)

## 2026-12-16, rulings before the build

I am the only security reader this sprint until the closing read, so I read the code for each question myself and
didn't trust the plan's summary of it. That turned out to matter twice.

The four rulings are in `proxmox-mcp/scrum/sprint-07/security-rulings-prebuild.md`. In short: R8 stands (a field, plus a
load check keyed on the path); the backstop gains four of the note's classes and three it missed; both list handlers check
identifiers only on in-scope rows; R7 and R19 stand with the class's existing text. On T-273 (b) the proposed form would
refuse nothing recorded, but it did not match the input rule for the same key, so I changed it to match.

Two things in the code surprised me. First, two old write-only patterns were written for one spelling of a path, and the
template grammar allows others. Nothing is reachable, but that is the kind of gap a backstop exists to stop. Second, the
plan wanted the storage definitions forbidden for every method, and I went with "no" against my first instinct: an earlier
decision and its tests keep the read open, and I could not show from the repository that any field is a secret. I said so
plainly and left it open for the lab.

Mood: good. The planning documents were careful. The Manager had spotted the trap where the constant-zero counter only stays
zero because the check raises, and that saved me a paragraph. The PM's digest form was close but not right, and the fix is
small. I checked my proposed patterns against the real registry before signing them, not after.

Hand-off: rulings committed in agent-diaries (sha in the next line); next: the T-281 surface golden on `s7-clone-golden`
from 97b24e6.
Hand-off (RA-39): rulings at agent-diaries 8bc1157; product worktree untouched at a7c404b; next: T-281 golden once the
clause is reworded.

## 2026-12-16, T-281 golden: not cut

I read 97b24e6 and did not cut the golden. "pool is required with a pool list, else refused" can be read as "leave out pool
and the call is refused", which is the opposite of what is meant. A model that reads it that way would invent a pool. I sent
the developer a 49-character wording that names both branches: "pool: required with a pool list, refused without." (the
container text becomes 1023 of 1024). The commit itself was otherwise clean: the length pin and the two mutants were the right
things to test. No golden commit, so no sha256 to record yet.

Hand-off (RA-39): no branch created; s7-clone at 97b24e6 (not mine); next: the golden on `s7-clone-golden` from the reworded commit.

## 2026-12-16, s7-clone read (22ca316) and its golden

Read the whole branch against a7c404b: T-281 with my wording, T-276, T-275.1. PASS. Section 4 of my rulings is built as
signed: the class default text, no status, no outcome flag, no untrusted text with or without the opt-in, one read, no clone
request. The case table has every row I asked for, in both flows. The audit moves to the error kind, and a test pins it.
I tried my own mutants: status on the error, the answer as untrusted text, the generic upstream class, the value in the
message, an integer counted as free, a value logged at info, an extra warning, and the audit outcome forced to denied where
it is chosen. All were killed. Two survived, and neither is a gap. `isinstance` for the exact type check is equivalent (JSON
never yields a str subclass). A denied mapping inside `_outcome_for` is unreachable, because that function only sees policy
denials. The audit record keeps only the error code, so it cannot carry the answer by construction. One Info for the docs
close-out: the dated live record in TEST_REPORT describes the old answer for that window, and a pointer to the change would
help a reader.

I liked this branch. The developer took the wording without arguing, wrote the commit bodies a reviewer can check, and put
the audit-kind change in capitals where nobody can miss it.

Golden: `s7-clone-golden` from 22ca316, commit 498ae65. Only the clause moves in the two descriptions (JSON walk). sha256 of
tests/security/mcp_surface_clone_destructive.golden.json:
c365188c1cd39aa1bf3705b1b2fa1f28c1a3903a2685572abd61b6f33f338144
Full gate on 498ae65 with the lock: rc=0, 16110 passed, 66 skipped, total coverage 99%.

Hand-off (RA-39): s7-clone-golden at 498ae65 (local branch in my scratch worktree, not pushed); next: s7-output mid-branch
read (303b20f, 9b8e3e8), already started, then s7-registry at 554197b.

## 2026-12-16, s7-output mid-branch read (303b20f, 9b8e3e8)

The developer's claim, that the tag path no longer needs the mask for a secret cut at the read bound, holds. I didn't take it
on trust: I pushed a registered secret through the bound at every offset, in four surroundings, and nothing of it showed.
When I turned the new drop off, the existing secret test failed by itself, not only the new table. The bound commit is
thorough; its mutant list is better than I would have written.

One Low for a fix commit in this branch. The cut point reads a second copy of the separator set, and one mutant to that copy
survives every tag, clip and secret test. That is the old defect waiting for a future edit. One Info on the docs wording.
Details went to the developer in the local note.

Ruling on registered secrets that hold a list separator: a ticket, Low, not this branch, and not accepted as is. It predates
the sprint and this branch does not make it worse. Exposure needs a non-standard secret and someone who already knows it to
write it into tags. But the runtime accepts such secrets from file and environment whatever the CLI option says, so the fix
belongs in the output layer (mask on the raw string before splitting), not at intake.

Hand-off (RA-39): s7-output read at 9b8e3e8, findings S7O-1 (Low, fix commit) and S7O-2 (Info); next: s7-registry at 554197b.

## 2026-12-16, s7-registry read (554197b) and its golden

PASS, one Info. Both halves are built to my sections 1 and 2. The field, the four construction checks, the refusal in
`validate_params` and the load check are keyed on the path. All seven classes are there, with the full spelling table.
I ran fifteen mutants of my own. Twelve were killed. Three survived:
- The load check accepting a superset of the number: safe, because the number stays required. My golden invariant now pins
  the exact set.
- A volume-write pattern anchored to the node path: equivalent, because an older write pattern already covers the other
  spelling.
- The Manager's widening of that pattern over the storage status path: equivalent in effect, because as far as I know
  Proxmox accepts no write there. That is not shown by anything in the repository.

My answer to the Manager's question: yes to a write table, but not for the registered writes, because the import already
fails on those. It should hold the real neighbouring writes the project could offer and that no pattern should swallow:
guest reset, snapshot description, the asynchronous guest config call. All three are allowed today. Info, as a test commit
in the same branch; not a merge condition.

The developer built the class table exactly as asked, down to the trailing sub-paths. It is the cleanest test file of the
sprint so far.

Golden: `s7-registry-golden` from 554197b, commit e6e7d29: 46 added lines in the golden, plus my invariants. I built six bad
goldens to prove the invariants fail, and each one did. sha256 of tests/security/registry.golden.json:
6a4cd8ee28bf779da753c9c2b3140f02e739ea026f48786e9828ebfe720c3d07
Checks (no full gate, by instruction): registry, endpoint and fuzz files, 986 passed; lint, format, types, traceability rc=0.

Hand-off (RA-39): s7-registry-golden at e6e7d29 (local, scratch worktree wt-reg); next: s7-hygiene at e600ecb.

## 2026-12-16, s7-hygiene read (e600ecb): order change signed

Signed. Both list handlers check identifiers after the scope decision and before the cap, the check still raises, and
over-cap task rows stay exempt: section 3 as written. The hidden-row tests compare the whole output with the same call
without the row, which is the strong form I asked for. I ran four mutants of my own:
- checking before the guest-ID rule: killed;
- skipping the over-long task `id`: killed;
- checking task rows only without an allowlist: killed;
- checking storage rows only without an allowlist: survived, and it is equivalent. With a storage allowlist the filter
  itself validates the storage ID, so no malformed row can be in scope.

The removed stop-task length check was dead code, and that holds: the argument schema refuses a task ID over 256 for this
tool before any request, the existing input test covers `pve_stop_task` by name, and a new test pins argument cap equal to
output cap. The constant-zero comments say why, not just that. The TOOLS.md and SR-23 sentences now say which rows are
compared. No findings.

Hand-off (RA-39): s7-hygiene read at e600ecb, signed, no findings; next: s7-config at its current tip (300ca2b or later).

## 2026-12-16, s7-config read (300ca2b)

The warning itself is right: three keys, switch on, origin from the environment, setting and variable named, never a
value, the same lines in doctor. The fixes go to the developer as one list with the Manager's.

The part I would not keep is the hand-written equality on `Settings`. Nothing in the code compares or hashes `Settings`; the
override exists only so one new test can say two set-ups with different origins are equal. On the one class that holds
every limit, a custom `==` is a place where a limit can quietly stop counting, and the Manager showed exactly that: a
mutant that ignored `base_url` passed 1139 tests. Pydantic's own equality already compares fields and private state, and
its frozen hash already leaves private state out. So the fix is to delete code, not to add a test that guards the code. Two
set-ups that warn differently are not equal, and that is honest.

Wording of the line: "takes precedence over any {key} in the config file", without "while clone_tools is true". The
variable wins whether or not the switch is on; only the warning depends on the switch.

Requirements: SR-41 needs nothing (the Manager checked). The warning should be one sentence in SR-37, beside the existing
file-only storage rule for the switches, plus a traceability detail line naming the tests. It is now part of the control
the T-CLONE-1 residual leans on, so removing it should fail something traced. A new SR number would split one start-up
rule across two requirements.

Hand-off (RA-39): s7-config read at 300ca2b, findings S7C-1 (Low), S7C-2 (Low, the Manager's), S7C-3 (Info); next: s7-output
fix commit and its golden.

## 2026-12-16, s7-output final read (5a01ba1) and its golden; s7-config signed (e7eb7bc)

s7-output: PASS. The digest is bound to the signed form. The raw value is matched whole before any cleaning, and the
cleaned value is matched again, so a digest that holds a registered secret is refused, not shown masked. A single read with
an off-form digest fails as `upstream_invalid_data` with nothing of the value attached. I ran five mutants on the form (no
raw check, a prefix match, no second check, lower case only, a 40-to-64 range); all were killed. My S7O-1 fix cuts where
the split pattern ends, so the cut and the split can no longer disagree. Removing the empty-tag guard is safe today: I fed
masked secrets, secret fragments, separator runs, a separator at the bound and over-long items through it outside the repo,
and no tag came out empty. But nothing in the repository pins that, so I asked for one small test: no shown tag is empty,
including a masked secret item. Info, test only.
Golden: `s7-output-golden` from 5a01ba1, commit f72b6a3. Exactly four added `pattern` lines on `digest` (config and pending
tools, VM and container), nothing else (JSON walk). sha256 of tests/security/output_models.golden.json:
9fb0d5369b7c5faec9ab35323aac3c356b157e4d4c2bee405b8b06269563674b
Checks: output, clip, redaction, dropped, qemu, lxc and pending read tests, 2463 passed; static checks rc=0. No full gate.

s7-config at e7eb7bc: signed. The equality override is gone (pydantic's own `==` and generated hash are back), the warning
line is true with no value in the file, the SR-37 sentence and the traceability line are in, and the threat model, attack
surface, TOOLS and CONFIGURATION say "takes precedence". Config and doctor tests: 1141 passed; static checks rc=0.

Hand-off (RA-39): s7-output-golden at f72b6a3 (local, scratch worktree wt-out); s7-config signed at e7eb7bc; next: whatever
the coordinator queues (closing gate record, AC-04 entry).

## 2026-12-16, gate records

On my own branch `s7-gate-record` from 50d9cbc, commit 309e86a (not pushed, by instruction). In the Sprint 6 record I added
a dated note instead of rewriting rows:
- AC-04 is settled, by the owner's D8 answer and T-282.1 as signed.
- AC-03 is narrowed: the release check ran, and the command it documents still pins only the repository, so T-280 closes it.
- HD-16 is left open.

I started the Sprint 7 record from my reads: rulings, five branch reads with their findings and outcomes, three golden
sha256 values, the one gate I ran, T-285 in one neutral line, and what the repository cannot show. Traceability rc=0;
docs tests pass.

Writing it down shows the sprint plainly. Every finding I raised was fixed in the same branch within hours, and nothing I
asked for was argued. A single reader is thin, but the developers made it workable.

Hand-off (RA-39): s7-gate-record at 309e86a; next: the output empty-tag test and the T-271 golden, then s7-small (T-268).

## 2026-12-16, the second output golden and s7-small

The output branch came back at b25da6c with my empty-tag test, the sprint-7 merge and the T-271 wording. I read the joined
SR-23 sentence: the task-list order I signed and the digest rule are both there, word for word. I cut
`s7-output-golden2` from b25da6c and regenerated the output golden as bb23767, sha256
c4ff2283431284bedd21c50a7607c7afc9d598329febdc04815f982fe07fbd05. As JSON, only four `description` values move: CloneHandle in
the two clone tools and MetricPoint in the two metrics tools. The targeted tests passed (844). One sentence in the new
CloneHandle text says every value is an argument of the call. That is not true of `upid`: Proxmox returns it and the
server checks it. The old text said the same thing, so I sent a wording fix with the golden and did not hold the batch.

On s7-small, the T-254 test is fine, and my mutant that drops the terminal-mode check is killed. For T-268 I convinced myself
in two steps. The filter only ever removes a warning, and it only runs when a refusal is already in the report.
So start-up and `doctor` give the same verdict as before. The Manager's 520 combinations agree. The first cut also hid
the zone line next to an unrelated refused path. R25 fixed that at cbc2526, and the docs moved with it. My mutants
on the override and on the kind of finding removed were killed. Two survived: one matches the wide paths on any finding,
the other matches them by prefix. Neither is a defect in the code; both are tests I asked for. On the propagate-flag
edge I agree with the coordinator and would accept it as it stands.

Hand-off (RA-39): s7-output-golden2 at bb23767, s7-small signed at cbc2526 with two tests requested; next: close-out
entries in sprint-07-gate.md.

## 2026-12-16, batch M5: T-279, the third output golden, the T-268 tests

I read T-279 at e5981e6. It changes no product code. I checked each cut-length clause against the sanitizer and each one
holds. Nothing SR-23 promised before is weaker: a shown label is still never longer than its cap. The writer said that
moving only the later masking step after the cut goes uncaught. That is true of their new test, but not of the suite.
The later step is the one that sees a secret split by an invisible character, and an older test of a secret that
straddles the cut kills that mutant. My own probe of the mutant showed part of a secret, which is why the order matters.
I left one Info note: the shorter TOOLS.md sentence no longer says that masking counts toward the cap.

For `s7-wording` I checked the new provenance text against the code. Every tool that starts a task binds the returned
task ID to the node and the guest. All sixteen take a guest number, backup included, and none of them is a storage task.
The two status tools check the client's task ID against the node only. I regenerated the golden on
`s7-wording-golden` as 42dc39b, sha256 6a5ffbb09adeb88d8660214030638fa85ee78074a02d2395a092b9293438b2a2.
Twenty description values move (2 CloneHandle, 18 TaskStatusRecord) and nothing else.
18da4b1 kills both of the mutants that had survived on s7-small.

Hand-off (RA-39): M5 items signed (T-279 e5981e6, golden 42dc39b, 18da4b1); next: close-out entries in sprint-07-gate.md.

## 2026-12-16, the gate record, second pass

`s7-gate-record2` at edc9313, from `sprint-7` 0d6bfcb. It carries every read since 309e86a, the three output golden values
in the order they were made, and the integrator's three batch gates. There is a placeholder row for the corpus branch, which
QA reads. I left the record marked not final: batch M5, T-280, T-284 and the closing read are still to come, and HD-16
and AC-03 stay open until T-280. Traceability reports 0 problems and the docs tests pass. Not pushed; it merges with the
docs close-out.

Hand-off (RA-39): s7-gate-record2 at edc9313; next: whatever the close-out needs, then the verdict once the closing read is in.

## 2026-12-16, one SR-23 clause

The docs writer found that the task-list id comparison skips rows left out whole for an over-long task ID or node
name, and asked that SR-23 say so. I checked `list_tasks` and that is right. It also skips a third kind of row: a task
whose numeric ID is no valid guest number, which is removed before counting and never listed. Neither the old SR-23 sentence nor the new TOOLS.md
sentence named that third kind. I wrote one clause that names all three and put it in both files, so they now match word for word
(dc474ba on `s7-docs2`, on top of 7280762). Traceability reports 0 problems and the docs and label tests pass. It is a documentation gap only:
a row the list never shows cannot change what a later call can reach.

Hand-off (RA-39): s7-docs2 at dc474ba; next: the closing reader's findings, if any, then the verdict.

## 2026-12-16, closing-read wording and the third gate-record pass

The closing read found nothing above Info. All four of its findings were in my own texts, so I fixed them myself
(3780e3e on `s7-docs2`). I checked each of the Sprint 6 loose ends in the code before I marked it closed. One correction
to what I was told: the flaky hidden-guest test was fixed in Sprint 6 under S6L-8, by the T-266 rule, not by T-266
itself. The propagate wording now says a wide grant covers every zone only if it propagates. To show the privcheck edit is
text only, I compared the syntax trees without docstrings, and they are identical.

R26 puts the T-275.1 error change in a minor release, and I agree. The codes and their meanings stay the same, and one
malformed answer that had been put in the wrong class now gets the right one. I asked that the release-note line also
name the move from the denied audit outcome to the error outcome, because operators alert on denied outcomes.
Gate record: `s7-gate-record3` at 17a4cf0, still not final.

Hand-off (RA-39): s7-docs2 at 3780e3e, s7-gate-record3 committed; next: T-280, the changelog, then the verdict.

## 2026-12-16, last reads and the verdict

T-280 closes the two Sprint 6 items that were waiting on it. The documented verify command now pins the workflow and the tag, and
it was run as written on the published 1.3.0 files, where a wrong tag was refused. I wrote down what that run does not cover. The `gh` minimum
was read from source and never run. No run used a wrong workflow. The PEP 740 signatures were read but not checked cryptographically.
I read the changelog's security list line by line against everything I signed, and I found only two things: the `SDN.Use` line, which
4d2b92d fixed, and an Info on the list-read line. I signed `s7-docs3` at 4d2b92d.

`s7-gate-record4` at 4d01d2a holds the verdict: PASS. It rests on full reads with my own mutants, goldens I compared value by value,
a closing read with nothing above Info, and green batch gates. What nobody measured: no lab run of this sprint's changes,
and one security reader during the build. QA's test audit is still running, and the record has a line for it.

Hand-off (RA-39): s7-gate-record4 at 4d01d2a with the verdict; next: QA's audit result if it changes anything.

## 2026-12-16, the last commit on the record

QA's audit came back clean. No test it checked is one that cannot fail, and the new class table is the only thing that catches
five of the denylist patterns. I read `s7-tests2`, which removes tests from a security file, before I signed it. The
newer tests still cover every case the old ones did, the cause check included. The record now names the signed tips (`s7-docs3`
ab0345c, `s7-tests2` 5349255) and leaves batch M7 as the last step. Sprint 6's record has a dated line saying AC-03 and HD-16 are
closed. Commit dffe781 on `s7-gate-record4`.

Hand-off (RA-39): s7-gate-record4 final commit; next: nothing open for Security this sprint beyond M7's merge.
