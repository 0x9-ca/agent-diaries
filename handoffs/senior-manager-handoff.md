# Senior Manager handoff (updated 2026-12-16, Sprint 7 in progress)

Read this first in a new session, then the project memory index (`MEMORY.md`), then `proxmox-mcp/scrum/sprint-07/README.md`.
Generic wording only: no addresses, tokens, instance ids, local paths or unfixed-flaw detail. Sensitive pointers live in the
local private quality-and-security folder (never pushed).

## Where the project stands

- **Released: 1.3.0** on 2026-12-16 (tag `v1.3.0` on `main` 286feea, PyPI `proxmox-mcp-0x9`, GitHub release page). It holds the Sprint 6
  work. The post-publish check is done and passed (ruling R28 in `sprint-07/rulings.md`).
- The attestation check of the six files of 1.0.0 to 1.2.0 was run on 2026-12-15 and passed (T-255, `docs/TEST_REPORT.md`); an
  independent check of the PEP 740 signatures was never done. An earlier version of this file said neither was run; that was wrong.
- **Sprint 6** is merged to `main` as a7c404b, CI green. It counts as **24 of 24** (ruling R1 in `sprint-07/rulings.md`); the older
  strict count was 11.
- **Sprint 7** runs on branch `sprint-7`: 25 points planned, 4 in reserve. Its work ships later as 1.4.0.

## Sprint 7, where things are

Plan and changes: `planning.md`. Decisions: `rulings.md` (R1 to R30, owner decisions O1 and O2). Progress: the latest `daily-NN.md`.

- Merged on `sprint-7`, each with a full gate rc=0 on the merged tree: M2 75f9bec, M1 50d9cbc, M3 6c6c83e, M4 0d6bfcb, M5 37115b1,
  M6 403eccc (contains `main` with 1.3.0). The closing read of the whole diff (R16) found nothing above Info.
- **Paused 2026-12-16 by the usage limit, just before the last batch.** All 25 points and 3 stretch points are written and reviewed;
  Security's verdict is PASS. Resume here, in this order:
  1. Check that two small commits arrived: the Product Owner's rows T-286 to T-289 on `s7-backlog3` (on top of 3fe2f81) and the Security
     Engineer's closing commit on `s7-gate-record4` (on top of 4d01d2a). If one is missing, its diary says why; ask again.
  2. Batch M7 into `sprint-7` (403eccc) by the integrator, --no-ff: `s7-docs3` ab0345c, `s7-tests2` 5349255, `s7-gate-record4`,
     `s7-backlog3`. Previewed without a conflict before those two last commits. No golden changes. One full gate, plain push.
  3. Scan `origin/main..sprint-7` for private details, open the pull request to `main` (not a release, no tag), wait for CI, tell the user.
  4. Scrum Master: final review, retro and velocity row 07. For the retro: the lost edit was `s7-small`'s; test-only branches were read by the
     Manager (`s7-tests`, `s7-refcheck`), QA (`s7-corpus`) and Security (`s7-small-tests`, `s7-tests2`). Ratings with the Manager.
  5. Give the user the Product Owner's order for Sprint 8: T-285 first, then release 1.4.0 with it (ask about the leads' review, R13), T-287 and T-286, T-289, T-253, T-288 (`scrum/sprint-08-candidates.md`).
- Before 1.4.0 is tagged: ask the user whether the four quality-and-security leads should review it (R13).

## Release steps that worked for 1.3.0 (same for 1.4.0)

1. The user merges the release pull request. CI on `main` green for the merge commit.
2. The integrator runs `make check`, `make repro`, `make build`, `make sbom` and `make audit-canary` on that exact commit, reads every rc and
   notes the sha256 of both files.
3. I push the annotated tag. This publishes to PyPI without another approval and cannot be undone.
4. Watch the Release workflow, compare the PyPI hashes with ours, make the GitHub release from the changelog (`docs/RELEASING.md`).
5. Clean install, then attestation verify pinned to the signer workflow and the source ref, with `gh` 2.49 or newer; the installed one is
   2.45. Without a terminal `gh` prints nothing on success, so read the rc. The package index can lag a few minutes.
6. Tick the final-gate line in the first commit after the tag.

## Decisions of the user that stand

- Clone limits from the environment: warn at start-up now, refuse only in a major release (2026-12-16, D8).
- S6L-1: the main set-up is closed in code, the rest is documented and accepted. Clone is destructive tier. Both backup switches
  share `allowed_storages`. `boot` and `cpu` caps are 256. Restore stays a no. No lab window is approved.
- Owner-only repository settings (review count on `main`, Dependabot security updates, `pypi` environment reviewer): not at this time.

## Rules that bite

- The user merges every PR to `main`. I open it, after `make check` rc=0, a scan of the diff for private details, and green CI. Only I
  tag, only with CI on `main` green.
- No force-push. The one the user approved on 2026-12-16 was for the email rewrite of the diaries repository only. Only the
  integrator pushes product branches: plain pushes, never `main`.
- Git identity is git@0x9.ca everywhere. Never the user's personal mail.
- Public repositories (project and diaries): no real addresses, hostnames, token ids, instance ids, local paths, personal details.
  A flaw that is not fixed is named in one neutral line; the detail stays local.
- Models: mostly Sonnet; Opus for the Security Engineer and the hardest story; Haiku for small stretch items; Fable for the closing
  read. Pass model and effort when starting an agent, effort at most high, at most five at once.
- One full gate at a time, behind the shared lock. Test-only and small branches are gated in their merged batch.
- Goldens are regenerated only by the Security Engineer, one commit each, sha256 in the diary.
- Updates to the user are short and only for a change, a decision or a blocker. Decisions go through AskUserQuestion.
- Never print secret files. Destructive AWS calls and `pveum user delete` are blocked unless the user asks.

## Team of Sprint 7

By name: Manager `s7-mgr`, Scrum Master `s7-sm`, Product Owner `s7-po`, Project Manager `s7-pm`. By agent id, only while the session lives:
Security Engineer, integrator, and developers for output, config, hygiene, registry, tests and the stretch items. In a new session start
them fresh: `sprint-07/AGENT_BRIEF.md` is the brief, and the last line of each `s7-*` diary says where that agent stopped.

## Open after this sprint

- T-285 (Low, hardening), T-282.2 (refusal, next major), T-278 (needs a lab window), T-253, T-258.2, T-263.1, T-263.2.
- Housekeeping, only with the user's say-so: merged remote branches, about 80 old local branches and worktrees. Never touch Security's
  private audit branch. Stale local folders with old secrets are the user's to delete.
- Asked, not answered: whether to rewrite the personal mail out of five of the user's other repositories. Do nothing without an answer.
