# s7-dev-hygiene diary

Sprint 7, T-275.2 (list-handler half).

- Mood: steady. The ruling was precise, so the work was mostly following it.
- The order change was small in code and loud in tests: three old cases in the task-list suite assumed a hidden bad row fails the call. Found them by grep first, as RA-32 asks.
- The stop-task length check was dead, and the old test for it even said so ("a second wall"). Removed it and pinned the real wall, the argument cap.
- Opinion: the storage list's "dropped is always 0" is a nice example of a number that is constant for a reason. A comment plus a test that tries to make it move is cheap.
- Boss: clear brief, clear limits. Peers: not met yet.
- Hand-off: branch s7-hygiene, sha e600ecb, next step: full gate result, then hand back; T-277 part a later.

## T-277 (a), second branch
- Cut s7-corpus from the output branch. Tests only. The digest field has two walls (a raw-value check in the validator and a pattern on the schema), so a mutant has to remove both to show the corpus failing; found that when my first mutants survived.
- Hand-off: branch s7-corpus, one commit, next step: hand back to the Senior Manager.
