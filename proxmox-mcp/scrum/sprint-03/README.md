# Sprint 3 (first public sprint: first-user experience and release hygiene)

Status: planned and approved by the PO (2026-12-14); developers to be started.
Work branch: `sprint-3`, cut from `release-1.0.0`; Sprint 3 does not merge into `release-1.0.0`.

- **Sprint goal (proposed):** a new user of the public repository can report a problem or a
  vulnerability and get routed correctly, a release follows a written and checked process, the
  private-CA setup needs no hand edit, and an operator can list the backups of the guests the
  server may see.
- **Backlog source:** the PO's product backlog (original kept as `PO_BACKLOG_ORIGINAL.md`),
  the Sprint 2 retro actions, `BACKLOG_V1X.md` for T-166 and T-170.
- **Committed stories:** T-236, T-237, T-238, T-228, T-239, T-241, T-233, T-166, T-170, T-242
  plus T-240, T-243 and T-165 (41 points) plus a 9-point reserve for Quality and Security findings.
- **On hold:** T-170 `pve_list_backups` (8 points) after V-8: listing backups needs privileges no role may
  hold (SR-35). T-166 is now docs and a test.
- **Not in this sprint:** clone and create-backup (next sprint, after T-165; D3 yes), restore (later decision), the
  and guest-agent reads. T-165 (Security pre-review, 5 points) is now in the sprint.
- **Committed / completed points:** 41 (8 on hold) / pending (see `../VELOCITY.md`).
- **Security gate:** T-242, pending.

## Records

- [x] refinement.md
- [x] planning.md
- [ ] daily-NN.md (one per batch of reports, RA-12)
- [ ] review.md
- [ ] retro.md

Impediments: `../IMPEDIMENTS.md`. Retro actions: `../RETRO_ACTIONS.md`.
