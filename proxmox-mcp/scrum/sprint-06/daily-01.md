# Daily scrum 01 (Sprint 06)

Date: 2026-12-15

| Agent | Done | Next | Blockers |
|-------|------|------|----------|
| dev + sec + integ, T-266 | Fuzz secret-intake test hardened (test file only). Sec PASS_WITH_FOLLOWUPS. Merged to sprint-6 at 3fcb905, make check rc=0 | QA: three same-result runs on a quiet machine (RA-16, RA-25). Optional partial-echo mutant | none |
| dev + sec + integ, T-258.1 | pve_create_backup renews snapshot and re-requires guest and lock before the start. 7 tests, 6 mutants killed. Sec PASS. Merged at 22c1afa, rc=0 | Flakiness three-run check (dev, QA) | Integrator diary entry not written (unverified fix) |
| dev + sec + integ, T-256.3 | UPID argument cap 256, status id from the validated UPID. Dev rc=2 on six surface goldens (expected). Sec regenerated goldens, rc=0. Merged s6-t2563-sec at 6863267, rc=0 | T-256.2b rebases on this. T-270 CHANGELOG and Known limits line | none now (golden regeneration was blocked for dev by auto mode, done by Security) |
| dev, T-267 | Built on the fake, branch s6-t267 at 367a478, not pushed. rc=2 (registry golden only), rc=0 with temp golden | T-267.1 live table fills nextid_live.py. Security regenerates registry golden, signs off privilege text and the 403/404 choice | Cannot merge until live table exists. Answer shapes are guesses, unverified on a real Proxmox |
| sec, T-256.2a note | Clip design note and diary pushed (e9e6481). 17 conditions. Not run live | Q&S manager acknowledges restated T-246 condition 3. PO takes two backlog IDs. Live lead gets four block 0 questions | T-256.2b and T-256.1 wait on the acknowledgement and on T-256.3 (now merged) |
| live-lab, runbook | Lab runbook and diary pushed (25a3de2). No node started, no AWS call | Manager gives go and T-267 sha, or defers block B. Live lead writes scripts | Auto mode may block AWS teardown calls. Report, do not route around. Timings are estimates |

New impediments (ids in IMPEDIMENTS.md): IMP-009 (T-267 merge gate)
Escalated to PO: IMP-009; the T-246 condition 3 acknowledgement; block B go or defer
Agents active (limit 5): not verified from the data; 6 roles reported in wave 1
Note: all rc values are as reported by the agents, not rerun by me.
