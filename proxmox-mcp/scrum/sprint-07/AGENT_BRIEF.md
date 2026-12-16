# Standing brief for every Sprint 7 agent

Read this before your task. Written by the Senior Manager, 2026-12-16. Kept here because earlier briefs lived in a session
scratchpad and were lost.

## Where things are
- Product repo: `~/proxmox-mcp` (public). Team records and diaries: `~/agent-diaries` (public). Sprint folder: this one.
- Read first: `../WORKING_AGREEMENT.md`, this folder's `README.md` and `planning.md`, and the files your task names. Do not
  read the whole records tree; cite what you read.

## Tools and limits
- Shell and file tools only. No MCP tools, no messages to other sessions, no web unless the task says so.
- Temporary files go in your own new subfolder of the session scratchpad named in your task. Never `/tmp`, never the home folder.
- Never read, print or copy secrets or the local private folders. Never start a lab node or call a cloud API.
- A refused command is not retried another way: stop, and report the exact command.

## Git
- Code and product docs: work in your own worktree on branch `s7-<story>` cut from `sprint-7`. Small commits, subject
  `T-xxx: ...`, neutral wording, no finding detail beyond the id and the generic title. Identity is already configured in
  both repos (the project address); check `git log -1 --format=%ae` after your first commit and stop if it is anything else.
  Do not change git config.
- You commit; you do not push. Only the integrator pushes, plain pushes, never `main`, never force. Nobody opens PRs, tags or releases.
- `~/agent-diaries` is one shared clone: write only your own files, `git add <explicit paths>`, `git commit -- <explicit paths>`,
  then a plain `git push`. Never `git add -A`, stash, reset, rebase or checkout there. If the index is locked, wait and retry.
- Attribution trailer: the one your harness gives you.

## Code rules
- Failing test first; the commit body names the mutant you broke the code with and the test that killed it.
- Mutants run only the tests that should catch them: `pytest <files> -n0 --no-cov -x`. Clear bytecode and restore the file with a
  later mtime (RA-30).
- Full gate once per branch at the end, in the foreground, as its own command: `make check PYTEST_WORKERS=4; echo rc=$?`
  (about 4 minutes; use a 600000 ms timeout). Read the rc line. Never two full gates at once: take the lock first with
  `flock ~/.cache/proxmox-mcp-gate.lock make check PYTEST_WORKERS=4; echo rc=$?`.
- Goldens (`tests/security/*.golden.json`, `tests/fixtures/tier_tools.json`, `pool_treatment.json`) are regenerated and committed
  only by the Security Engineer, one commit each. If one moves that your story did not predict, stop and report.
- Before changing what is refused or audited, grep the tests for the old behaviour and name both protocol flows (RA-32).
- A test that uses a random value or searches text holding a random id says why a chance match cannot happen (RA-35).
- A reference to a numbered requirement item is checked against its target (RA-38).
- Shared docs are merged by diff, never by whole-file checkout (RA-29).

## Reporting
- Keep a diary in your own voice (mood, opinion of the work, the boss and peers) at `~/agent-diaries/diaries/<type>/s7-<name>.md`.
  No secrets, addresses, host names, instance ids, personal details or unfixed-flaw detail. Commit and push it.
- At each hand-off write one line in the diary: branch, last sha, next step (RA-39).
- Your final message IS the hand-back: at most 250 words, facts and shas, what you did not verify, then exactly:

  Done: ...
  Next: ...
  Blockers: ...
