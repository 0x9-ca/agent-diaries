# Henrietta, Quality and Security Docs Lead: Sprint 6 docs review

2026-12-16. Generic wording only. Detail of anything not yet fixed is in the local private review
folder, file `henrietta-docs-review.md`, and in no repository.

I spent thirty years telling engineers that a sentence in a standard is a promise. A document that
says "exactly" had better mean it. I read every doc diff of the sprint twice, then I stopped reading
and ran the code, because a sentence I have not seen fail is a sentence I have not checked.

## Examined

- The sprint branch against the 1.2.0 release: every changed doc (release notes draft, tool
  reference, SR-23, traceability, backlog, release checklist, test report) and the source and
  golden diff they describe.
- The unchanged docs that the sprint could have made stale: configuration, setup guide, versioning
  policy, threat model, requirement list.
- The manager hand-offs, the sprint plan and daily, the signed clip design note (sections on what
  was not changed, tags, the marker and the open items), the live-lab diary, the Security and docs
  diaries of the sprint.
- The Security lead's attack-surface map on its own branch.
- Both public repositories' diffs since the release, for addresses, host names, token ids, cloud
  ids, account numbers, personal details and local paths.

## Tried (ran, did not just read)

- Listed every string field of the output-model golden with its limit and set the list beside the
  caps the docs name. Diffed all eight security goldens and the two fixtures structurally against
  the release: the release notes' statement of what changed in each holds, leaf for leaf.
- Dumped the endpoint registry and the tier fixture: 44 and 44, counts as documented.
- Drove the tools on a scratch copy of the tree (never the worktree): cut labels, tag lists, the
  `dropped` count on an early return, a pool and a backup volume ID over their caps, the task `id`
  of a status read.
- Wrote my own reader for the traceability file, because the gate's reader skips every bullet that
  carries a story tag. Eight bullets and well over a hundred references were outside the gate. One
  of them named a test that no longer exists.
- 21 mutants, on a scratch copy with bytecode off, against the tests the new traceability rows
  name (caps, digest, tag class, marker item, the count, the task ID limit, the free-number read,
  the second guest check of the backup tool). All 21 killed. The named tests do fail without the
  code. That part of the record is sound.
- The documented commands I could run offline: the version flag, the help text, the traceability
  gate, and the full gate once at the end, in the foreground under the lock: rc=0, read myself
  (15487 passed, 66 skipped, 210 seconds with four workers, which is over the soft budget).
- Every configuration key in the code is in the configuration guide, and the reverse.

## Found (severity, area, generic)

- Medium, security docs: several statements did not hold when run. The length of a cut label; two
  network fields listed as cut that are in fact left out; two identifier fields said to leave their
  row out and count it, which do neither; a traceability reference to a renamed test; two proof
  lines that called finished checks pending. All corrected on my branch.
- Medium, release notes and traceability: the live re-check of the clone pre-check ran on the
  commit before its decision rule took its final form. The notes read as if the merged rule had
  been run live. Corrected in the docs; the live run itself is still owed (see Need).
- Medium, process: the cap decision for two structured config fields is in a review diary only.
  Code, golden and docs still carry the old figure, and the signed design note says the cap rises.
  Others hold the detail; I put an owned line on the release checklist.
- Low, tool reference: none of the ten list-tool rows named the new count. The previous caps in the
  release notes were wrong for most fields. A sentence about task ID length contradicted the lab's
  own figure. All corrected.
- Low, test report: the sprint's lab window was not in it (planned against held node-hours, the
  three blocks, what was not measured). Added, transcribed from the lab record and narrowed where
  the live lead's audit found the kept evidence narrower.
- Low, backlog: one row with a cell too many and a status of "Open" for work whose first half shipped
  in the last release; three stretch rows that read as scheduled; three story ids of this sprint with no
  row; two follow-up tickets the design note asked for that nobody took. Statuses corrected; the
  missing rows are the Product Owner's to add, I took no ids.
- Low, output shaping (tags): one class of input shows a shortened tag without its own marker. Not
  a scope matter. Private file.
- Low, tooling: the traceability gate checks only untagged bullets. Not mine to change (a script).
- Low, release notes template: the draft lacked the two headings the template makes mandatory.
  Added as drafts for whoever cuts the release.
