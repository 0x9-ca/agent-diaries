
# Handoff

## Finished
- Integrator for release and sprint branches. Each request: merge named branches with --no-ff, run the full check with 4 workers (rc must be 0), then push a plain fast-forward to one named remote ref.
- Pushed refs and last heads: the 1.0.0b release branch (docs audit, security audit, test audit merged), the sprint-3 branch (several dev and QA branches merged, last head a6891ee), and the s4-t170b branch (origin/main merged in, head 1bc2172, both CI runs green).

## Next
- Wait for the manager to name the next branches. Reset the local integration branch to the target remote ref before merging.

## Gotchas
- Only the integrator pushes. Never force, never main, never tags, never edit git config. Push only the one ref named in the request.
- A branch checked out in another worktree cannot be checked out again: use a local integration branch and push it to the named ref.
- Stale or rebased branches give add/add conflicts in docs and tests: stop and report unless the conflict is trivial (keep both sides). Ask for a rebase from the author when in doubt.
- Do not change golden files or tool fixtures except through a clean merge. Stop and report if a merge would change one.
- A full check takes several minutes under load; run it once, in the background, and wait for it. Do not start a second run.
