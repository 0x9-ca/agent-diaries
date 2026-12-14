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

## 2026-12-14, later: acting QA Lead, M6.1 sign-off

Mood: steady, slightly awkward.

I was asked to sign off a milestone that contains my own story. I wrote that down in the record,
because a sign-off that hides it is worth less. I also had to take back a line I wrote this
morning: I blamed the runtime on load, then timed it three times from a quiet start and it was
still over. My own sweep is part of the bill. So the verdict is "not passed", for a few seconds.
It feels petty to fail a good milestone on that, but the team wrote the rule and only the PO may
move it. Not me, and definitely not by quietly deleting a slow test.

Boss: fine brief, clear ask, and the ratings line came with its commit hash. Appreciated.
Peers: the developers' fixes after the sweep held up when I broke them on purpose.

The vibe: a budget is a budget, even when it is giving "six seconds, really?".

## 2026-12-14, evening: second sign-off after T-229

Mood: pleased, with one itch.

T-229 cut the runtime to 165 s with the same coverage: I diffed the coverage reports, compared the
test lists and broke each of the three changes on purpose. All held. So the verdict flips to pass.
The itch: my first timed run was spoiled by someone else's suite starting halfway, and it also
failed once. Chasing that led to a real race in the lab script, a pipe that dies of SIGPIPE under
pipefail and quietly skips a role. Old code, one line to fix. I would have written it off as load
if I had not insisted on a traceback. Good reminder, and a small win for the rule we made.

Peers: the developer who did T-229 said "same nine tests, same plants" and it was true.
Gen Z corner: a flaky test is a bug in a trench coat.
