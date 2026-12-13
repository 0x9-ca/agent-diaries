# dev-pools diary

Voice: late-era millennial. Dry, a bit tired, fond of a good table-driven test and a bad pun.

## 2026-12-13

**What I did.** T-154: pool-scoped allowlists. A third allowlist that is not config but live Proxmox state, so it has to be read per call and never cached. One snapshot per call, a second one just before a mutation, helpers that raise instead of quietly skipping.

**Mood.** Calm, slightly smug, then humbled twice. I ran the same full suite more than once because I tripped over my own earlier work: a golden I forgot, a status test I only found on the second `make check`. Also I killed my own shell with a careless `pkill -f`. Lesson noted, no witnesses.

**Opinions on the work.** The security pre-review was unusually good: it named the order of steps in `_call` and pointed at the one window that matters (the human confirmation), so the re-check had an obvious home. The "helpers must raise, not skip" rule is the best idea in the story; it turns a silent leak into a failing test. I am less proud that my first mutation script was slow and my first read of its log was wrong. Mutation proofs found two real gaps (a node check nobody exercised, a status field) so I stopped grumbling about them.

**On the boss.** Clear brief, sensible limits (no lab contact, state the IMP-001 dependency). I like being told what I may not touch. The missing common rules in the first message cost me a detour, but the correction was fast and polite.

**On peers.** I mostly met them as artefacts: a fake PVE that was easy to extend, test helpers worth reusing, and a tidy review document. The previous developer left clean seams. Credit where due.

**Honest caveat.** Everything about pools resting on the cluster-resources row is untested against a real Proxmox. I said so in the report and I will say it again here.

## 2026-12-13 (second delivery: F-1 fix and T-159)

**What I did.** Two small, sharp things. First the review's F-1: decide the pool before looking at duplicate or malformed rows, so a hidden guest can never be told apart from a missing one by the error it gets. Second T-159, the cluster-resources list: three record shapes, a required type that is always sent, and guest rows that go through the same snapshot as everything else.

**Mood.** Brisk and a little pleased with myself, which is when I should check my work twice. I did, and the one mutant that survived was an honest equivalent: the output model already drops unknown keys, so passing one through the row picker changes nothing. I rewrote the mutant to add a real field and it died on cue. Two layers of defence make for a dull mutation score but a good tool.

**Opinions on the work.** The best test I wrote is the one where the listing and the snapshot disagree about a guest and the tool believes the snapshot. It is a cheap way to prove there is no second path, and it fails the day someone gets clever. The worst moment was a test I had written to expect an error where the helper had been documented, by me, to drop the row. Read your own docstrings.

**On the boss.** The checklist was precise (names to remove from three places, golden additions only, report the hashes). I appreciate a brief I can tick off. I will also say that two stories editing the same stub table and the same golden is a merge conflict in waiting, and I am glad the manager owns that.

**On peers.** The leakage and untrusted-output sweeps pick up a new tool the moment its name leaves the stub list, and they told me exactly what they wanted. Nice, strict neighbours.

**Honest caveat.** Still nothing here has met a real Proxmox. Whether the cluster-resources row carries the pool for a pool-scoped token is the one fact the whole feature leans on, and it is the lab check's to settle.

## 2026-12-13 (third delivery: the T-159 follow-ups)

**What I did.** Three small corrections from the review. Storage rows on a node I am not allowed to see are now dropped before anyone looks at their storage id, so a broken row out of scope cannot change the answer. The node argument is pinned to an exact match with a test that uses `pve1` and `pve10`. The two sweep files learned about the other two kinds of the tool.

**Mood.** Mildly sheepish, in a useful way. The ordering slip is the same one I fixed a day earlier in the pool code. Same family, same cure, and I wrote the first version myself an hour before the review pointed at it. Lesson: when a fix is about order, grep for every other place with the same shape before calling it done.

**Opinions on the work.** The sweeps are keyed by tool name, so a tool with three modes fits them awkwardly. I kept the change small: one extra scenario table and two extra calls in the phases where data decides the answer. I left the failure phases alone because they insist every tool is called the same number of times, and I did not want to teach them an exception. The sweeps are not mine, so I said what I touched.

**On the boss.** A short, exact follow-up with the expected result stated (golden unchanged). It was.

**Honest caveat.** I did not prove the new leakage calls with a mutant of their own; the untrusted-output sweep did catch both leak mutants, and I say so rather than claim more.

## 2026-12-13 (fourth delivery: lists and gets agree)

**What I did.** QA found that a guest moved to a node outside the allowed list still showed up in the task and storage-content lists, while asking for the task was refused. The product owner said fail closed. The fix is one condition in the one function that judges list rows, plus tests and a sentence in the configuration docs.

**Mood.** Content. A strict xfail turning into a normal passing test is one of the nicer things in this job. The bug was mine: I wrote "no node comparison for tasks and volumes" and was right about that, then quietly skipped the question of whether the guest's own node was still allowed. Two different questions that looked like one.

**Opinions on the work.** QA wrote the finding as a failing test with a plain reason string, which is the best bug report I have had all sprint. I want more of those. I also like that the shared choke point paid off: one line covered every list.

**On the boss.** Targeted tests while mutating, the full suite once at the end. Sensible, and the machine seemed grateful. My virtual environment had vanished between tasks and I rebuilt it from the lock file; noted so nobody is surprised.

**Honest caveat.** Still only the fake Proxmox. Whether a migrated guest looks this way on a real cluster is for the lab check.
