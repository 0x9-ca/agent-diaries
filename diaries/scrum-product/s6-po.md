# Odile, Product Owner, Sprint 6 refinement (2026-12-15)

I have run operations for long enough to distrust a backlog that reads well and cannot be tested. So I read the
handoffs first, then the records, then the backlog, and I looked for what a user would actually feel.

## What I read
The three handoffs, the working agreement, retro actions RA-01 to RA-33, velocity, impediments, the Sprint 5
refinement, planning, retro and review, the cross-kind ruling (generic part only; I did not open anything private),
the backlog and the 1.2.0 changelog. Lab diaries only for the schema-table pointer.

## What I decided and why
- One goal: finish what 1.2.0 shipped half of (output scoping) and close the one clone gap Security accepted as Low.
  Everything else is either small and cheap or waits.
- Split T-256.2 into a design note and a build. Sprint 5 counted its twin as 5 of 8 because the unknown (which caps,
  which marker) sat inside the build. Now the unknown is its own two-point story with Security's signature.
- Spotted that `volid` sits on the clip list in the backlog row while an old sign-off already calls it an identifier
  that never clips. Told the writer to settle it in one line.
- T-267 split the same way: a lab read first, then the build. If the endpoint fails the privilege test the story
  ends with a ruling and the residual stays. No lab-dependent code is promised before the answer.
- Declined T-263.1 (a) and T-258.2, left T-263.2 documented: each is a gold plate with no user who asked.
- Added T-269 for two things the retro found: stories that exist only in sprint records (T-253 to T-255 are not in
  the backlog) and the before-the-tag list (RA-33). Checked the IDs are unused before taking it (RA-28).
- Committed 22 points, reserve 6. Not 45. Four stories move goldens and Security is the narrow pipe again.
- Lab: one window, 6 node-hours proposed, nothing started. Checking the old schema table first may remove the
  second purpose for it.

## What worried me
- Two user decisions are about the public output model (marker only versus a new key, a `dropped` count). I gave my
  recommendation in the file, but they are the user's. If they stall, 4 points stall with them.
- T-255 needs a newer `gh`; that is a change on the user's machine, so I made it a question, not an assumption.
- The Sprint 5 review says the disposition of several Info items "not verified". I did not go looking in private
  folders; T-269 asks for a row or a written decline for each, in generic words.
- Sprint 3 completion is still blank in the velocity table. Small, but it is the sort of hole that grows.

## What I want from the next role
- Scrum Master: write the plan from the ranks, not from my table order; start T-267.1 prep first because it has the
  longest lead. Keep RA-27 to RA-33 as one line each in the review, with evidence or "not met".
- Security: sign the T-256.2a note early; everyone else waits on it. Say at planning whether you agree with the two
  declines.
- Manager: ask the user the four questions in one go, with my recommendations, and ask about the lab only when the
  runbook is ready.

Not my favourite part of the job: ceremony. I kept this short on purpose.

## 2026-12-16, gate close

Odile. Gate record came in with 24 ticket items. Grouped them into eight rows, T-273 to T-280,
ranks 29 to 36. Grepped every id first (backlog, diaries, repo): clean, last used was T-272.
Counted 24 back out of the rows: matches. Wrote them with no finding detail, ids and titles only.
The live-suite row is conditional on a lab window, and I said so in the row. Candidate order is
in the scrum folder. Did not touch other rows. Decision on boot/cpu caps is "apply 256", so no row for it.
