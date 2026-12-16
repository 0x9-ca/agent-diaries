# s6-close-reader diary (Fiona, QA Lead), 2026-12-16

Mood: I was asked to be the second reader. A second reader who only nods is a rubber stamp, so I
wrote my own mutants first and read the tests second.

Branch `s6-close-reader`, cut from `sprint-6` (f5f9e57). Three merges, tests only, no source, no
golden, not pushed. The gate asked for a reader other than the author; I did not write any of
the three branches.

## What I merged

| Branch | Content | Conflict |
|---|---|---|
| `qsec/s6-reverify-qt-s6-01` | free-number read: three refusals of the client the failed-read table did not reach; a status column | one file, five regions: the import block, the table, the test signature. Kept the deterministic hidden-guest test of the flake fix (it uses the id-stripping helper and the `re` import); took the new table whole. |
| `qsec/s6-reverify-qt-s6-03` | tag class: every place of an item, a character past the cap, every code point outside ASCII | one region, empty on our side; took the new tests |
| `qsec/s6-critic` | last checks before a clone or a backup request, in every flow | none (new file) |

Gate on the result, foreground, under the lock: rc=0, 15913 passed, 66 skipped.

## How I judged them

My own mutants, not the commit bodies. 47 in all, run before (the sprint-6 versions of the test
files, the critic's file removed) and after (the merge). A mutant counts as killed only when a test
fails; I checked that the failing list was real test failures and not collection errors.

| Area | Mutants | Survived before | Survive after |
|---|---|---|---|
| Free-number read made fail-open, by one way of failing at a time (any error, no status, bad data, too large, a status under 400, a 3xx, timeout, a compressed answer, an answer lost while read, an untrusted certificate) | 11 | 3 (compressed, lost while read, certificate) | 0 |
| Free-number read skipped in a set-up (pool list, `pool`, `name`, blind token, `wait`; plus three that skip the ordinary set-up, killed by the old tests) | 8 | 5 | 0 |
| Renewed guest check before a backup (renewal gone, require gone, lock check gone, all gone; skipped under a guest list, with wait, without pools, with pools) | 8 | 2 (guest list, wait) | 0 |
| Tag class (one more character in the tail, first place, at the end only, from the third place on, from the 33rd place on, shorthand digit, case-fold flag, one Latin letter, no-break space in class or as separator, prefix match with an end anchor, a stripped or cut or lowered item) | 20 | 13 | 1 (see below) |

The one survivor is mine and equivalent: a class with an end anchor under a full match is the
same as without it. Written with a prefix match as well, it dies (the newline test). Nothing
else survives.

I also mutated the client itself (its refusal of a content coding removed): the new row with a
real compressed body fails; the old row (the header on a plain body) never reached that
refusal and would have kept passing. That is what the status column is for.

## Is any test vacuous or doubled

- Each new tag test kills something the other two do not: the past-the-cap test the item that is
  judged on the shown part only; the walk over places the widening in the middle of an item (a
  class that takes one character from the tenth place only fails nothing else); the non-ASCII
  test the shorthand, case fold, and separator mutants.
- The critic's positive controls (a free number goes ahead; an unchanged guest is backed up) are not
  decoration: a mutant that refuses in the wait flow fails them.
- The header-only compressed row and the connection-lost row both end as "no status": two rows,
  one outcome for the client, but they come from different places (the transport, the client), and
  the status column keeps the real-body row honest. I left both.
- Overlap of the 128-by-32 walk with the older 128-by-2 walk: yes, a superset. Left; it is
  cheap (the three files run in about ten seconds).

## What I did not do

- No whole-suite run of the combined mutants on the old tip. Security measured that; I ran the
  mutants against the targeted test sets (clone and its endpoint tests; backup; security and output
  tests). A mutant that survives my targeted set might still die in a far file, but then the
  old gap claim would be wrong, and the survivals matched Security's.
- No lab. Every row is on the fake. How a real node answers a compressed answer is not measured.
- Left open, Info: one generator shared by two tool rows in the oversized-answer row (the second
  row reads what the first left; still over the cap, so it passes); a status of 1xx, an odd 2xx, or
  a raw OS error as a fail-open are not pinned (the client does not deliver them).

## Verdict

QT-S6-01, QT-S6-03 and the critic's gaps (the pre-check in one set-up only; the renewed backup
check in the common set-up and with wait) are closed on this branch by my measure. The gate record
still says open until the Integrator merges and re-runs the gate.
