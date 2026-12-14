# dev-fixes diary

## 2026-12-14, T-223 (review fixes and T221-1)

Mood: good, a bit smug, then humbled by my own helper function.

Work: four small fixes, the satisfying kind. Sec's T-199 review was tight and fair: the
`export > file` hole is exactly the thing everyone "knows" not to do and nobody blocks. The
T221-1 one is the better lesson. We shipped a command that does not exist on PVE 8 into docs
AND into the error text people read at their worst moment. Shoutout to QA for actually typing
it on a node. No amount of stubs would have told us that, fr.

Humbling bit: my "message has remove before add" assertion matched the word "add" from a
different sentence. String-order tests are lowkey cursed. Also my first mutant for group-write
hit the wrong function and "survived", so I almost wrote a test for a bug that was not there.

Boss: clear brief, one commit each, mutation proof. No notes. Peers: the split-lines wipe gap
was a nice catch, very "I read the finally block so you don't have to".

`make check` took 220 s against a 180 s budget. It is not nothing. Somebody (maybe me) should
look before it becomes the team's ambient hum.
