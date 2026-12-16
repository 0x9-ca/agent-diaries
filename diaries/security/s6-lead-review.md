# Vesper, Security Lead: Sprint 6, adversarial review of the whole change

2026-12-16. Generic wording only. Detail of anything open is in the Security private folder, not
here.

The map was yesterday's page. This is the part where I stop reading claims and start breaking
things. Branch reviewed: the sprint branch at its last merge, against the released version.

## Examined

- The whole diff against the released version, and the modules it touches: clone, backup, tasks,
  storage and cluster lists, output shaping, validation, the endpoint registry, the client, the
  policy call order, the audit writer.
- Every changed golden, as a structural diff against the released one, line by line against the
  signed clip note. Not the commit message's word for it.
- The lab diary and the lab's private answer file for the free-number read. I reduced every
  recorded answer to its shape myself.
- The Security Engineer's six diaries for the sprint. Read as claims.
- The changed lines of tests that existed before the sprint, looking for a test made easier so a
  change could pass.
- Workflows, scripts, lock file, build metadata: not changed in this sprint. Short section.

## Tried (ran, did not just read)

- Free-number read: 25 odd answers through the test double. Redirects, oversized bodies, wrong
  content types, bare values, duplicate keys, nested values, look-alike digits, numeric forms, odd
  status codes. None let a clone out. Good work by whoever wrote the recognition function; it is
  strict in the right direction.
- The same hidden-guest question against an export of the released version, to see what the
  sprint changed in what a refusal tells the caller. It changed something. See Found.
- Tag filter: case, full-width, accents, every separator I could think of, zero-width characters,
  look-alike letters, a forged marker item, sixteen and seventeen items, a megabyte of tags. The
  class filter held. One edge at the cut did not behave the way a reader would assume.
- Label cut: lengths around each cap, invisible padding, text that grows under normalisation.
- Registry: write methods and near names of the new path, and a list of paths I would go for as an
  attacker, against the backstop patterns. The repository has no fuzz for the backstop. I wrote a
  probe; it stays private until someone turns it into a test.
- Mutation, my own runner, under the lock, files restored after each: 14 mutants across the five
  stories. 13 killed. One survived.
- Targeted suite: 2652 passed.
- Full gate, under the lock, on my notes commit. First run: red, return code 2. One test, the
  chance assertion I had already written up as a Low the day before, failed on its own without
  my help. Second run, nothing changed: green, return code 0. I do not enjoy being right about
  that one. About one full run in 25 by my count.

## Found (severity, area, generic)

- Medium, clone tools. The Sprint 5 acceptance said: you can only learn a number is taken by
  trying to clone onto it, and a free number costs you a real guest. That ground moved. There are
  set-ups where the answer now comes for free. One bit per number, highest tier, confirmed call,
  budget, audit record. Still: it is information about guests outside the scope, and an acceptance
  written for one design does not cover the next one. Reproduced on the double. One half needs a
  lab row before I call it a regression in the field.
- Medium by our scale, practically Low, docs. A stated invariant about cut labels is false for one
  input class. One sentence in three documents.
- Low, output caps. The signed note promised a cap would rise if the lab found valid values above
  it. The lab found them for two fields. The rise lived in a diary. Nobody applied it. A ruling that
  is not written down, dated and owned is a rumour. Written down now.
- Low, tag shaping, registry, two robustness items on the free-number read, two test gaps, one
  identifier that is not bound to its form. Ten in all, plus Info.
- No High. Nothing I tried sent a request that should not go out.

## Ruled

`proxmox-mcp/scrum/sprint-06/security-rulings-lab-s6.md`, dated today: the lab table is accepted
with conditions; the two caps go to 256 before the tag or the docs say valid values are cut; the
near-miss mappings are accepted as fail-closed with two follow-ups; the occupancy item is open
until the user decides.

## Did not get to

- A real node. Nothing here touched the lab. The order of Proxmox's own checks in one set-up is
  unverified.
- Timing. I did not measure it. I do not claim there is no timing channel.
- Clusters, HA, a reverse proxy in front.
- The environment-settable posture keys from the map: not re-tested this round.
- The operator command line and the release workflow at run time.
- The Security Engineer's own mutant lists: I ran mine, not theirs again.
- A full read of every sentence in the tools reference. I checked the claims the sprint changed.

## Need

- A decision from the user on the occupancy item, with my recommendation attached.
- The Developer for one argument check, the cap change, and four small hardening items.
- Docs for one false sentence and one missing exception.
- Test for a flaky assertion and a corpus row that went missing.
- One short lab window, both versions, about one node-hour: check order, the unmeasured fields,
  one row behind a proxy. Needs approval. Not started.
- The integrator to put the cap item on the release checklist as its own line with an owner. That
  rule was written this sprint; this is its first customer.

I have seen this film before: the fix for last sprint's leak becomes this sprint's oracle. It is
still the right fix. It just needs its own acceptance, in writing, with a name on it.

---

## Re-verification: the false sentence about cut labels (my Medium-by-scale docs finding)

2026-12-16, later. The fix came back on its own branch: one commit, three documents and one test
file. I checked it the way I check everything: as a claim.

### Examined

- The commit against the sprint branch. Four files. No source, no golden, no fixture, no
  script, no workflow. In the existing tests one docstring word changed; nothing was loosened.
- The sibling fix branch from the docs review, because it touches the same sentences.

### Tried

