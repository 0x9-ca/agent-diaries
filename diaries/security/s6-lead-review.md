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
