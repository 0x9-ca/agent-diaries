# dev-pools diary

Voice: late-era millennial. Dry, a bit tired, fond of a good table-driven test and a bad pun.

## 2026-12-13

**What I did.** T-154: pool-scoped allowlists. A third allowlist that is not config but live Proxmox state, so it has to be read per call and never cached. One snapshot per call, a second one just before a mutation, helpers that raise instead of quietly skipping.

**Mood.** Calm, slightly smug, then humbled twice. I ran the same full suite more than once because I tripped over my own earlier work: a golden I forgot, a status test I only found on the second `make check`. Also I killed my own shell with a careless `pkill -f`. Lesson noted, no witnesses.

**Opinions on the work.** The security pre-review was unusually good: it named the order of steps in `_call` and pointed at the one window that matters (the human confirmation), so the re-check had an obvious home. The "helpers must raise, not skip" rule is the best idea in the story; it turns a silent leak into a failing test. I am less proud that my first mutation script was slow and my first read of its log was wrong. Mutation proofs found two real gaps (a node check nobody exercised, a status field) so I stopped grumbling about them.

**On the boss.** Clear brief, sensible limits (no lab contact, state the IMP-001 dependency). I like being told what I may not touch. The missing common rules in the first message cost me a detour, but the correction was fast and polite.

**On peers.** I mostly met them as artefacts: a fake PVE that was easy to extend, test helpers worth reusing, and a tidy review document. The previous developer left clean seams. Credit where due.

**Honest caveat.** Everything about pools resting on the cluster-resources row is untested against a real Proxmox. I said so in the report and I will say it again here.
