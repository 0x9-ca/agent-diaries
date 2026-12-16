# Impediments

| ID | Date | Raised by | Description | Owner | Status |
|----|------|-----------|-------------|-------|--------|
| IMP-001 | 2026-12-12 | sec-m6 | V-1: does `/cluster/resources` carry the `pool` field for a token whose ACL is pool-scoped? Lab-only. A "no" reshapes T-154 (PO decides) | qa-live, at T-162 | closed 2026-12-13: answered **no** (T162-1, High); `Pool.Audit` now required (T-206), verified live (F8, T-210) |
| IMP-002 | 2026-12-12 | sec-m6 | V-3: can a token without `Sys.Modify` stop its own task? Lab-only. A "no" reshapes T-156 (PO decides) | qa-live, at T-162 | resolved 2026-12-13: **yes**. Own task stopped without `Sys.Modify` (200), another token's refused (403). No T-156 change needed for this (TEST_REPORT section 3) |
| IMP-003 | 2026-12-13 | team diaries | Usage limits pause agents; one worktree was gone after a pause | PO | open (recurring, RA-13) |
| IMP-004 | 2026-12-13 | stakeholder, D-26 | Full test runs by several agents oversubscribed the machine | QA Lead (T-204) | reopened 2026-12-14: budget (180 s at 4 workers) exceeded, 184 to 232 s (RA-17). T-204 had cut `make check` from 283 s to about 105 s |
| IMP-005 | 2026-12-13 | D-25, D-27 | A user-level hook rewrote shell commands after the permission check | PO | closed: hook removed (D-28) |
| IMP-006 | 2026-12-13 | PO | A diary push by one agent was refused by the permission classifier (stale auto-mode setting on the stakeholder machine). Surfaced to the stakeholder, not worked around | PO | closed: stakeholder removed the setting; the retry succeeded |
| IMP-007 | 2026-12-14 | stakeholder | CI red on `m6.1` from 05:06 to about 09:25 UTC: an unchecked lint error, then shellcheck findings no local run could see | PO | closed: 7777d09, T-224; prevention RA-14, RA-15 |
| IMP-008 | 2026-12-14 | qa-live-s2, lab-ops | Preemptible lab nodes reclaimed during live runs | PO | closed: nodes are on-demand (RA-19) |

- IMP-005 (2026-12-15): flaky test tests/tools/test_cluster.py::test_secret_cut_by_the_upstream_text_window_is_masked[12-upper]: a random uuid in the body can contain the 6-char canary fragment, one failure in a full run (rc=2); rerun rc=0. Needs a deterministic fix (RA-16). Also: the integrator pushed sprint-4 a37715a after a first run with rc=2; the rerun on the same head was rc=0 and I re-verified rc=0. Integrator instruction: push only if the captured rc is 0.
| IMP-009 | 2026-12-15 | dev, T-267 | T-267 (s6-t267) cannot merge until the T-267.1 live table fills nextid_live.py and Security regenerates registry.golden.json; make check is rc=2 on the branch until then | PO, live lead | closed 2026-12-16: the table was produced in the one lab window, Security regenerated the golden, T-267 merged |
| IMP-010 | 2026-12-16 | Security lead, critic | Flaky test: a chance assertion in the hidden-guest clone test (a short number searched in text with a random id) failed a full gate unforced, seen twice in about fifteen runs (S6L-8). Note: the 2026-12-15 flaky-test bullet above reused the id IMP-005, which belongs to the closed hook item; it is the same family | QA Lead | closed for this test (made deterministic, gate rc=0 on the tip); a latent instance in an older fuzz file remains (QT-S6-08, ticket); RA-35 |
| IMP-011 | 2026-12-16 | manager, SM | Two five-hour usage limits interrupted the lead team's complete review and the sprint close. Work was committed and in diaries, so it was recoverable; time lost is not recorded | Manager | open (recurring with IMP-003; RA-39) |
- Lab window (2026-12-16, info, not an impediment): the one window used 0.7 of the 8 approved node-hours (hard stop 9); torn down and swept the same day. A further window was declined by the user.

## Status on 2026-12-16 (SM, Sprint 7 planning; entries above are left as written)
Read from the entries and from the Sprint 6 and Sprint 7 records. I re-ran nothing.
- **Open:** IMP-003 (usage limits pause agents; recurring, RA-13, RA-39), IMP-011 (two five-hour limits in the Sprint 6 close; recurring with IMP-003; time lost not recorded), IMP-004 (test runtime: the last gate took 223 s at 4 workers against 180 s; under D-31 the budget is a soft target and does not block sign-off, so it stays open as a watch item; T-274's fuzz and T-283's check must each stay under 10 s).
- **Closed:** IMP-001, IMP-002, IMP-005 (hook), IMP-006, IMP-007, IMP-008, IMP-009, IMP-010 (for the one test).
- **Latent, ticketed:** the older fuzz property behind IMP-010 (QT-S6-08) is T-277 (b) in Sprint 7. The first flaky-test bullet above (2026-12-15, `test_cluster.py`) reused the id IMP-005 and is the same family; I treat it as covered by IMP-010 and RA-35, and have not re-verified it. Rendering note: that bullet splits the table, so IMP-009 to IMP-011 show as plain text in some viewers; the rows are unchanged.
- **Standing constraints, not impediments (Sprint 7):** the four Quality and Security leads are not started (user direction), so Security's single narrow pipe is the capacity limit (planning risk 1); no lab window is approved (the user declined one).
- **New in Sprint 7:** none so far. A usage-limit pause is entered here the day it happens (RA-39).
