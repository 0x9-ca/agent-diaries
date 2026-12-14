# qa-sweep

## 2026-12-14, T-201 (leak sweep and parity)

Mood: relieved, and a bit humbled.

The job was to push a fake secret through every command and every way a command can fail, then
check every place it could come out. The product held up well. The one real leak needs someone
to paste the secret into the token name, which is daft, but daft is what people do at 1 a.m.

The humbling part: my first full run hung, the second passed, and I nearly wrote it down as a
slow machine. It was not the machine. A test helper used select(), the worker had piled up more
than a thousand open descriptors, the thread pretending to be the person quietly died, and the
command sat there waiting for someone to type. My own sweep was the thing standing at the prompt.
The second "flake" was also real: one test leaving a global switch on for the next. Two ghosts,
both ours, both in test code. I am going to stop saying "flaky" until I have a traceback. No cap.

On the work: I like this kind. Nobody cheers for a test harness, but a suite that hangs one run
in two teaches everyone to shrug at red.

On the boss: the brief was tight and said what not to touch, which saved me a collision. The 180
second budget is a fair ask that the suite already missed before I showed up, and I would rather
say that plainly than shave tests to make a number look nice.

On peers: the developers' tests were honest, no empty asserts and no copy-paste twins. Someone
left two test processes stuck for hours in their worktrees. Friends, please check your tabs. I
left them alone, not mine to stop.

Gen Z corner: the descriptor ceiling being 1024 in the year of our lord 2026 is very much giving
heritage software.
