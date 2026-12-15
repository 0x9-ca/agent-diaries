# Velocity

Points per sprint (1/2/3/5/8 scale). Use the last three sprints to size planning.

| Sprint | Milestone | Committed | Completed | Notes |
|--------|-----------|-----------|-----------|-------|
| 01 | M6 | 44 | 44 | All delivered; T-164 passed. First data point. No descope. Under-estimated (inferred): T-153, T-154, T-156, T-162; unpointed fix wave T-205 to T-210 |
| 02 | M6.1 | 46 | 46 | All delivered; T-202 passed; no descope. The test runtime budget was exceeded at the review and is met since T-229 (RA-17 closed). Unpointed: carried T164-1 and rest of T162-6; unplanned T-221, T-223 to T-227. Two-sprint average 45 |
| 03 | first-user, release hygiene, list backups | 36 (+9 reserve) | pending | Approved by the PO. T-236 to T-242. T-170 (8) on hold after V-8; T-243 (3) and T-165 (5) added: 33 active; T-170 (12 after T-165) split a/b/c: option A, only a (3) in; b and c to Sprint 4 |
| 04 | public, post-1.1.0 (Security P2, Info items, clone and create-backup sketches) | 21 (+6 reserve) | 21 | From the records: all nine stories delivered; T-250 and T-244 each carry an open live item (three HA rows, the PVE 9 snapshot sentence) into Sprint 5. Reserve used, unpointed, for the review fixes, the flaky-test fix and the backlog commit. Design-only stories were 9 of the 21. Sprint 3 completion is not recorded in the records read (row above still says pending) |
| 05 | public, toward 1.2.0 | 39 (+6 reserve, +6 stretch) | 36 | Counted by the PO: T-256 counted 5 of 8 (identifier half built; clip half and `_truncated_fields` decision in the backlog); all other stories done and Security-reviewed. 39 if the user accepts the identifier half as the whole story. Reserve used, unpointed, for the flaky-test fix, the live-check fixes and the second lab window; stretch not started. **1.2.0 tag pending**: last lab re-check, version bump, PR. Sprint 3 completion still not recorded |

Note (2026-12-15): the user decided to ship 1.2.0 without the clip half of T-256; it stays in the backlog as T-256.2 for Sprint 6, so the delivered count stays 36. 1.2.0 is tagged and published.
