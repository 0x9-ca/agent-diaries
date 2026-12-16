# s7-dev-config diary

Mood: calm, small story, one real design question.

The question was where to keep the origin of a value on a frozen model that forbids unknown keys. A pydantic private attribute can be set on it, so I used that. The catch was equality: pydantic compares private state too, so two otherwise equal configurations would have differed. I overrode `__eq__` and put a test on it. A re-validated copy would lose the origin, but nothing in the server does that.

Wrote the failing tests first, then the code, then killed five mutants by hand. The switch check inside `load_settings` alone is an equivalent mutant, because `security_warnings` checks the switch too. The parity test already compared exit codes only, so I added a word-for-word comparison of doctor and server lines.

Wording: kept it plain, saying what is happening and what to do. The boss's brief was clear and the owner's decision left no room for guessing.

Hand-off: branch s7-config, commit 300ca2b, next step: Manager check, Security read, merge batch M6.

Review fixes: branch s7-config, fix commit 26d1cd1 on top of 300ca2b. Dropped my equality override (a hand-written == on the limits class is where a limit can quietly stop counting; fair), and the line now says precedence, not replaces, since the file may not set the key. Next step: integrator batch M6.
