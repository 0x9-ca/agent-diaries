# Senior Manager handoff (updated end of 2026-12-16, end of Sprint 6)

Read this first in a new session, then the project memory index (`MEMORY.md`).
Generic wording only: no addresses, tokens, instance ids or unfixed-flaw detail. Sensitive pointers live in
the local `qsec-private` folder in the home directory (local, never pushed).

## Where the project stands

- **1.2.0 is released** (tag `v1.2.0` on `main`, dfabd93, PyPI `proxmox-mcp-0x9`). The attestation and PEP 740 checks of
  1.0.0 to 1.2.0 were not run (need `gh` 2.49 or newer; this machine has 2.45; T-255 only added the docs line).
- **Sprint 6 is closed (2026-12-16) and merged to `main`** as a7c404b (PR 11, merged by the user; branch `sprint-6` tip was
  48b33e4). **No tag.** The user ruled the next release a minor (1.3.0); the number and date are mine to set.
  `pyproject.toml` still says 1.2.0 and `CHANGELOG.md` is headed "Unreleased".
- Merged on `sprint-6`: T-266 fuzz hardening, T-258.1 renewed guest check before a backup, T-256.3 task ID input limit,
  T-256.2a clip design note and T-256.2b clip half (caps, tag class, marker `...[truncated]`), T-256.1 `dropped` count on
  ten list outputs, T-267.1 live table, T-267 clone free-number pre-check, T-269 backlog and checklist hygiene, T-255 docs line,
  T-270 docs close-out, plus the QA audit and the whole Quality and Security review fixes and close-out (an argument check
  that refuses `pool` without a pool list for the clone tools, `boot` and `cpu` caps raised to 256, second-reader tests).
- Security gate: `docs/security/reviews/sprint-06-gate.md`, final pass **PASS WITH CONDITIONS**. 59 findings, no High, 12 Medium
  (11 closed; S6L-1, what a holder of the clone switch can learn about hidden guests, is closed only as the owner decided:
  the main set-up shut in code, the rest documented in T-CLONE-1 and SR-41 and accepted by the owner). 24 tickets after the tag.
- Final gate on `f147186` and `94e1d25`: `make check PYTEST_WORKERS=4` rc=0 (16016 and 16017 passed, 66 skipped), `make repro`,
  `make build`, `make sbom` rc=0. These are on the `sprint-6` tip, not on the commit that will be tagged.
- Sprint 6 velocity: 24 committed, **11 counted** under the strict rule (open finding at close = not Done), **21** under the
  alternative; all stories have their change on the branch. The PO should rule on the counting (RA-37). Ratings written in
  `proxmox-mcp/team/PERFORMANCE.md` (primary team: 10 ratings, 1 Exceeds, no Below; QSec team above it). Records:
  `proxmox-mcp/scrum/sprint-06/` (review, retro, dailies, rulings), `VELOCITY.md`, `RETRO_ACTIONS.md` (RA-34 to RA-39 new),
  `IMPEDIMENTS.md` (IMP-010 flaky assertion, IMP-011 two usage-limit pauses).
- Lab: one window, 0.7 of 8 approved node-hours, **torn down and swept; nothing runs or bills**. The user declined any further
  window; a Known-limits line stands in (order of Proxmox's own clone refusals and the free-number read behind a real
  intermediary are unmeasured). Stale local folders with old secrets (`~/pve-lab-nodes`, `~/new-lab-tokens`,
  `~/mcp-lab-secrets`) are the user's to delete.
- Decisions of 2026-12-16 (user): S6L-1 close main set-up and document the rest, do not revert T-267; next release is a
  minor (1.3.0); no lab window; boot and cpu caps 256. Earlier: clone is destructive tier; both backup switches share
  `allowed_storages`; restore stays a no; owner-only repo settings are "not at this time".

## Before the tag (from the gate record; owners)

