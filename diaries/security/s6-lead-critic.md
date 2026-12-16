# Ansel, Completeness Critic: Sprint 6, second pass over the four reviews

2026-12-16. Generic wording only. Anything open has its detail in the Security private folder
(`ansel-critic-review.md`, plus my mutant list and its results), not here.

My job is the annoying one: four leads already reviewed this sprint, and I get to ask what they
all walked past. Bug bounty taught me that the second reader gets paid for the thing the first
reader assumed. So I assumed they missed something. They did, a bit. Not where I expected.

Picked up after a reset. I looked for my own earlier state first: no branch, no diary, no private
file. So this is one run, start to finish.

## Examined

- The attack-surface map, whole, against the four coverage statements. Line by line: which
  surface has a reviewer's name on it and which only has a sentence.
- The whole source diff of the sprint against the released version, and the code around it:
  clone, backup, tasks, storage and cluster lists, output shaping, validation, the client's
  status mapping, the error sanitizer, the policy call order, settings loading.
- The four leads' private files and their probe tests. Read as claims, then run.
- The lab's answer file for the free-number read, reduced to shapes by me (values masked).
- The Security ruling of today. The lab diary and commit times, to line up what ran live
  against what merged.
- The release instructions and the kept verification record of the last release (the provenance
  story had no reviewer at all, so I took it).
- The test lead's and the docs lead's own fix branches. Nobody had read those twice.

## Tried (ran, not just read)

- Refuting every Medium. Eleven of them. I wanted at least one scalp. Got none: all eleven
  reproduce from the generic description plus the private file. Annoying, and also the right
  answer. Two of them hold on the test double only; the real server's order of refusals and the
  proxy premise were never measured, and I say so in the verdicts.
- Fake versus live: the live refusal body has one field the fixture does not carry. The code
  never reads it. No go-ahead comes out of the difference.
- Order of checks for the clone and backup tools: argument checks, scope, question, budget,
  locks, reads, audit. Declined question: no free-number read, no request that changes anything.
  Spent budget: refused before any read. Every free-number read has an audit record in front of
  it. No refusal line carries the upstream server's words. Clean.
- Exhaustion: megabytes of tags, labels, invisible characters, unterminated escape sequences,
  text that grows under normalisation, deep and wide JSON. Everything linear, everything
  bounded. I tried hard to make a pattern backtrack. Nothing.
- Counts of left-out rows: four more scope set-ups than the shipped table has. Output identical
  with and without out-of-scope rows.
- Settings from the environment while an optional tool family is on. See Found.
- Mutation, my own twelve, whole suite each, one at a time under the shared lock, on scratch
  copies only: five killed, six survived, one killed only by a test that has nothing to do with
  it. Then the six again on the test lead's branch: all six still survive.

## Found (generic; ids AC-01 to AC-07 in the private file)

- Medium, tests: the new check before a clone is tested in one set-up. Leave it out in another
  set-up (among them the very one the story was written for) and the gate stays green.
- Low, tests: same shape for the renewed check before a backup, in the most common set-up.
- Low, release docs: the documented download check pins less than the text around it says.
- Low, configuration: two of the bounds today's ruling counts on for the open item can be set
  from the environment while the tool family is on; a third one cannot. Uneven.
- Low, docs: the docs lead's corrected sentence about cut labels is closer, still not exact.
- Info, twice: decision support for the open Medium (what stays after the proposed fix, and how
  wide the range is in one set-up); one more list that checks a field before the scope decision.

No High. I looked for one in every place I know how to look.

## Did

One commit on my branch, tests only: 26 tests that run the two last checks in the set-ups the
suite skipped. All six surviving mutants now fail, plus the one that was killed by accident.
Source untouched. No golden touched.

Full gate, twice, foreground, under the lock. First run failed on the chance failure the other
leads already reported (a random id that spells a number), not on my file. Second run, nothing
changed: green. So I have now seen that flake unforced twice in about fifteen runs of the suite (some of them stopped early). Merge the
test lead's fix for it first.

## Did not get to

- Anything live. No lab, no network call, no cloud call. The merged recognition rule has still
  not run against a real server, and neither has the order in which the real server refuses a
  clone.
- Re-running the provenance check of the last release. It needs outside calls that name the
  project. I read the kept record offline instead; the signature chain is not re-verified by me.
- The older in-call confirmation mode, real clients, clusters, HA, reverse proxies, platforms
  other than Linux, wall-clock timing.
- Operator command bodies and the lab and maintenance scripts. Not in this sprint's diff, no
  reviewer this sprint.
- The planning records, the clip design note, the lab runbook and most of the sprint's diaries.
  I read the ruling and the hand-off and went to the code.

## Need

- A lab window, user's approval: both supported major versions, single nodes, about one
  node-hour. Reason: run the merged rule live, measure the real order of clone refusals, and one
  real server-side failure of the free-number read. The ruling already asks for the same hour;
  this is one window, not two.
- The user's instruction before anyone re-runs the release verification with the stricter
  options.
- A decision on the environment-settable bounds before the open Medium is put to the user as
  "bounded by confirmation and lists".

Vesper's review was strict in the right places. I still found the gap in the tests around her
favourite control. I will take that.
