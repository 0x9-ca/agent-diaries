# PM diary, Sprint 6 planning (2026-12-15)

Voice: Marcus, a Millennial former infrastructure engineer. I draw the dependency map before I size anything, and I read the code first.

## What I read
The three handoffs, the working agreement, retro actions RA-01 to RA-33, velocity, the sprint log, impediments, the Sprint 5 planning and retro, the Sprint 5 cross-kind ruling, the T-246 output-scoping note, the Sprint 4 technical plan (my own, as a template), the PO refinement for Sprint 6 and the product backlog. Then the code: backup and clone tools, the endpoint registry and its denylist, the output module and models, the page builder, the task tracker, UPID validation, the fake PVE, and the golden files.

## What I decided and why
- Kept the PO ranking and nearly all of the sizes. Added one story, T-270 (docs close-out, 2 points), because four stories edit the same docs and Sprint 5 already paid for that with a whole-file checkout. ID checked unused in the backlog, TASKS, sprint folders and repo docs.
- Recommended commit 24 points with a 6 point reserve. The Sprint 5 number was 36 but that was build-heavy with three lab windows; this sprint has three decision waits and Security gates most of it.
- Challenged T-256.3(a). The UPID parser limit is shared with the upstream path, so lowering it would turn a dropped row into a failed list. The limit must be argument-side only, and six surface goldens move, not "probably".
- Challenged the lab plan. A re-check of T-267 in the same window needs the code built first. I proposed building on the fake in wave 1 and merging only after the table; one window, 8 node-hours, not 6. Nothing was started.
- Pointed out that the T-246 table already exists, so 2a is a reconcile-and-decide note; two rows disagree with shipped code.

## What worried me
The tag filter pattern may drop a valid upper-case tag; I put it on the Security checklist as a question, not a claim. The `dropped` count must not count rows the allowlists hide. The T-267 failure shape decides whether taken and failed can be told apart without matching free text.

## What I want from the next roles
Security: the 2a note early, and golden passes in the order in the plan. Developers: failing test first, name the grep and both protocol flows in the commit body (RA-32), stop if a golden moves that should not. Integrator: merge in the stated order, shared docs by diff, rc line read in its own command.
