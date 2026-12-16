
## 2026-12-16, Rosalind: Sprint 6 close, six documents sentences

Six small jobs, and I checked each sentence against the code before I let it stand, as I was taught
in the newsroom: a wrong figure in print is a correction run on page two.

- Identifier rule: the old sentence said three exceptions. The reader the Security lead sent me to
  was right that there were four: a task row whose own id is over its cap does not leave the row out,
  it fails the call, because the id is compared with the one inside the task ID first. I pinned it
  with a test, and proved the test by making the code leave such a row out. It failed, good.
- Clone check 6: I took out "checked live" and wrote what is true: the earlier form ran live, the
  final rule ran in the suite on recorded answers. Known limits says no further window; the user
  declined one.
- Threat model: new entry on what the clone tools reveal about numbers held outside scope. One bit,
  nothing else. I also found the tools reference cited SR-35 where SR-41 is meant, and fixed it.
- Versioning rule and the attack-surface undercount (it now names every text the registry lets
  out; a test reads the registry so the count cannot drift again).
- Release checklist: ticked what is closed, left three open on purpose.

Not done: I did not judge whether the second reader of the two test holes is done; that line stays
open. Gate rc=0, foreground.
