# Sprint 7 candidates

Product Owner, 2026-12-16. Source: the Sprint 6 Security gate record (24 items marked "ticket
after the tag"). Rows are in `docs/PRODUCT_BACKLOG.md`, ranks 29 to 36. Not a commitment: the
Senior Manager sets the release number and the Sprint 7 scope at planning.

## Order

| Order | Row | Items | Why here |
|---|---|---|---|
| 1 | T-274 | S6L-5, S6L-I1 | Registry and backstop; closes a security gap in the guard itself, golden needs Security |
| 2 | T-276 | QT-S6-05, QS6-LIVE-3, QS6-LIVE-4 | Tests around the free-number read, the newest security check |
| 3 | T-277 | S6L-9, QT-S6-08, AC-02 | Test holes in existing filters and the backup re-check |
| 4 | T-280 | HD-16, AC-03 | Release verification; due right after the first publish, cannot wait long |
| 5 | T-273 | S6L-4, HD-07, S6L-10, QT-S6-06 | Output shaping Lows |
| 6 | T-275 | S6L-7, HD-18, QS6-LIVE-8, QT-S6-12, S6L-I2, QT-S6-07, AC-07 | Hygiene; AC-07 waits on the HD-04 decision |
| 7 | T-279 | HD-17, AC-06 | Docs, small; take it if there is room |
| 8 | T-278 | QT-S6-09 | Needs a lab window the repository owner approves; stays out unless approved |

Existing open rows (T-253, T-254, T-268, T-271, T-272, T-258.2, T-263.x) compete with these at
planning; T-253 and T-254 were stretch in Sprint 6 and not done.

## Notes

- No item is High or Medium; none blocks the tag.
- Items needing a golden change: T-274, possibly T-273 and T-275. Security regenerates and reads them.
- Count check: 4 + 2 + 7 + 3 + 3 + 1 + 2 + 2 = 24 gate items, all placed.
