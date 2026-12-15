# Senior Manager handoff (updated end of 2026-12-15)

Read this first in a new session, then the project memory index (`MEMORY.md`).
Generic wording only: no addresses, tokens, instance ids or unfixed-flaw detail. Sensitive pointers live in
the local `qsec-private` folder in the home directory (local, never pushed).

## Update, end of 2026-12-15 (read this first)

- Sprint 4 is done and merged: PR 8 is on `main` (41acc2a). It passed Security (no High or Medium) and a live check on
  both lab nodes. `sprint-4` (head 0e1f0cf, `main` merged in) carries one more docs commit (backlog) and the flaky-test
  fix; fold them into the next PR. No tag yet; next release is a minor (likely 1.2.0), cut only when the user asks.
- Lab nodes are STOPPED (stop-instances, disks kept). Restart on demand for live checks; the public addresses will
  likely change, so refresh the local-only files. Stopping needs the user logged in to AWS.
- Decisions made: clone tier is destructive (PO to accept); shared `allowed_storages` handled by per-tool content-type
  checks, doctor warning and a docs note; T-246 output scoping is option B with seven Security conditions (minor release),
  code story T-256; restore stays a no.
- Process note: the integrator once pushed after a failed check (IMP-005); rule now is run check, read rc, push only on rc=0.
- Repo layout: handoffs are in `handoffs/`, diaries in `diaries/<agent type>/` (see README). Old top-level paths in the
  text below are stale.
- Manager ratings for the sprint are mine to write in `proxmox-mcp/team/PERFORMANCE.md`.

## Where the project stands

- Repo: `0x9-ca/proxmox-mcp` (public), `main` at the merge of PR 7. Releases: `v1.0.0` and `v1.1.0` are tagged,
  on PyPI as `proxmox-mcp-0x9`, with GitHub releases. Both published through the unattended tag workflow.
- Merged since 1.1.0: PR 6 (security note, changelog heading, audit statuses), PR 7 (`pve_list_backups`, optional,
  behind `backup_tools`). Their changelog entries sit under `## Unreleased`; no tag yet. Next release is a minor
  (new tool, golden changes): pick the number when cutting it (likely 1.2.0).
- Advisory decision (user): note only, no GitHub advisory; the technical detail of the three fixed masking findings
  stays private (suggested: never in detail, or after a stated delay). Do not publish it without the user.
- Lab: two disposable PVE nodes (8.4 and 9.3) are on demand and cost money while running. Ask the user before
  stopping them. Addresses and credentials are in local files only; never in git.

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
- Never print secret files (lab secrets, token files, password file).
- Destructive AWS or `pveum user delete` calls are blocked by auto mode unless the user asks.

## Team (agent ids work with SendMessage if the harness still knows them; otherwise start fresh from the briefs)

- Manager `mgr-dev` (a2688add552bd54a3): runs sprints, developers, integrator; Sonnet.
- Quality and Security Manager `mgr-qsec` (a365ca9b35e659e90): leads `qsec-sec2` (afb587d6bea7208b5),
  `qsec-test2` (ad247e74867902fec), `qsec-live2` (a2aec7c861eedb935), `qsec-docs2` (a53deed2680403806); leads are Mythos.
- Product Owner `po` (a3681eb9d116fab2d); Scrum `scrum-s2` (a1963a14463407e47); integrator (a2750221e7f9ee7e5).
- Briefs: scratchpad `mgr/ORG_BRIEF.md` and `QSEC_LEAD_BRIEF.md` (session scratchpad; copies of the rules above are
  in `proxmox-mcp/TEAM_CHARTER.md` here).

## Open work (Sprint 4 order)

1. Cut the next release when the user wants it: version bump, dated changelog from `## Unreleased`, `make check` and
   `make repro` rc=0, Security pass, CI green, PR for the user, then tag after merge.
2. Security P2: server check of the `ca_bundle` owner and mode at start; the output-scoping design note and fix for
   short attacker-controlled fields in default mode (goldens will change, Security signs off); tighten the argument
   canary rule in the leakage test.
3. Security P3 and docs: unknown tool names should return the error envelope; `add_tool` on a created server; HA task
   types on a live HA guest; `wait=false` and no-OS reboot docs (T-244 was folded in via PR 6 notes; check).
4. Sprint 4 stories: clone and create-backup (privileges need Security pre-review like T-165), restore stays a "no".
5. Owner-only settings (user's choice): `main` ruleset review count and required checks, Dependabot security
   updates, and the `pypi` environment reviewer (accepted risk today).
6. Open check: `gh attestation verify` and the PEP 740 signature check on the 1.0.0 and 1.1.0 artifacts need `gh`
   2.49 or newer (this machine has 2.45).
7. Housekeeping: delete merged remote branches (`release-1.0.0`, `release-1.0.0b`, `release-1.1.0`, `sprint-3`,
   `s4-t170b`, `docs-after-1.1.0`, old milestone branches) only with the user's say-so; clean finished worktrees.

## How to resume

1. Read this file, `proxmox-mcp/scrum/` records and the two manager handoffs (`mgr-dev-handoff.md`,
   `mgr-qsec-handoff.md`) in this repo.
2. `git fetch`, check `main`, open PRs and the last CI run.
3. Resume `mgr-dev` and `mgr-qsec` by SendMessage; they restart their own teams. Keep messages short.
4. Memory files in `~/.claude/projects/-home-matt-proxmox-mcp/memory/` hold the standing preferences.