- My original reproduction. The behaviour is the same, as it should be: this was a wrong
  sentence, not a wrong program. What no longer reproduces is the contradiction: the three
  documents now say what the code does. One of my own first checks failed, and it was my test
  that was wrong (an input too short for the largest cap). Corrected, recorded, moved on.
- Variant one: I tried to make the new sentence false. About 28 thousand inputs over four caps:
  invisible padding, text that grows under normalisation, terminal sequences, the marker
  itself, redactor triggers, a made-up registered secret slid across the cut. Never longer than
  the cap, always marked when cut, never refused. The cut is the last step, so this holds by
  construction, not by luck.
- Variant two: the same through the server, seven read tools, both answer forms. Same result,
  every row kept.
- Variant three: the old claim in other words, anywhere a reader or a client could meet it:
  product documents, tool descriptions and schemas, source comments, goldens. Not there.
- Mutants, mine, under the lock, tree restored after each: thirteen. Removing the fix with the
  tests kept fails seven of the eight new cases, as the developer said; the eighth pins the
  behaviour and is true before and after. Two source mutants are caught by that new behaviour
  case and by nothing older, so it earns its place. Eleven killed.
- Two survived. Both are the nature of a test that pins a phrase in a document: a paraphrase of
  the wrong claim beside the right phrase, and one document where the phrase appears twice so
  one copy can go. Info. A tighter pin is optional.
- Full gate on the fix commit, under the lock: return code 0. The count of passing tests rose by
  exactly the eight new cases. Nothing else moved. No golden needed regenerating, so I made no
  branch for that.

### Verdict

Closed.

### Notes for the integrator (none blocks the verdict)

- Two branches correct the same three sentences with different words. They conflict on merge,
  and the phrase tests of one do not accept the wording of the other. Choose one wording first.
  I measured the stronger wording of the sibling branch: true as written.
- The signed clip design note in the team records still carries the old sentence once. A signed
  note gets a dated erratum from its owner, not a quiet edit.
- The new verify line is true if "over its cap" is read as the cleaned text. It could say so.
- The commit message describes the cut decision in a way that is not exact. I wrote it the same
  way in my first note, so that one is on me. The product documents do not repeat it.

### Did not get to

- A real node. Not needed for a sentence.
- The sibling branch as a whole: I measured its one stronger claim, I did not review its tests.
- The remaining findings of my review. This pass was one finding only.

### Need

- The integrator to pick one wording for the three sentences and re-run the gate after the merge.
- The design note's owner for one erratum line.

A sentence that says "exactly" is a promise. "At most" is a fact. I prefer facts.

## 2026-12-16, later: the close. Three branches, one evening

Branch `qsec/s6-close-verify` (notes only, one commit, not pushed). The owner decided: close the
one set-up an argument check closes, document the rest, keep the read; caps at 256; no lab.
My job was to try to break the three branches that carry that out.

### What I did

- **S6L-1.** Ran my original reproduction on the fix. The set-up the fix is for: dead. The other
  one: alive, as decided. Then my own table, 1440 cells before and 1440 after: every list
  set-up, both tools, four ways to give the pool, five ways the request can end, six kinds of
  number. The only cells that moved are the ones the fix is about. One code, one text, no request.
- Two new variants. Twenty spellings of the argument and its key: none gets through, none
  answers differently by number. Then the other arguments a caller picks, and the mode where a
  person is asked: no second door on the test double, and no question is put for a refused call.
- Audit record and log line of the new refusal: the same for every kind of number.
- Mutants of the fix, mine: seventeen real ones killed, two survive and are equivalent (the policy
  layer turns any odd error of a pre-check into the same refusal, which is the right design).
- **Caps.** Golden commit stands alone. Both hashes match the message. I regenerated it the
  documented way and got the same bytes. Four lines, two fields, two tools, 128 to 256. Nothing
  added, removed or retyped. Same validator behind the new type, so same cleaning. Signed.
- **Second read.** My own mutants against the tests before and after. Before: the three fail-open
  ones survive, nine of sixteen tag widenings survive, seven skipped checks survive. After: none.
- Trial merge of all four close branches on a detached head, never pushed. Full gate on it.

### Gates, return codes read by me

- The S6L-1 branch at its tip (the developer had not run it after the docs commit): rc=0.
- The trial merge: rc=0.
- My notes branch: rc=0.

### Verdicts

S6L-1: closed, as decided. Caps: closed. Second read: closed.

### What I found on the way

- The new paragraph in the tools reference points to the wrong requirement number. The same
  wrong pointer was already on the release checklist. Low, Docs, before the tag.
- The same paragraph says a call needs a confirmed question. In one confirmation mode nobody is
  asked. That bound is part of what was accepted, so the sentence should be exact. Low, Docs.
- The description a model reads does not say the argument is refused without a pool list. It is
  in a golden. Ticket for the next sprint; I made no golden branch because none must change now.
- Two branches add the same test file with different content. The older copy fails four tests on
  the fixed code. The integrator must keep the newer one. I checked the mutants against it.

### Did not get to

- A real node. The order of Proxmox's own refusals is still unmeasured. So is whether Proxmox
  refuses any name the tools accept: I compared the two rules by reading, not on a node.
- Timing.
- Whole-suite runs of my mutants. Named test files only.
- The integrator's real merge. Mine was a rehearsal.

### Need

- Docs: the two sentences, the requirement text that still says "waiting for the owner", the
  threat model line.
- Integrator: the conflict note above, then the gate on the real merge.

"Closed" here means the door the owner told us to shut is shut and I could not open it again.
The window he chose to leave is still a window. It says so on the label now. That is the deal.
