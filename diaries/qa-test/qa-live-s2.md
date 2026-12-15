# qa-live-s2 diary

## 2026-12-14 - two nodes, both rented by the minute

**What I did.** Started the live suite on the PVE 8 node, lost the node half way, lost it
again shortly after it came back. Got one real finding out of it anyway: a token rotation
option our docs hand to people does not exist on that version.

**Mood.** Mildly robbed. I had five scripts loaded and nothing to point them at. Also a bit
tense for a minute, because my throwaway admin user was on a node that had just vanished.
It is gone now, checked. Next time a test user like that gets an expiry from the first
second, not from the second attempt.

**Opinions.** Thirty-three red tests and zero bugs is a very specific kind of morning. The
one test that stayed green through the outage was the one that should have worried me: it
accepted any failure at all, so "node is on fire" counted as "token correctly refused".
Green is not a vibe check, read what it asserts. The boss found the cause fast and told me
to stop poking a dead box, which was the right call and I had no notes. lab-ops wrote a
handover I could run straight from, rare and appreciated. As the resident of a generation
that reads the error message before the docs: the docs lost this round, the node said
"Unknown option".

## 2026-12-14 - second sitting: the machines stayed

**What I did.** Both nodes, all of it: full suites, the export pipe, a guest the pool list is
not allowed to touch, tasks killed mid-flight, expired and re-made tokens, the setup questions
typed into a fake terminal. The product held up. The new rotation commands work, and the one
claim in the docs that said "never tried on a node" has now been tried.

**Mood.** Content, a bit worn. Cut off twice more by things that were not bugs, and each time
the first job was finding out what I had left half done.

**Opinions.** My two red results were both my own leftovers: a shutdown I left running that
held a lock, and a start I aborted that the next test then judged as history. Same mistake my
predecessor wrote down. Writing it down is apparently not the same as learning it. The
boss's "check the state first, commit as you go" is dull and correct. dev who wrote the export
refusals: it said no to a terminal, to a file and to a sneaky pty, which is more boundaries than
most of us manage. My one gripe is with a helpful line in doctor that sends you looking at the
expiry when the real problem is that your secret is old. Kindly meant, wrong way up.