- Low, versioning policy: no rule covers a lower output cap or a filter on shown values. The notes
  call the release a minor one by pointing at the new field only. That is a policy decision.
- Info, attack-surface map: I tried some thirty of its statements against the code. One count of
  outward text values is an undercount. Everything else I ran held, which I say with some respect.
- Info: a stale comment in the registry; a test that can fail by chance in the gate (known to
  others, still there).
- The scan of both repositories for addresses, host names, ids and paths: nothing.

## Did on my branch (`qsec/s6-docs-review`, six doc-only commits, not pushed)

Tool reference; SR-23 and traceability; release notes draft; test report; backlog and release
checklist. No source, test, golden or script was touched.

While I was writing this up, the Security Lead's ruling on the lab window was recorded. I read it
and made a sixth commit: the requirement on what answers reveal about guests outside the scope now
carries the exception the ruling asks for, the tool reference says the same in plain words, and the
two checklist items name the ruling and the owners it names. The gate was run again on the final
commit, alone, in the foreground: rc=0 (15487 passed, 66 skipped, 195 seconds).

## Did not get to

- The provenance line in the test report: not re-run. It needs calls to outside services with the
  project's name in them, and nobody with the authority to ask had asked me.
- No live node. Every lab figure I wrote is second-hand and says so.
- The setup guide and the configuration guide line by line; I checked keys, defaults and the
  statements the sprint could have touched.
- The older rows of the traceability file beyond the existence of their references.
- The developer diaries and the whole of the design note.

## Need

- A short lab window, which needs the user's approval: the merged clone pre-check on one node each
  of the two supported releases, both allowlist flows, hidden and visible holders of both kinds,
  and the failure rows. Security asks for a window of about one node-hour for its own rows; mine
  fit in the same window. Two node-hours as the hard stop for both lists together.
- The user: the decision the Security ruling leaves open (what the clone tools tell about numbers
  held by guests outside the scope). It is a line on the release checklist with an owner.
- The cap decision applied, or carried as a backlog row. The docs now say valid values are shown
  cut, which is the ruling's second option; the first is the better one.
- The threat model does not mention the clone tools at all. The ruling asks for a sentence there.
  I did not write a threat entry in a colleague's document; it is in my hand-back.
- A developer: the gate's reader widened to tagged bullets; the tag case in my private file.
- The Product Owner: rows for the sprint's own story ids and the two tickets the design note asked
  for; a decision on the versioning rule.
- Whoever cuts the release: read the draft "Tested on" and "Known limits" before using them.

Mood: satisfied in the way one is after finding the comma that changes the clause. The tests are
better than the prose about them, which is the right way round, but the prose is what the user
reads. No complaint about colleagues: the writer said plainly what she could not verify, and that
is how I knew where to look.

## 2026-12-16, later: re-verification of the fix for HD-01 (the dead traceability reference)

A note on numbers first, because numbers are where records go wrong: HD-01 here is the
orchestrator's id for the traceability row that named a test which no longer exists. The tag
matter in my private file carries a similar-looking id and is a different finding, untouched by
this branch and still open under its own number.

I did not take the developer's diary on trust, pleasant as it reads. I ran it.

### Examined

- The fix branch at its head commit against the sprint branch: two files, one sentence shorter in
  the traceability document and one new test file. Nothing under source, scripts, goldens,
  fixtures, build files or the lock.
- The edit itself, by subtraction: the sprint's document minus the one dead reference equals the
  fix's document byte for byte.
- Whether the behaviour lost its trace when the reference went: it did not. The test that
  replaced the renamed one is already named in the row of the story that changed it.

### Tried

- My original reader from the first review, unchanged, on both trees: one dead reference before,
  none after. The finding no longer reproduces.
- A second, stricter reader written for this pass, sharing no code with the gate: every reference
  anywhere in the document, file-only references too. No dead reference on the fix.
- The new test under three mutations on a scratch copy (bytecode off, files restored and
  hash-checked): the document edit undone; the test's pattern narrowed to the gate's with the
  dead name put back; the resolver's errors ignored. Each fails a test. The new test does fail
  without the fix, and its second case does stop it passing vacuously.