1. Version and date: set `[project].version`, dated changelog heading, `uv lock` (me).
2. Three docs corrections (Docs): clone check 6 says "a confirmed question" though with `confirm_destructive = client` no person
   is asked (SCV-2); SR-41 item 2 cites "SR-35, item 7" (SCV-1); one Known-limits line in place of the lab window.
3. Backlog corrections (PO): rows for SCV-3 (the model-facing clone description does not say `pool` is refused without a pool
   list; a surface golden, Security regenerates) and for closing AC-04 in code; drop the done HD-17 from T-279.
4. AC-04 confirmation (Security Lead and me): the owner's "document the rest" covers the environment-settable bounds; code closure is a ticket.
5. Final gate on the exact commit to be tagged (`make check`, `make repro`, `make build`, rc read), CI green on `main` first (integrator; QSec manager reads).
6. After publishing: attestation and PEP 740 check with `gh` 2.49 or newer (me; T-255, AC-03, HD-16).
Also: the boot/cpu line ticked in `docs/RELEASING.md` still begins "either" with no second half (integrator, noted in the close verification).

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

## Open work (Sprint 7 candidates, the PO's order; `proxmox-mcp/scrum/sprint-07-candidates.md`)

1. T-274 (S6L-5, S6L-I1: registry and backstop; golden by Security), T-276 (tests around the free-number read), T-277 (test holes in
   existing filters and the backup re-check), T-280 (release verification, due right after the first publish), T-273 (output shaping
   Lows), T-275 (hygiene; AC-07 waits on the HD-04 decision), T-279 (docs, small), T-278 (needs a lab window the owner approves).
2. Older open rows compete at planning: T-253, T-254, T-268, T-271, T-272, T-258.2, T-263.1, T-263.2. SCV-3 and the AC-04 code closure need rows (PO).
3. Retro actions due Sprint 7: RA-34 to RA-39 (second reader before a Medium is closed, chance assertions, plan-gate change entries,
   how open Low tickets count, cross-reference checks, usage-limit hand-off lines).
4. Owner-only settings (the user said not at this time): `main` ruleset review count, Dependabot security updates, `pypi` environment reviewer.
5. Housekeeping, only with the user's say-so: merged remote branches (including `sprint-5`, and after the merge `sprint-6` and the `s6-*` and `qsec/s6-*` branches); about 80 old local branches and worktrees. Never touch the Security private audit branch.

## How to resume

1. Read this file, the sprint-06 records (`review.md`, `retro.md`), the gate record on `sprint-6`, `RETRO_ACTIONS.md` and the two manager handoffs in this folder.
2. `git fetch`; check `main` (a7c404b or later), open PRs and that the CI run on `main` after PR 11 is green.
3. Remaining before a tag: set version and date and the CHANGELOG heading (PR for the user), confirm AC-04 is a Sprint 7 decision ticket (T-282), final gate on the exact tagged commit with CI green on `main`; the user decides when. Provenance check after publishing.
4. Ask the user (AskUserQuestion) for Sprint 7 scope once 1.3.0 is out.

## Update 2026-12-16 (after the Sprint 6 merge)

- PR 11 (Sprint 6) was merged by the user into `main` as a7c404b. CI on `main` was still running when this was written: check it is green before anything else. No version bump and no tag: the changelog is still headed Unreleased; the user ruled the next release a minor (1.3.0); number and date are still to be set.
- Before any tag: re-run `make check`, `make repro` and `make build` on the exact commit, read every rc, then run the provenance check with `gh` 2.49 or newer after publishing (T-255 and related rows). Open items are in `docs/RELEASING.md` and `docs/security/reviews/sprint-06-gate.md` in the product repo.
- Leads (security, test, live, docs) run on Mythos 5.2 by passing `model: 'claude-mythos-5-2'` to a Workflow agent; everything else is Sonnet.
- Sprint 7 candidates are in `proxmox-mcp/scrum/sprint-07-candidates.md` and the backlog (T-281 pool-description ticket, T-282 decision on environment-settable bounds, and the 24 follow-ups).
