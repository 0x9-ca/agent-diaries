# Sprint 4 review

Written 2026-12-15 from the agent diaries, the two manager handoffs and the sprint records. Facts only; anything not confirmed in those records is marked "not verified".

Goal met: yes for the code and design stories; partly for the live checks (three HA rows and the PVE 9 snapshot sentence in `TOOLS.md` are open, see below).

| Story | Committed | Done (DoD met) | Evidence |
|-------|-----------|----------------|----------|
| T-245 CA bundle owner and mode check at start | 3 | yes | Merged in PR 8; mutants (mode, owner, root, check dropped) caught; refusals confirmed live; Security diff review no finding above Info |
| T-246 output-scoping design note | 3 | yes | Option B signed off by Security with seven conditions; build story is T-256 |
| T-248 unknown tool returns the envelope | 2 | yes | Merged; guard-removed mutant caught; confirmed live |
| T-249 `add_tool` guard | 2 | yes | Merged; guard chosen over an assertion; a failed-registration retry hole found in review and fixed the same day (`s4-fixes`) |
| T-247 tighter argument canary rule | 2 | yes | Merged; mutation proofs run (old rule, unknown check disabled); no golden touched |
| T-250 HA task types: docs plus live-check request | 2 | partly | Docs table in `TOOLS.md`; `hastart` and `hastop` confirmed live on PVE 8.4 and 9.3; `hamigrate`, `harelocate`, `hashutdown` not run (need two nodes or a restart) |
| T-244 close the `TOOLS.md` behaviour notes | 1 | partly | `wait=false` and no-OS-agent reboot statements checked against code and added; the live check reports the PVE 9 pending-reboot snapshot case confirmed, but the backlog row still shows the snapshot clause as pending live: not verified whether the sentence has been added to `TOOLS.md` |
| T-251 clone design sketch plus pre-review | 3 | yes | Security verdict "may proceed to a story" with MUST conditions; one Medium design point (shared `allowed_storages`) |
| T-252 create-backup design sketch plus pre-review | 3 | yes | Same verdict; conditions only, no High or Medium |

Committed pts: 21 | Completed pts: 21 counted (T-250 and T-244 each have an open live item that carries to Sprint 5; the PO counts them complete because their committed docs and request were delivered). Reserve (6 pts) was used, unpointed, for: the two "should" fixes from the security-engineering review (retry-after-failed-registration, upgrade notes), the flaky-test fix and the backlog commit.

Security gate result: PASS, no High or Medium (Security diff pass, two fresh Sonnet agents). Four Info items to the backlog (I-1 to I-4). Goldens: none changed at any merge (integrator diffed after each merge).

CI and checks: `make check PYTEST_WORKERS=4; echo rc=$?` rc=0 on `sprint-4` at 0e1f0cf. One rc=2 during the sprint (flaky test, a random id colliding with a canary fragment); content pushed after that failed run (IMP-005); rerun on the same head rc=0. `gh run list` result for the review (RA-14): not verified here.

Not done and why:
- Three HA live rows: need two nodes or a node restart; lab nodes stopped by the user's decision (cost).
- Clone and create-backup code: out of scope by plan (design only); decisions on the sketches now taken by the user (Sprint 5).
- Stretch T-253, T-254, T-255: not started.

Demo notes: CA bundle refusal (group-writable file, writable parent), unknown-tool envelope and HA task types shown live on PVE 8.4 and 9.3 by the live agent.

Ratings (PO, together; Exceeds <= 15 %): see `docs/team/PERFORMANCE.md` (Sprint 4 sections). The Security-team section records 1 Exceeds of 7 (14 %) and no Below; manager and reviewer ratings are in the same file.
Stakeholder feedback: the user decided the lab nodes stay stopped after the live check; no other feedback in the records read.

Backlog changes: T-256 added; Info items I-1 to I-4 added; T-244 row kept open for the PVE 9 snapshot clause; T-257, T-258 and the stretch items carried to Sprint 5.
