# Senior Manager handoff (updated end of 2026-12-15, after the 1.2.0 release)

Read this first in a new session, then the project memory index (`MEMORY.md`).
Generic wording only: no addresses, tokens, instance ids or unfixed-flaw detail. Sensitive pointers live in
the local `qsec-private` folder in the home directory (local, never pushed).

## Where the project stands

- **1.2.0 is released** (2026-12-15): tag `v1.2.0` on `main` (dfabd93, PR 10 merged by the user, CI green before the
  tag), published to PyPI as `proxmox-mcp-0x9` 1.2.0 by the Release workflow, GitHub release page created from the
  CHANGELOG section. Post-publish install check passed (`uvx` prints `proxmox-mcp 1.2.0`). Not yet done: the
  attestation and PEP 740 checks (need `gh` 2.49 or newer; this machine has 2.45; backlog T-255).
- Sprint 5 is closed: 36 of 39 committed points counted. T-256 was counted 5 of 8: the identifier half shipped; the
  clip half (T-256.2: caps on labels, tags, NIC fields, `_truncated_fields` decision) is in Sprint 6 by the user's
  decision. Records: `proxmox-mcp/scrum/sprint-05/` (README, refinement, planning, review, retro, Security rulings),
  `VELOCITY.md`, `RETRO_ACTIONS.md` (RA-27 to RA-33 are new), `SPRINT_LOG.md`. Sprint 5 ratings are written in
  `proxmox-mcp/team/PERFORMANCE.md` (11 ratings, 1 Exceeds, no Below).
- New in 1.2.0: `pve_create_backup` (switch `backup_tools`), `pve_clone_vm` and `pve_clone_container` (switch
  `clone_tools`, destructive tier), output scoping identifier half, config-pattern parsing, HA doc rows, doctor checks.
  Both lab versions (PVE 8.4.21 and 9.3.1) were exercised in three windows; clusters, HA-managed guests and Proxmox
  Backup Server storage stay untested.
- Lab nodes: all torn down and swept across the regions (nothing is running or billing). Build new nodes on demand and
  ask the user first. Stale local folders with old secrets (`~/pve-lab-nodes`, `~/new-lab-tokens`, `~/mcp-lab-secrets`)
  are the user's to delete; do not touch them.
- Decisions made this sprint: clone is destructive tier; both backup switches share `allowed_storages`; restore stays a
  no; 1.2.0 stayed a minor (named exception in `docs/VERSIONING.md`); owner-only repo settings are "not at this time".

## Rules that bite

- User merges every PR to `main` (ruleset: PR required). I open the PR, verify first (`make check` rc, no addresses
  in the diff, CI green), then the user merges. Only I tag, only after CI on `main` is green; a `v*` tag publishes
  to PyPI with no approval and cannot be moved or deleted.
- No force-push by agents (auto mode blocks it, and the org brief forbids it); only the integrator pushes, plain
  pushes, one branch at a time. A one-time force-push was approved but blocked; the squash was done on the release
  branch instead.
- Agent models: only the four quality-and-security leads use Mythos or Fable; everything else is Sonnet (light Opus
  only if truly needed).
- Updates to the user: only when there is a change or a decision. No "nothing to report" messages.
- Public repos (project and agent-diaries): no real addresses, hostnames, token ids, instance ids, local paths,
  personal details; never the user's personal mail. Unfixed-flaw detail stays in `qsec-private`.
- Decisions that belong to the user are asked with the AskUserQuestion tool (the user's standing instruction).
- Never print secret files (lab secrets, token files, password file).
- Destructive AWS or `pveum user delete` calls are blocked by auto mode unless the user asks.

## Team (agent ids work with SendMessage if the harness still knows them; otherwise start fresh from the briefs)

- Manager `mgr-dev` (a2688add552bd54a3): runs sprints, developers, integrator; Sonnet.
- Quality and Security Manager `mgr-qsec` (a365ca9b35e659e90): leads `qsec-sec2` (afb587d6bea7208b5),
  `qsec-test2` (ad247e74867902fec), `qsec-live2` (a2aec7c861eedb935), `qsec-docs2` (a53deed2680403806); leads are Mythos.
- Product Owner `po` (a3681eb9d116fab2d); Scrum `scrum-s2` (a1963a14463407e47); integrator (a2750221e7f9ee7e5).
- Briefs: scratchpad `mgr/ORG_BRIEF.md` and `QSEC_LEAD_BRIEF.md` (session scratchpad; copies of the rules above are
  in `proxmox-mcp/TEAM_CHARTER.md` here).

## Open work (Sprint 6 candidates, in the PO's order)

1. T-256.2 clip half of output scoping (design step first; goldens change, Security signs); T-256.1 `dropped` property;
   T-256.3.
2. T-267 clone pre-check for a taken number of either kind (a VM clone onto a number held by a hidden container fails as
   a task today; candidate endpoint `GET /cluster/nextid`, unverified; Security ruling in
   `proxmox-mcp/scrum/sprint-05/security-rulings-cross-kind.md`).
3. T-263.1 and T-263.2 (config pattern follow-ups), T-258.1 (renew snapshot before the backup request), T-258.2
   (per-node backup lock), T-266 (fuzz assertion hardening), T-268 (D-18 duplicate lines).
4. Stretch carried over: T-253 (check-only mode for `init` and `token import`), T-254 (terminal-check mutant test),
   T-255 (attestation and PEP 740 check with newer `gh`). Restore stays a separate later decision.
5. Retro actions due Sprint 6: RA-27 to RA-33 (gates in the foreground with one report, backlog IDs checked before use,
   shared docs merged by diff, mutation runners clear bytecode, lab windows planned with node-hours, test old behaviour
   before changing what is refused, "before the tag" items on the release checklist).
6. Owner-only settings (the user said not at this time): `main` ruleset review count, Dependabot security updates,
   `pypi` environment reviewer (accepted risk: a tag publishes without approval).
7. Housekeeping, only with the user's say-so: remote branches `sprint-3`, `s4-t170b`, `docs-after-1.1.0`,
   `release-1.0.0`, `m6.1`, `move-team-records`, `po/backlog-sprint3`, `rename-pypi-proxmox-mcp-0x9` and `sprint-5`
   (merged); about 80 old local branches and worktrees. Never touch the Security private audit branch.

## How to resume

1. Read this file, the sprint-05 records, `RETRO_ACTIONS.md` and the two manager handoffs in this folder.
2. `git fetch`; check `main` (dfabd93 or later), open PRs and the last CI run.
3. Ask the user which Sprint 6 stories to commit (use the AskUserQuestion tool for every decision).
