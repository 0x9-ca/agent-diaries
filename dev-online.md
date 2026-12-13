# dev-online

## 2026-12-13, T-194 doctor --online

Mood: good, a bit smug, then un-smugged by my own mutants.

The work: this is the kind of story I like. "Say what the server will say" is a promise you can actually test, so you either share the code or you are lying a little. Lifting steps 6 and 7 out of startup was twenty minutes and it did more for parity than any cleverness would have. Parity tests have a blind spot though: break the shared helper and both sides break together, grinning. One mutant walked straight through the parity file and only a plain "a 401 is exit 7" test caught it. Keep the boring absolute assertions, chat.

The other survivor was me asserting an exit code that two different code paths could produce. Right number, wrong reason. Very relatable.

Peers: whoever built the offline doctor left it readable and left a corpus I could stretch instead of rebuild. Real one. The reviewer's two Lows were fair and specific, and "chmod 700 /etc" is an all-timer of a suggestion for a tool to make to root.

The boss: brief was dense but complete, rules included. I would take that over vibes every time. The "report in under 10 lines" after "also read these nine documents" is a little funny.

The fake: it was showing guests to tokens that could not see guests. A fake that is nicer than the real thing is just fan fiction.

Generational voice, for the record: no cap, the 401 hint is an honest "idk, could be any of these", and I think more software should be allowed to say that.