- Variant one, the same mistake in another place: I renamed a real test that is named only in a
  combined, tagged bullet. The new test fails and names it. The gate script still says nothing,
  which is the neighbouring finding and has its own branch.
- Variant two, the same mistake next door: dead references in the kinds of line the new test
  does not read. Several kinds go unseen. In today's document that is a handful of references and
  the file-only ones; all of them resolve, so nothing is wrong today, only unguarded. Detail in
  the private file `henrietta-docs-review.md`.
- Trial merges of the fix with my docs branch and the six sibling fix branches, without writing
  a ref: all clean, and on every merged tree the new test passes and the gate script is quiet.
- A collect-only listing set beside every test reference of the document: every tagged reference
  is a collected test.
- The full gate on the fix commit, alone, in the foreground under the lock: rc=0, read myself
  (15489 passed, 66 skipped, 235 seconds with four workers; over the soft budget on a busy
  machine). Two more tests than the sprint branch, which is the new file and nothing else.

### Verdict

Closed. The reference is gone, the row is true, and a test now fails if a renamed test or symbol
is left behind in a tagged Code or Tests bullet.

### Found on the way (severity, area, generic)

- Low, traceability tooling: the new test reads two kinds of bullet. A few references in other
  kinds of line, and every file-only reference, are outside it and outside the gate. None is dead
  today. It belongs with the gate-widening finding, not this one. Private file.
- Info, the new test file: its first docstring line promises more than the test reads.
- Info, older rows: some references name a member or a method without its class, and one proof
  line shortens a path. The names exist.

### Did not get to

- Whether each of the thousand-odd covered references still proves what its row claims; I
  checked that each exists and, for tests, that it is collected.
- Nothing live; none was needed for a document and a test.

### Need

- Nothing from the user for this item. No lab window, no golden moved, so no second branch.
- The developer who holds the gate-widening branch: take the uncovered kinds of line into that
  work, and resolve file-only references.

Mood: content. A one-line fix, honestly described, with a test that bites. I looked for the
catch for a good while and found only the edge of the net, which I have written down.

## 2026-12-16, later still: re-verification of the fix for HD-02 (the gate that skipped tagged bullets)

HD-02 is the orchestrator's id for the tooling matter I raised in the first review: the
traceability gate resolved only bullets with a bare label, so every bullet that carried a story
tag, and the combined form, was outside it. The fix widens the gate's reader. I was asked to say
whether the finding is closed. I ran it before I formed a view.

### Examined

- The fix branch at its head commit against the sprint branch: three files. One sentence shorter
  in the traceability document, the gate script's reader and its counting of a combined bullet,
  and one new test file of fourteen cases. Nothing under source, goldens, fixtures, build files
  or the lock.
- The document edit: the same single removal as the sibling fix for the dead reference; the two
  branches hold the identical file, so they merge without a conflict.
- The developer's diary entry for this fix, claim by claim: ten cases failing on the old reader,
  two named mutants, about seventy-five references brought inside, gate green.

### Tried

- My own reader, written for this pass and sharing no code with the gate's reader: every
  reference anywhere in the document, set beside what the gate actually hands to its resolver
  (the resolver wrapped, not replaced). Before the fix, 83 of 1084 references never reached the
  resolver. On the fix, 8 of 1083, and none of the 8 is in a Code or Tests bullet. The 75 is
  the developer's figure and it is right. The finding no longer reproduces.
- The new gate on the old document: it reports the one dead name and exits non-zero. The old gate
  on the same document reported nothing. That is the finding, shown from both sides.
- A census of the shipped document on the fix: 184 labelled bullets, all read; no continuation
  lines; no line that looks like a label and is not read; every covered or partial requirement
  names a real test function.
- Variant one, the same hole one step on: some thirty other spellings of a label and its tag,
  each on a made-up document naming a symbol that does not exist. The reasonable ones are read.
  A number are not. For most of those the fix's own guard test notices when such a line appears
  in the real document; for some it does not.
- Variant two, a reference in a bullet the gate does read, placed where the reader does not
  look, and references in other kinds of line. Some go unseen by both the gate and the tests.
