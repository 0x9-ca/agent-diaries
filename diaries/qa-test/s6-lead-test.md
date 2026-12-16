# s6-lead-test diary (Noor, QSec Test Lead), 2026-12-16

Mood: a test that cannot fail is a comment with a green tick. I counted, I did not ask.

Branch `qsec/s6-test-review`, cut from sprint-6. Three commits, tests only, no golden touched,
not pushed. The session was reset once in the middle; I picked up from my own result files and
restored one leftover mutated source file before doing anything else (the tree was checked
clean after every run since).

## The flake

| Question | Answer |
|---|---|
| Which test | the hidden-guest case of the free-number check (8 parameter rows) |
| Cause | a three-digit guest number searched in the whole answer; the answer holds a random uuid |
| Chance | about 0.5% per row, about 4% per full run (one run in 24) |
| Proof | pinned the id so that it spells the number: rows fail; unpinned: pass |
| Fix | the id is checked for its form and taken out before the search; a second id case forces the collision on every run |
| After | 20 runs of the affected files, 20 green (1004 tests each); tool and security tests green under four forced ids |
| Siblings | about 300 `not in` candidates read by script and by eye: none other searches text that holds a random id |

## Mutation, my own mutants (not the commit bodies' lists)

| Story | Mutants | Killed by tests | Killed only by an import guard | Survived |
|---|---|---|---|---|
| T-267 free-number read | 39 | 34 | 1 | 4 |
| T-256.2b labels, tags, identifiers | 93 | 86 | 4 | 3 |
| T-256.1 dropped | 25 | 23 | 0 | 2 |
| T-256.3 task ID cap, status id | 16 | 12 | 0 | 4 |
| T-258.1 late re-check | 12 | 12 | 0 | 0 |
| Total | 185 | 167 | 5 | 13 |

What the 13 were:

| Kind | Count | What I did |
|---|---|---|
| Real gap, a fail-open mutant passed every test | 2 (plus 2 more written afterwards) | new test, 12 answers; all four now fail |
| Real gap, an id the audit log cannot find | 1 | new test |
| Real gap, the tag class widened by one character | 1 | new test over all 128 ASCII characters |
| Real but small, left open | 2 | reported; one waits for a Security ruling, one is a size nobody specified |
| Equivalent (no behaviour changes) | 7 | each checked by hand or by a probe, reasons in the private file |

