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
