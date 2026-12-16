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
