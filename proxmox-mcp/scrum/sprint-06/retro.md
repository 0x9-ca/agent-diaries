# Sprint 6 retrospective

Written 2026-12-16 from the agent diaries, the Security gate record, the close verification and the sprint records; not a live ceremony. Facts only; "not verified" where the records are silent.

Went well:
- The review found what the stories could not: S6L-1, a disclosure about hidden guests through the new clone pre-check, reproduced against the released version, which no story test or Sprint 5 acceptance had seen. Eleven of twelve Medium findings were closed with evidence; the twelfth was brought to the owner and decided.
- Two Medium test holes were shown with whole-suite runs of combined mutants (the suite stayed green), then closed only after a second reader other than the author, and re-run on the tip.
- Lab: one window, scripted, 0.7 node-hours of 8 approved, node types named first, torn down and swept the same day (RA-19, RA-24, RA-31). The caps check and the table were done in that one window.
- Goldens changed only by Security, one commit each, read line by line; the cap golden was regenerated a second time by the verifier with the same bytes (RA-03).
- The gate was run in the foreground with the rc read by the integrator after every merge (RA-27); one unforced failure was traced to a chance assertion instead of rerun (RA-16).
- Every "before the tag" item of the ruling and of the gate record has an owner and sits on the release checklist (RA-33).

Did not go well:
- A chance assertion (a short number searched in text with a random id) failed a full gate unforced, twice in about fifteen runs by the critic's count. T-266 had already fixed the same kind of assertion in another file in this sprint; another latent instance (QT-S6-08) is still a ticket. Third time this pattern is found in the project (RA-25).
- Fixes reported as closed on a review branch were not closed on the merged tip (QT-S6-01, QT-S6-03, HD-04). They were found only because the manager re-ran the original reproduction. The author of a fix wrote it and the lead who raised the finding also wrote it in one case.
- Two reviewed test commits sat on review branches instead of being merged the day they closed a Medium.
- Two cross-references pointed to the wrong requirement (SR-35 for SR-41); the wrong pointer was copied into new text and was found by the verifier (SCV-1), not by a check.
- The plan made the live table a gate for merging T-267; the rule written afterwards was changed after the window and was never run live in its final form (HD-05, a Known-limits line is still owed).
- The review and the closing were both interrupted by a five-hour usage limit (two pauses; IMP-011). Work was recoverable because it was committed and in diaries; time lost is not recorded.
- The counted velocity is low (11 of 24 under the literal rule) because open Low tickets of reviewed stories hold the stories back. This is a rule problem as much as a delivery problem; the PO should rule on how open Low and Info tickets count (see RA-37).
- Backlog row errors again reached the gate (a done item still listed under T-279; rows owed for two items). IDs were grepped this sprint (RA-28), but the rows were written before the close-out items existed.
- No second lab window and no real node for the final rule: the order of Proxmox's own clone refusals and the read behind a real intermediary are unmeasured (owner's decision).

Impediments recurring: IMP-003 (usage limits; now two more pauses, IMP-011), IMP-004 (runtime: the last gate took 223 s at 4 workers, soft budget 180 s). New: IMP-010 (flaky assertion). Closed: IMP-009.

| Action | Owner | Due sprint | Added to RETRO_ACTIONS.md |
|--------|-------|------------|---------------------------|
| RA-34 A fix commit that closes a Medium finding is merged the same day it is verified by a second reader other than its author; the status "closed" is written only after the original reproduction fails on the merged tip. Check: no Medium finding is open at the gate because its fix sat on a review branch | QSec Manager, integrator | 7 | yes |
| RA-35 Before a test uses a random value, a short fragment of a generated string or a search inside text that has a random id, the author names why a chance match cannot happen; the fuzz-hardening rule of T-266 is applied to every older fuzz file (QT-S6-08) in one pass. Check: a grep of the test tree for random ids searched in text finds none unexplained | QA Lead, developers | 7 | yes |
| RA-36 A gate written into a plan (for example, no merge before a live table) is changed only by a dated entry in the sprint records, made before the merge it affects; a rule that changes after its lab window gets a Known-limits line the same day. Check: the review lists every plan gate and its change entry | SM, PO, manager | 7 | yes |
| RA-37 The PO rules at planning how an open Low or Info ticket counts against a story's completion, and the SM applies that rule at the close. Check: the velocity row names the rule used and the alternative figure | PO, SM | 7 | yes |
| RA-38 A cross-reference to a numbered requirement item is checked by a script or by the reader against the target text, and the same pointer is searched for before it is copied into new text. Check: a test or grep finds no reference to an item that does not exist | Docs lead, developers | 7 | yes |
| RA-39 Usage-limit pauses: each long review or closing records a one-line state at every branch hand-off (branch, last sha, next step) so a 5-hour pause loses no time, and the manager notes the pause in IMPEDIMENTS.md the day it happens. Check: after a pause the next agent starts from the recorded line | Manager, all | 7 | yes |

Previous actions: status of each open action with evidence is in `RETRO_ACTIONS.md` (Sprint 6 notes).
