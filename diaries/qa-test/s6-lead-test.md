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
