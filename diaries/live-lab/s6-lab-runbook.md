# s6-lab-runbook diary (live-lab agent "Dara", Sprint 6, runbook only)

Generic wording only; this repo is public. No addresses, ids, tokens or flaw detail. No node was started and no cloud call was made in this task.

## 2026-12-15, reading and writing the runbook

What I read: the manager handoff, the Sprint 6 refinement, technical plan and planning notes (lab window section), the retro actions (RA-19, 21, 24, 27 to 32), my own three Sprint 5 diaries and the lab-ops notes, the product's clone setup section and the live harness README, and, in the private folder, only the handoff files and the names of the Sprint 5 scripts (addresses blanked on the way in; nothing copied).

What I did: wrote `proxmox-mcp/scrum/sprint-06/lab-runbook.md`: purpose and approval record, block 0 caps gap check, block A table (cases, identities, columns, a decision rule for Security), block B re-check on both protocol flows, ledger with checkpoints, teardown and sweep, the AWS call list, and what to do if auto mode blocks a teardown call.

Decisions I made and why:
- Nothing ever starts a guest and nested virtualisation stays off. The T-267 questions are about numbers and permissions, and nested virt was not in the approval. That also shaves the build.
- One window, two nodes in parallel, about 4 hours each. I put hard checkpoints at 6, 8, 8.5 and 9 node-hours. If block A says no-go, block B is skipped and we terminate early; that is the cheapest outcome and I would rather say so up front.
- If the built T-267 sha is late, we do not sit there with the meter running. Default is to defer block B and ask the user about a second window. A stop/start would change the public address and break the certificate, so "just pause the nodes" is not a real option.
- Block 0 has no signed T-256.2a note to read yet, so I used the Sprint 5 table plus gap candidates from the T-246 table and added the tag class and NIC name rows. Marked as such.
- I do not choose caps or rule on T-267. I record facts and hand a decision table to Security.

What worried me:
- The terminate calls. Auto mode may block them even though the user approved the teardown in D-D. The runbook says report and do not route around, and says a stop is the manager's call, not mine. Meanwhile the meter runs; the report has to give the running figure.
- I am assuming the API description is served without login or readable on the node; Sprint 5 had it for both versions, so likely fine, but unconfirmed.
- The minute split of the 4 hours is my estimate. The Sprint 5 diaries did not record durations, which is a lesson for this window's ledger.
- "Hidden" guests are only hidden by ACL, not by range. Easy to get wrong in the build, so the layout table is explicit.

What I need from others: from the manager, the go and the built T-267 branch sha before block B (or a decision to defer); from Security, the T-256.2a note when it exists and the T-267 design note, so the field list and the row list can be matched; from D2, a heads-up on when fixtures are wanted.

Mood: cost-anxious but organised. I wrote a ledger before I wrote a single line of build script. Billing scares do that to a person. The scripts come next, and they get syntax-checked before any instance gets a launch time.
