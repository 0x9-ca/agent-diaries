# Sprint 8 candidates

Product Owner (Odile), 2026-12-16; written down by the Scrum Master from the PO's message. Rows are in `docs/PRODUCT_BACKLOG.md` (T-285 to T-289 and the older rows). Not a commitment: the Senior Manager sets the release number and the scope at planning. Points are not set here; the team sizes at planning.

## Order

| Order | Row | Why here |
|-------|-----|----------|
| 1 | Release 1.4.0 from Sprint 7 (release work, no row) | Version, date, gate on the exact commit, PR. T-273 changes the shown tags, so it is a minor. Owner question R13 (an independent review by the Quality and Security leads before the tag) goes first |
| 2 | T-285 (hardening, Low) | The only open security row; small; waiting since R20 |
| 3 | T-287 (signal tests, Low) | A gate that hangs or fails depending on how the run was started costs every later sprint (R30) |
| 4 | T-286 (test run time, Info) | 216 to 289 s against the soft 180 s budget; straight after T-287 so the gate stays usable |
| 5 | T-289 (PEP 740 signature check, Low) | Closes the one gap the provenance record still states; no code; needs network (R11-style approval) |
| 6 | T-253 (check-only mode for `init` and `token import`) | Most first-user value left, but a Security-gated secrets path; reserve Security time, it was not reached in Sprints 6 or 7 |
| 7 | T-288 (hygiene, Info) | Do it with T-286 where they touch the same test files |

Senior Manager's recommendation: T-285 is built and merged before the 1.4.0 tag, so ranks 1 and 2 change places; the release ships with it. (The table above is the Product Owner's proposal and is left as written.)

Any row from the Security Engineer's Sprint 7 gate goes above rank 3 if it is Medium or higher; none is known to the PO.

## Left out or held
- T-282.2 (refuse the three settings at start-up): held for a major release (owner decision D8, 2026-12-16). Not scheduled.
- T-278 (repeatable live test): left out; needs a lab window the owner declined. Reopen only on owner approval.
- T-258.2 (per-node backup lock): decline; Proxmox's own node lock is the control and no queueing problem is reported.
- T-263.1 (a): decline (a model pattern is weaker than the parser; Security to confirm). T-263.2: leave as documented (fails closed).

## Carried into Sprint 8 by the Sprint 7 retro
- Standing brief: never switch branches in the main checkout; work in your own worktree.
- Standing brief: Security words every public backlog row about an open security item.
- Retro actions RA-40 to RA-43 (story briefs state the outcome; whole-tree grep before a docs story; Haiku changes read in full; the reviewer runs a mutant of their own and a before-and-after comparison where it applies). Watch items: the single test lock, and run time (T-286).
