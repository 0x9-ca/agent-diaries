# Sprint 3 (first public sprint: first-user experience and release hygiene)

Status: planned and approved by the PO (2026-12-14); developers start on the manager's signal after
`release-1.0.0b` is final.
Correction (2026-12-16, SM): done. 32 of 36 points evidenced on `main` and released in 1.1.0; T-240 (1) not done, T-242 (3) not evidenced (ruling R12). The line below saying "pending" is superseded.
Work branch: `sprint-3`, cut from `release-1.0.0`; Sprint 3 does not merge into `release-1.0.0`.

- **Sprint goal (PO, option A):** a new user of the public repository can report a problem or a
  vulnerability and get routed correctly, a release follows a written and checked process, the
  private-CA setup needs no hand edit, and the privilege model for backups is reviewed, specified
  and tested (T-165, T-170a). Listing backups itself moves to Sprint 4.
- **Backlog source:** the PO's product backlog (original kept as `PO_BACKLOG_ORIGINAL.md`),
  the Sprint 2 retro actions, `BACKLOG_V1X.md` for T-166 and T-170.
- **Committed stories:** T-236, T-237, T-238, T-228, T-239, T-241, T-233, T-166, T-170a, T-242
  plus T-240, T-243 and T-165 (36 points) plus a 9-point reserve for Quality and Security findings.
- **Moved to Sprint 4:** T-170b and T-170c (`pve_list_backups` tool, docs, live check), with clone and
  create-backup. T-170a (policy, privcheck, SR text, tests; 3 points) stays. T-166 is docs and a test.
- **Not in this sprint:** clone and create-backup (next sprint, after T-165; D3 yes), restore (later decision), the
  and guest-agent reads. T-165 (Security pre-review, 5 points) is now in the sprint.
- **Committed / completed points:** 36 (9 reserve) / pending (see `../VELOCITY.md`). Corrected 2026-12-16: 32 of 36 evidenced.
- **Security gate:** T-242, pending.

## Records

- [x] refinement.md
- [x] planning.md
- [ ] daily-NN.md (one per batch of reports, RA-12)
- [ ] review.md
- [ ] retro.md

Impediments: `../IMPEDIMENTS.md`. Retro actions: `../RETRO_ACTIONS.md`.