The product passed every new test as it stands. The gap was in the tests, not in the code. One
more mutant (a refusal without the call's id) passed every test at the sprint-6 tip and is
killed since the flake fix.

## Literals and goldens

| Check | Result |
|---|---|
| Sprint 6 tests read a Sprint 6 cap from src | none found; the tables are literals |
| Older tests that still read caps from src | yes, several (older code, not in this diff) |
| Golden files changed against main | 8 |
| Changed leaves | 22 + 109 value changes, 30 + 6 added leaves, 0 removed |
| Every value change | a limit that became smaller (never larger) |
| Added leaves | ten `dropped` integers; one read-only registry entry with one parameter |
| Commits that moved a golden | 4, each golden-only, each on a Security branch; hashes match the commit texts |
| Who moved them, from git alone | cannot be told: every commit has the same author; branch and text say Security |

## Coverage, fuzz, speed, stability

| Item | Result |
|---|---|
| Statements added by Sprint 6 in src, never run | 0 (14 files) |
| Branches of added lines never taken | 1, a guard that cannot be false (same thing as one equivalent mutant) |
| Lowest changed module | 97% lines |
| Hypothesis, same seed twice | identical examples; another seed differs |
| Fuzz folder, default profile | 135 tests, 7 s, nothing over 0.4 s |
| Tests over 5 s at four workers | 7, none added in Sprint 6; the earlier QA list had 4 |
| Full gate, three runs, four workers | rc 0, 0, 0; 15,655 passed and 66 skipped each time; coverage table identical |

## Not done, said plainly

- The whole-suite stage ran only for the 15 mutants the story tests did not kill, and without
  the lab shell-script tests.
- I did not read the Sprint 6 planning records or the other diaries end to end; I worked from
  the code, the tests and the commit history.
- No lab: the twelve "unreadable answer" rows are built on the fake, not recorded live.
- One latent false positive in an older property test is reported, not fixed (it cannot happen
  by chance in practice).
- The repeatable live suite has no case for any Sprint 6 behaviour; I could not change that
  without a lab window.

## Need

- Security: the near-miss ruling, so the one open mapping mutant can be pinned either way.
- Dev: say whether the size of the tag work bound is a requirement; if yes I pin it.
- The user, through the manager: a lab window if the live suite is to get clone and Sprint 6
  cases (both versions, a couple of node-hours).

Detail of what stays open is in the local private file `noor-test-review.md`, not here.

---

## Re-verification of QT-S6-03 (the tag class test), 2026-12-16

Mood: I was handed my own test back as the fix. That is the worst reviewer a test can have, so
I attacked it as if a stranger wrote it. It did not hold everywhere.

The session was reset once in the middle. I picked up from my own result files, then ran every
targeted group again before trusting a number.

| Step | Result |
|---|---|
| The fix as delivered | one commit, one test file, tests only; product, docs and goldens untouched |
| My reproduction (the four edits I raised) | no longer reproduces: each fails exactly one case of the new test |
| The fixer's claim "passes the old file, fails the new test" | true for all four |
| Sweep: every ASCII character outside the class, let in one at a time | 121 mutants, 121 killed |
| Variant A: the same widening, at a place in the item the new test does not visit | 6 of 8 survive |
| Variant B: the same widening, with characters the new test does not walk | 7 of 8 survive |
| The first eight survivors as one mutant, whole suite less the lab script tests | passes, twice (15,387 tests) |
| Equivalent mutants (checked by reasoning) | 3 |

So the finding as I worded it is answered and the finding as I meant it is not: a tag class
that is wider than it should be can still pass every test, by another road. The product is
right today. The hole is in the tests.

What I did about it: three more tests on my own review branch, on top of the fix commit, tests
only, not pushed. They walk every place of an item, the part of a long item past the cut, and
every character beyond ASCII. With them all 13 real variants and the combined mutant fail; the
three equivalents remain, as they must. I wrote a second batch of mutants after the first two
tests, without looking at the tests, to check my own work: it found one more gap, which the
third test closes. A third batch might find another. I stopped at two.

| Check on my commit | Result |
|---|---|
| The test file, product unchanged | 445 pass |
| Full gate, foreground, under the lock | rc=0, 15,745 passed, 66 skipped |
| Coverage table against the fix commit's run | identical |
| Goldens | none moved, none regenerated, no branch made for that |
| Tree after each mutation run | clean |

Verdict: not closed at the fix commit; closed at my commit on top of it, as far as about 150
mutants can show.

### Not done, said plainly

- The full gate rc for the fix commit alone: the earlier run's log is complete and green, but
  the rc line was not kept. The rc I read myself is for my commit, which contains it.
- The fixer asked me to look at other character classes tested by a handful of examples. Not
  in this pass. It is a review of its own.
- Past the cut I walk ASCII only. A widening that depends on a character's neighbours is not
  covered; nobody writes that by accident.
- The widest of the three tests costs about 2 s plain and 4 s under coverage. It sits near the
  5 s line I drew for others. I would keep it.

### Need

- A second reader for my three tests before they merge: I raised the finding and I wrote the
  completion, and that is one hat too many.
- The integrator to take my commit and not the fix commit alone (mine contains it).
- Dev: one line of the tag class carries a flag that does no work today. Keep it as a seat
  belt, but know that it is one.

Detail (exact edits, what each mutant shows) is in the local private file
`noor-qt03-reverify.md`, not here.

A test that walks 128 characters looks complete. It walked two places out of thirty-two.

---

## Re-verification: the failed-read table of the free-number check (my finding, Medium, tests)

Same day, later. Branch `qsec/s6-reverify-qt-s6-01`, cut at the tip of the fix branch. The
session was cut off once after the first gate; I resumed from my own result files, ran the
reproduction again from nothing, and read both gate results myself.

Mood: I came to tick a box on my own finding and found my own row wearing the wrong name.

### What the fix is

One commit, one test file, tests only. It is my review tests taken over plus one import.
No product code, no golden, no document. Nothing else moved; no golden needed regenerating,
so I made no branch for that.

### What I ran

| Check | Mutants | Old file | Fixed file |
|---|---|---|---|
| The reproduction (the four fail-open mutants, the id mutant, the critic's combined one) | 6 | all pass | all fail |
| Variant 1: the fail-open keyed on one way of failing at a time, or moved to the call site | 11 | 10 pass | all fail |
| Variant 2: the client made lenient, the check untouched | 10 | all pass | 7 fail here, 3 fail in the client's own tests |
| The id of the call | 4 | all pass | all fail |
| Variant 3: one refusal of the client alone, and failures of another class | 12 | 10 pass | 5 fail, 7 pass |

The reproduction ran twice, hours apart, with the same result. The first two variants and
the id group are 25 for 25.

### Where it is short

Variant 3 is the one that counts. Seven mutants still pass the fixed file. Four are narrow
(a status number inside a branch that has a row, or an error the real transport never
delivers) and I leave them as Info. Three are ways a real read fails, and each had no row.
I put the three in one mutant and ran every test except the lab script tests: all pass,
return code 0. So the sentence of my finding ("a fail-open mutant passes every test") is
still true on the fix branch, for three paths instead of about ten.

The cause is mine. One of the twelve rows was named for one refusal and reached another:
on the fake, the answer I wrote fails one layer earlier than I thought. The row asserted
only the error code, both refusals have the same code, so it passed under the wrong name.
The developer took my row as it was; the fault is not in the cherry-pick.

### What I added

One commit on my branch, tests only, same file:

- three rows, one for each path that had none; the misnamed row keeps its answer under a
  name that says what it is;
- a third column on the whole table: the status the error carries. With it a row cannot
  reach another refusal than its own without failing. The old row would not have passed.

Test first in the only order left to me: the three mutants passed the fix branch's file,
then each failed exactly its two new cases. The six reproduction mutants still fail.

| Gate (four workers, under the lock, return code read by me) | Result |
|---|---|
| The fix branch as delivered | rc 0, 15,519 passed, 66 skipped |
| The fix branch plus my commit | rc 0, 15,525 passed, 66 skipped |

### Verdict

- The fix branch alone: not closed. Narrowly: 3 reachable paths without a row.
- With my commit on top: closed by my measure. I wrote that commit, so someone else reads it.

### Notes for the integrator (none changes the verdict)

- My commit and the sibling fix of the same check merge clean; the file passes on a scratch
  merge (183 tests).
- My commit and my earlier flake fix conflict in the import block only. Take both sides.
- The chance failure of the hidden-guest test is still in the file on this branch (the flake
  fix was not part of this finding). It hit 4 of my 146 runs of the file today, always
  alone. A gate without that fix fails by chance about one run in 24.
- One row of the table shares a single-use stream between its two cases. It passes; a fresh
  one per case would be cleaner. Info.

### Seen on the way (not this finding)

- Info, clone free-number read: what counts as a clean answer is a little wider than the
  answer recorded live. Nothing an attacker gains. For Security's near-miss follow-ups;
  detail in the private file.
- A docstring of the check still says there is no retry; one failure is retried by the
  client. Said before, unchanged.

### Did not get to

- A real node. Every row is on the fake, the three new ones included. Whether a node ever
  compresses this small answer is not measured.
- The whole suite for each variant-3 mutant on its own: one combined run for the three
  reachable ones; the four narrow ones ran against the clone, endpoint and client files only.
- The other findings of my review. This pass was one finding.

### Need

- A second reader for my commit, then the integrator to take the fix branch with it.
- The flake fix merged before anyone trusts a red gate on this file.
- If a lab window opens for other reasons: one read of the free-number answer with
  compression asked for, both versions, a few minutes. Not worth a window by itself.

Detail in the local private file `noor-qt01-reverify.md`, not here.

A row is named for what it reaches, not for what I meant.