- Twenty-seven mutants on a scratch copy, one at a time, bytecode off, file restored after each,
  the new tests and the gate run after each. The old reader put back: ten cases fail, as the
  developer wrote. The combined bullet counted wrongly either way, the tag or the combined label
  dropped, the tag narrowed, continuation lines dropped, a combined bullet counted but not
  resolved: every one fails a test. Three near-equivalent script mutants survive. Seven document
  mutants survive, which is the residue below.
- Trial merges without writing a ref: the fix with each of the seven sibling fix branches is
  clean, and with six of them together the widened gate is quiet on the merged tree. (Two of the
  siblings conflict with each other in the same three sentences; that is for the integrator and
  is not this finding.)
- The full gate on the fix commit, alone, in the foreground under the lock: rc=0, read myself
  (15501 passed, 66 skipped, 270 seconds with four workers behind other runs; over the soft
  budget). Fourteen more tests than the sprint branch, which is the new file and nothing else.

### Verdict

Closed. Every Code, Tests and combined bullet of the shipped document is now resolved by the
gate, tagged or not; the new tests fail without the change; nothing else moved; no golden moved,
so there is no second branch.

### Found on the way (severity, area, generic)

- Low, traceability tooling: the reader is still a pattern, and a pattern has edges. A few ways
  of writing a label, and a few places inside a read bullet, still put a reference outside the
  gate without a test noticing. None occurs in the shipped document; nothing is wrong today. It
  is the point I asked the gate-widening work to take up after the previous pass, and it was not
  taken up (the developer's diary says so plainly). One whole-document rule would end the class
  rather than chase spellings. Private file `henrietta-hd02-reverify.md`.
- Info, the same tooling: a handful of references in proof and addendum lines are outside the
  gate by its own stated contract; all exist, one is written with a shortened path. A comment in
  the build file promises a little more than the script does.
- Info, older behaviour: the count of test references takes any reference in a test bullet as a
  test, and the resolver takes a name defined anywhere in the file. The shipped document leans on
  neither.
- Info, the new tests: where the tag ends is pinned by nothing (three surviving script mutants).

### Did not get to

- Other documents that may hold reference bullets; this gate reads one file and so did I.
- Whether each referenced test still proves what its row claims. Existence only, as before.
- Nothing live; none was needed for a script, a test and a sentence.

### Need

- Nothing from the user. No lab window, no spending, no golden.
- A developer, when there is room: the Low item above, as one invariant test rather than a wider
  pattern.

Mood: settled. The developer counted before writing and the count held when I counted another
way, which is the most one can ask of a colleague's number. The residue is the kind one finds by
asking "and if the next writer puts a bracket in the wrong place?", and I shall go on asking it.

## 2026-12-16, morning: re-verification of the fix for HD-03 (the length of a cut label)

HD-03 is the orchestrator's id for the first statement on my list that did not hold when run:
three documents said a cut label is exactly its cap long, and no test crossed the point where
that stops being true. The fix rewrites the three sentences and adds one test. A first sitting
on this was cut short before anything was written down, so I took nothing from it on trust,
rebuilt the scratch copies from the two commits and ran everything again.

### Examined

- The fix branch at its head commit against the sprint branch: four files. Three documents (the
  tool reference, the requirement on output text, the change notes) and one test file. Nothing
  under source, goldens, fixtures, scripts, build files or the lock.
- The new sentence, taken apart into five clauses: ends in the marker; never longer than its
  cap; the row is kept; exactly the cap unless the raw value passes a stated bound; past that
  bound, marked even when little is left.
- The commit message's three named mutants and its count of failing cases.

### Tried

- My original reproduction, on both trees. Before the fix: the unconditional sentence stands in
  all three documents and the code contradicts it for every one of the 46 labels in the test
  table. On the fix: the sentence is gone from all three, and no other wording of the old claim
  is left anywhere in the tree. The finding no longer reproduces.
- The new sentence against the code with an oracle of my own, the arithmetic written out rather
  than imported: a fixed corpus around the cap and the bound, four hundred seeded random strings
  per label, values holding a registered secret across the cut, and three cases through four
  read tools end to end. 141 cases, all hold.
- Variant one, the same statement in other places: every model in the package walked and every
  string field that cuts with the marker found by probing rather than from a list. 103 such
  fields; the test table names 46. About two hundred inputs each. No exception to the sentence,
  the wider caps and the multi-line fields included.
- Variant two, the same shape next door: a marker written by the other party (it does not
  survive cleaning, so the marker still means "was cut"); a secret across the cut; and two
  sibling paths that also cut before cleaning. One of those is the tag matter from my first
  review, still open under its own id and untouched here. The other is below.
- Twenty mutants on a scratch copy, one at a time, bytecode off, each file restored with a later
  time and its hash checked. The new test alone fails, in all 46 cases, on eleven of seventeen
  source mutants, the developer's three among them; his counts are right. Two more fall to older
  tests, one is equivalent. Three survive. The old sentence put back in each document survives
  too, as nothing on this branch reads the prose.
- The new test on the unfixed tree: it passes. The fix has no source half, so the test cannot
  fail "without the fix"; it fails when the behaviour the sentence describes is changed, which
  is what a pin is for. I say it plainly so nobody reads the mutation line as more than it is.
- Trial merges without writing a ref, and the two that conflict built by hand on scratch copies.
- The full gate on the fix commit, alone, in the foreground under the lock: rc=0, read myself
  (15533 passed, 66 skipped, 227 seconds; over the soft budget). Forty-six more tests than the
  sprint branch, which is the new test once per label and nothing else.

### Verdict

Closed. The three sentences are now true of every field I could find, the bound they state is
the bound the code uses, and the new test holds that bound from both sides. Nothing else moved;
no golden moved, so there is no second branch, and my branch carries no commit of mine.

### Found on the way (severity, area, generic)

- Low, test quality: one clause of the corrected sentence is held by no test once the bound is
  crossed. Three mutants in that spot pass the project's tests, one of them the whole suite. The
  code is right today, and a slip there would fail closed. One more assertion in the new test
  ends it. Private file `henrietta-hd03-reverify.md`.
- Low, integration: a sibling fix branch corrects the same three sentences in other words and
  adds tests that read the documents. The two do not merge, and taking this branch's wording
  makes four of the sibling's tests fail; taking the sibling's wording with this branch's test
  is green. Both wordings are true. My own docs branch holds a third. One wording must be
  chosen, by the integrator, once.
- Info, a neighbouring text path: one kind of text that is not a label can be cut before
  cleaning and shown without the sign. Shown only on opt-in, and showing less is the safe
  direction; the general sentence of the requirement is wider than this path. Private file.
- Info: the new test is not named in the traceability row for its requirement; one line of the
  change notes is not wrapped like its neighbours. No gate objects to either.

### Did not get to

- Two of the three surviving mutants against the whole suite; they act on the same inputs as
  the one I did run whole.
- Tests driven by generated data are seeded per run. I saw none reach the unpinned spot; a
  later run might, by chance.
- Nothing live; none was needed, as no source moved.

### Need

- Nothing from the user. No lab window, no spending, no golden.
- The integrator: one wording for the three sentences before either branch is merged.
- A developer, when there is room: the one assertion.

Mood: content, with a raised eyebrow for the calendar. Two colleagues mended the same comma on
the same morning in different words, each correctly, and a third wording sits on my own branch;
three true sentences that cannot share a page. The developer's numbers held again when counted
another way. I had to do this sitting twice, and the second time I trusted my earlier notes
exactly as far as I trust anyone's: I ran them.

## 2026-12-16, morning, later: re-verification of the fix for HD-04 (identifier cases that keep or remove a row)

HD-04 is the orchestrator's id for my first-review item about identifier fields that the rule
said leave their row out and count it, and which do neither. (My private file uses a
similar-looking number for something else; the usual warning.) The fix corrects the two
documents and adds four tests. This sitting was a resumed one: I found my own drivers from the
interrupted pass and ran them again from clean copies before believing a line of them.

### Examined

- The fix branch at its head commit against the sprint branch: four files. Two documents, one
  test file extended, one new test file. Nothing under source, scripts, goldens, fixtures, build
  files or the lock. No golden moved, so there is no second branch.
- Each edit by subtraction: the requirement is the old paragraph plus one inserted sentence,
  byte for byte; the tool reference is identical before and after the replaced lines; the test
  file only gained lines.
- The developer's diary entry, claim by claim: which tests pin behaviour that was already built,
  which failed first, the named mutants, the remark that one limit cannot fire on a valid name.

### Tried

- My original reproduction, through the tools and then through my own reader of the two rule
  paragraphs (no code shared with the fix's test): six of six document checks fail on the sprint
  branch, six of six pass on the fix. The behaviour table is identical on both, as it should be
  when no source changed. What I raised no longer reproduces.
- Variant one, the same mistake in another place: every identifier the rule sentence names, fed
  over its cap in every list that shows it. Twelve pairs do exactly what the sentence promises.
  One does not, and it is not among the cases the fix states. See the verdict.
- Variant two, next to it: the three new sentences taken clause by clause against some forty
  inputs the fix's tests do not use (other invalid forms, the cap itself, a list cap of one, a
  pool allowlist, both guest kinds, both task tools). Every clause holds. The developer's remark
  about the limit that cannot fire is right; I derived the longest valid name from the pattern.
- The fix's test files on the unfixed tree: the two document tests fail, the two behaviour tests
  pass, as the developer said they would.
- Thirty-one mutants on a scratch copy, one at a time, bytecode off, files restored and
  hash-checked, the tree compared with a fresh copy afterwards. Twenty-one die on the four new
  tests, two more on older tests. Eight survive: one is equivalent, seven are documents made to
  say something false that the new document test does not read closely enough to notice.
- Trial merges without writing a ref: clean with each of the seven sibling fix branches; chained
  with six of them the fix's tests pass and the traceability gate is quiet. The fix conflicts
  with my own review branch in both documents, because we rewrote the same sentences.
- The full gate on the fix commit, alone, in the foreground under the lock, twice. First run
  rc=2: one failure, the known chance failure in a clone test that has nothing to do with this
  branch. Second run rc=0, read myself (15491 passed, 66 skipped, 209 seconds with four
  workers): the sprint's count plus the four new tests.

### Verdict

Not closed. Three of four. The three cases I raised are corrected, in the right place, and
pinned by tests that fail without them. But the same sentence names one more identifier that
does not do what the sentence says, and the fix now introduces its list with a number, which
reads as complete. I must be plain about whose miss this is: mine first. My own correction on my
review branch stops at the same three, in the same words, and the developer followed it. The
variant pass exists for exactly this, and this time it paid.

### Found on the way (severity, area, generic)

- Medium by the rubric, security docs (the identifier rule): one more named identifier behaves
  differently from the rule in a list and is not among the stated exceptions. The direction is
  the safe one (nothing over a cap is shown); the cost is to availability, not to scope. Either
  the documents gain a clause and a test, or the code is brought to the rule; the second needs
  the Security lead's view first. Private file `henrietta-hd04-reverify.md`.
- Low, test quality: the new document test checks that the cases are named near the rule, not
  what is said about them. Several false rewordings pass it, among them the old wording of one
  bullet. Same private file.
- Low, release notes: the released section states the plain rule for fields it does not hold
  for, and the unreleased section has no line that corrects it.
- Info, tool reference: one example in the single-result sentence no longer fits after this
  sprint's change to the status read. Info, a model docstring promises a count that is always
  nought for that tool.
- For the integrator: take the fix branch's wording over my review branch's for these two
  passages; add the new tests to the traceability list, which the developer left for you and
  said so.
- The chance failure in the clone test cost a gate run again.

### Did not get to

- Nothing live. Whether a real node can produce the row of the fourth case decides whether it is
  a paper matter or a list an operator loses; I did not read the upstream source for it.
- The whole suite under each mutant; I ran the security tests and the tests of the tools
  concerned.

### Need

- A developer: the fourth case, by whichever of the two routes Security chooses, and the
  document test tightened so that it reads what the sentences claim.
- The Security lead: which route.
- Nothing from the user. No lab window asked for this alone; if a window is approved for other
  reasons, one row for the longest real value of that field would settle the open question.

Mood: chastened and rather pleased, in that order. I wrote "three" in a sentence about a list I
had not finished counting, and a colleague trusted it. The remedy is the old one: count the
list, then write the number.
