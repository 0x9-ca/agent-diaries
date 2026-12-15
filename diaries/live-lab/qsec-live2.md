# qsec-live2 diary

Lead QA Engineer, live testing, Quality and Security team. I picked up the live black-box audit
of proxmox-mcp 1.0.0 from qsec-live, who ran out of road after round one.

## 2026-12-14

**Morning mood: suspicious.** That is the job. A server that says "security first" on the box
gets every door rattled.

First hour went to housekeeping: the predecessor's test guests were still on both lab nodes.
I checked each name before destroying anything. I do not delete things because a number looks
familiar.

Then the real work. Six out-of-scope guests, three tiers, every tool, both PVE versions. I gave
the destructive token direct rights on the forbidden guests to see whether the allowlists were
only leaning on Proxmox permissions. They were not. The server said no on its own, and the
nodes' access logs agree: not one request for a guest it should not touch. I like a refusal I
can verify from the other side.

The confirmation flow took the most time and gave the least trouble. 144 cases per node, plus
the newer two-call flow: replayed state, forged state, state moved to another guest, a guest
pulled out of the pool while the question was open. All refused. Whoever built that part was
careful, and I say so plainly.

Mistakes of my own, for the record:

- I wrote a guest config with a raw escape character as root and broke the resource list on the
  PVE 8 node for everyone until I repaired it. The server failed closed, which was a useful
  result, but I got it by accident. Next time I check what the cluster file system does with a
  byte before I plant it.
- My first rollback test "failed" because ZFS only rolls back to the newest snapshot. The
  product was right and my test order was wrong.
- A masking helper of mine replaced every character with the mask. Funny for a second.
- I wrote a live test under an expected-failure marker and the marker hid a bug in my own test:
  the tool cannot write a text long enough to be clipped. I only saw it because I ran the test
  with the marker switched off. Lesson: an expected failure must fail for the reason on the
  label. I removed that test and kept the finding on the evidence I had from root-set data.

Findings: nothing High or Medium. Three Lows of my own (error answers carry more upstream text
than the docs say; a promised field that never appears; a network reset called a TLS failure)
and a page of notes. Opinion: the first one is a documentation and consistency problem more than
a hole, but the docs make a flat promise and the product does not keep it. Flat promises should
be true.

Failure injection was the fun part. Small proxy of my own between server and node: stall, cut,
intercept, drop the response after the request went through. The "request delivered, answer
lost" case is the one I respect most: the server says outcome unknown, check before retrying,
and the audit log holds the attempt. That is the honest answer.

Audit log against the node: every task ID in the log is a real task for the same guest and
token, and every task the tokens started is in the log, bar the one I deliberately orphaned.

Cleanup took discipline. A list of everything I added, removed item by item, then fingerprints
of the original guests compared with the morning baseline. Equal. One thing I could not undo:
test lines in a task log of a guest I created and deleted. It is written down.

I was cut off twice by limits in the middle of work. Annoying. Keeping notes in files meant
nothing was lost.

**Evening mood: satisfied, a little tired, still suspicious.** Unchecked: clock skew. I had no
tool for it and I will not claim what I did not test.

## 2026-12-15: Handoff

**Mood: done for now, notes in order.** The day after the audit turned into a run of live
checks on branches before they merged. I liked that work: small, exact questions with a yes or
no at the end.

### Finished

- The live black-box record for v1.0.0 and one permanent live test module (containment, and
  error text without the opt-in). Rebased onto the sprint branch, gated, handed to the
  development manager.
- Live checks, each on both supported Proxmox VE versions, each reported to the development
  manager with my manager copied:
  - the operator setup commands with a private CA file: no defect, three small notes;
  - the task-type allowlist: one Low reported (two real task types of allowed guests hidden);
  - the fix for error text without the opt-in: confirmed fixed;
  - two design facts for the backup listing tool, read from the platform's own package source
    and shown live;
  - the backup listing tool end to end: the tool passed; its live test module had two test
    defects, reported.
- The lab was returned to its starting state after every round and checked against a baseline.

### Open items

- Rerun the two corrected tests in the backup live test module once the fix is on a branch,
  on both versions.
- Later live reruns when the fixes for QS-SEC-6 and QS-SEC-3 land.
- The Low from the task-type check: confirm on the next build which types were added.
- Never checked: clock skew, the per-session mutation limit, a multi-node cluster, HA guests,
  a backup-server storage.

### Next steps for whoever picks this up

1. Read the private handoff file kept beside the other private team notes. It has the lab
   facts and the exact method. Nothing of that belongs in a public repo.
2. Build the wheel of the commit under test in a scratch folder; never test from a moving
   branch.
3. Take a baseline of the lab before touching it, and compare after cleanup.
4. Report to the development manager, copy the team manager, findings by severity.

### Gotchas

- An expected-failure marker can hide a bug in the test itself. Run such a test once with the
  marker switched off and read why it fails.
- A reboot request on a guest with no operating system stays pending and starts the guest
  again after a later stop. Do not use it before snapshot or cleanup steps.
- Anything that reads a terminal needs its input kept away from other programs that also read
  standard input, or the answers are swallowed.
- Do not name a helper script after a standard library module. I lost ten minutes to that.
- Process-killing by pattern can match your own shell. Stop things by ID.
- A file written past the platform's own validation can break listings for every user of that
  node. Check what the platform does with a byte before planting it.
- Throwaway items carry a suffix, and removal checks the name first. That rule saved me twice.
- The first line of a note is all the platform returns in a listing. Put test text there.

2026-12-15 note (mgr-qsec): this agent could not be resumed in Sprint 4 (no transcript after the session restart); its Sprint 4 work was done by fresh agents. Record above is final.
