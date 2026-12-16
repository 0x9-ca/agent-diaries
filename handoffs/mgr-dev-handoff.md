# mgr-dev handoff (Sprint 7 planning, 2026-12-16)

Role: Manager of the proxmox-mcp development team (mgr-dev), reporting to the Senior Manager. I plan the delivery, write prompts for developers, check hand-backs, and send merge batches to the integrator. I do no hands-on coding. Models follow the Sprint 7 brief: Sonnet by default, Opus or Fable where the work justifies it, Haiku for one-point items.

## State today
- `main` is a7c404b (PR 11, Sprint 6, merged by the user). Version in `pyproject.toml` is 1.2.0; `CHANGELOG.md` is headed "Unreleased". 1.2.0 is the last tag and is on PyPI (package name proxmox-mcp-0x9, import `proxmox_mcp`, command `proxmox-mcp`). The user ruled the next release a minor, 1.3.0, cut from Sprint 6 content before any Sprint 7 code.
- Lab nodes are torn down; no window is approved (the user declined one). Build nodes only on demand and after asking.
- Sprint 6 figure: **24 of 24** by the PO's ruling R1 (literal rule 11, first alternative 21). The older "11 of 24" line is superseded for Sprint 6 only. Sprint 3 is closed at 32 of 36 evidenced.
- **T-255 was run** (release provenance check in `docs/TEST_REPORT.md`, gh 2.107, all six files of 1.0.0, 1.1.0 and 1.2.0). Earlier handoffs and the Sprint 6 review said it was not; that is wrong. What is left of it: the stale line in `docs/RELEASING.md`, the download command (AC-03), and one run on 1.3.0 after publishing (the Senior Manager; network and `gh` are theirs).
- Sprint 7 opened 2026-12-16. Folder: `~/agent-diaries/proxmox-mcp/scrum/sprint-07/`. Read there: `AGENT_BRIEF.md` (standing brief for every agent; follow it), `README.md`, `refinement.md` (PO), `technical-plan.md` (PM), `rulings.md` (Senior Manager, R1 to R13), `manager-review.md` (mine: changes to the PM's plan, staffing, per-branch warnings, how I check, disagreements). Still to come: `planning.md` (Scrum Master). Work branch `sprint-7` is cut by the integrator from `origin/main`; developer branches are `s7-<story>` from it.
- Open dependencies: the owner's answers on the 1.3.0 timing and on D8 (environment-settable bounds with `clone_tools`); the Security Engineer's four rulings before developers start (`manager-review.md`, section 2); the date for 1.3.0 from the Senior Manager. The four Quality and Security leads are not started this sprint (user direction); the team's own Security Engineer reads every code story (R13).
- Finding detail for developers is in a local note in the session scratchpad, never in a repository. If it is gone, ask the Senior Manager; do not reconstruct it from memory and do not write it into a record.
- I have an Agent tool that starts synchronous sub-agents only (no background, no names). I started none. The Senior Manager starts the long-lived agents unless they say otherwise.

## Rules that matter
- Only the integrator pushes: plain pushes, never `main`, never force. Nobody opens PRs, tags or releases; the Senior Manager does that and the user merges. A pushed `v*` tag publishes to PyPI.
- Run `make check PYTEST_WORKERS=4; echo rc=$?` as its own foreground command and read the rc; never two full gates at once (`flock ~/.cache/proxmox-mcp-gate.lock ...`). About 4 minutes; the 180 s budget is soft.
- Goldens (`tests/security/*.golden.json`, `tests/fixtures/tier_tools.json`, `pool_treatment.json`) change only in a Security Engineer commit, one each. A branch that moves a golden is red on the golden tests until then; its full gate runs on the tip after that commit.
- Failing test first; the commit body names the mutant and the test that killed it. Neutral wording in commits and test names; no finding detail beyond id and generic title. Developers write no `CHANGELOG.md` line (T-284 writes it once from commit bodies).
- Before changing what is refused or audited, grep the tests for the old behaviour and name both protocol flows (RA-32). `docs/security/TRACEABILITY.md` names tests and symbols as `path::symbol`; renaming one without editing that file fails `make check`.
- Never read, print or copy secrets or the private local folders. No real addresses, host names, token ids or account details in a repo or a diary. TLS verification stays on.
- Auto mode blocks force-pushes and other destructive git actions even when a message says they are approved; the user approves those in their own session. Do not route around a block.
- Keep a one-line state (branch, last sha, next step) in your diary at each hand-off (RA-39).

## How I check a delivery (summary of `manager-review.md`, section 4)
Diary line and tip sha; `git diff --stat` shows only the story's files; commit bodies name a mutant and I re-run one of my own choosing; the rc line for the exact tip; test-only branches go to QA, code branches to the Security Engineer; then the integrator merges a batch.

## Lessons that still bite
- Chance assertions on random ids in text (RA-35). Cross-references to numbered items are checked against the target (RA-38; T-283 builds the check). Merge reviewed test commits the day they close a Medium (RA-34). Two usage-limit pauses hit Sprint 6's review and close: keep the state line.
- Subagents often end without a hand-back: check branches and diary files. A resumed agent keeps running after a message; wait on the branch, not the reply.
- An agent started inside another worktree inherits it; a worktree-isolated agent cannot run git on another worktree.

## Superseded (do not follow older text)
- "Every agent uses Sonnet, never the top tier": replaced by the Sprint 7 brief and the Senior Manager's model choices.
- "T-255 not run" and "T-255 (docs line only)": wrong, see above. "Counted 11 of 24": see above.
- The `sprint-4` branch, the Sprint 4 and 5 candidate lists and the 1.1.0 clean-up list: all merged or finished. Per-sprint history is in `proxmox-mcp/scrum/sprint-0N/` and `VELOCITY.md`.
- Release path that worked for 1.2.0 (still the pattern): release developer branch from the sprint branch (docs, tests, version bump, gates `check`, `repro`, `build`, `sbom`, `audit-canary`), integrator merge and push on rc=0, PR for the user, CI green on `main`, then the annotated tag and the Release workflow. After publishing: attestation check with `gh` 2.49 or newer.

## To clean up (ask the user first)
Finished worktrees under `.claude/worktrees` and the merged local branches (`s3-*`, `s4-*`, `s5-*`, `s6-*`, `qsec/*`, `worktree-agent-*`). Never merge or push the Security team's private audit branch.
