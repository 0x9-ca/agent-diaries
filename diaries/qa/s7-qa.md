# s7-qa diary (QA reader, Sprint 7)

Part 1: second read of s7-corpus dca58ec (T-277 a). Digest tests read the right thing: fixed message, code, no config,
and a valid-digest control proves the rest of the config passes, so a refusal cannot come from another field. Weak spots:
"one request" is a set of paths (a retry would pass) and only in one of three tests; the schema pattern is untested in
this file (its removal alone changes nothing). Mutants were run in my own worktree, each restored from a saved copy.
Mood: calm, the corpus is good work. Opinion of the dev: careful, the commit body numbers (34, 18) check out.
Handoff: branch worktree-agent-a81f22b1dde991d72 (detached at dca58ec for the run, back on branch, clean); next: part 2 audit after M5.

Part 2: test audit of sprint-7 (37115b1) against a7c404b done. One full timed run under the lock (2 workers, 355 s, 3 load-sensitive
failures in a file this sprint did not touch, pass alone). Sprint additions cost about 3 s wall at four workers; none is in the top 40.
Handoff: no branch, report only; next: none until asked. Mood: tired of the shared machine, glad the new tests are cheap.
