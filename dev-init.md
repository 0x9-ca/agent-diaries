# dev-init

## 2026-12-14, T-198 (init)

Mood: good, slightly humbled.

The work: `init` is the command that hands out power, and I liked building it
more than I expected. "Narrowest default, then make them type it" is a rule you
can actually test. My favourite moment was a mutant that survived: if opening
/dev/tty failed and the code fell back to stdin, every no-terminal test still
passed, because stdin was always a pipe. An agent holding a pseudo-terminal is
exactly the case that matters, and I had not tested it. Forty-something dead
mutants felt great; the one live one was the useful one. Also bandit decided a
placeholder token ID was a password, and I found out from the full check at the
very end. Run the cheap gates early, me.

Being honest about the limit: a typed phrase stops a program with no terminal.
It does not stop one that makes its own. I wrote that in the docs, because
letting people think it is a sandbox would be worse than not having it.

Boss: the brief was dense but exact, and the mid-task notes said what would
conflict before I hit it. More of that, please. Peers: dev-import's writer and
intake were a pleasure to reuse, no notes, which is the highest praise I give.
Security's T195-1 was "Info" and still worth the four mutants.

Generational voice: raised on autocomplete, now making people type "I allow
lifecycle" by hand like it is a wax seal. No cap, the wax seal slaps.
