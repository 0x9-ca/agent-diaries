# mgr-dev handoff (Sprint 7 closed, 2026-12-16)

Role: Manager of the proxmox-mcp development team (mgr-dev), reporting to the Senior Manager. I plan the delivery, write prompts for developers, check hand-backs, and send merge batches to the integrator. I do no hands-on coding. Models follow the Sprint 7 brief: Sonnet by default, Opus or Fable where the work justifies it, Haiku for one-point items.

## State today
- `main` is 61e7267, the merge of pull request 13 (Sprint 7) by the user. The version is 1.3.0 and 1.3.0 is released (PyPI name proxmox-mcp-0x9, import `proxmox_mcp`, command `proxmox-mcp`). `CHANGELOG.md` has an "Unreleased" section above 1.3.0 for the next release.
- Sprint 7 is closed: 25 of 25 points plus 3 stretch points. Security's verdict is PASS (`docs/security/reviews/sprint-07-gate.md`). Sprint 6 stays at 24 of 24 (RA-37 ruling); Sprint 3 at 32 of 36 evidenced. T-255 was run (the older "not run" lines are wrong).
- Decided, no longer open: D8 is "warn at start-up" (T-282.1 shipped); refusing the three settings waits for a major release (T-282.2, not scheduled). The 1.3.0 timing is settled.
- Open items: T-285 (the only open security row, Low), then T-286 to T-289 (test run time, signal tests, hygiene, PEP 740 check). The Sprint 8 proposal is `proxmox-mcp/scrum/sprint-08-candidates.md`: T-285 first (built and merged before the 1.4.0 tag), then the 1.4.0 release. Version, date, the owner's question on an independent review before the tag, and the scope are the Senior Manager's.
- Records of Sprint 7: `~/agent-diaries/proxmox-mcp/scrum/sprint-07/` (brief, plans, rulings, `manager-review.md`, dailies, review, retro). My diary: `diaries/management/s7-mgr.md`. Retro actions RA-40 to RA-43 apply to the Manager (below).
- Lab nodes are torn down; no window is approved. Build nodes only on demand and after asking.
- Finding detail for developers lives in a local note in the session scratchpad, never in a repository. If it is gone, ask the Senior Manager; do not reconstruct it from memory and do not write it into a record.
- I have an Agent tool that starts synchronous sub-agents only (no background, no names). The Senior Manager started the long-lived agents in Sprint 7; assume the same.

## Rules that matter
- Only the integrator pushes: plain pushes, never `main`, never force. Nobody opens PRs, tags or releases; the Senior Manager does that and the user merges. A pushed `v*` tag publishes to PyPI.
- Run `make check PYTEST_WORKERS=4; echo rc=$?` as its own foreground command and read the rc; never two full gates at once (`flock ~/.cache/proxmox-mcp-gate.lock ...`). About 4 minutes; the 180 s budget is soft.
- Goldens (`tests/security/*.golden.json`, `tests/fixtures/tier_tools.json`, `pool_treatment.json`) change only in a Security Engineer commit, one each. A branch that moves a golden is red on the golden tests until then; its full gate runs on the tip after that commit.
- Failing test first; the commit body names the mutant and the test that killed it. Neutral wording in commits and test names; no finding detail beyond id and generic title. Developers write no `CHANGELOG.md` line (T-284 writes it once from commit bodies).
- Before changing what is refused or audited, grep the tests for the old behaviour and name both protocol flows (RA-32). `docs/security/TRACEABILITY.md` names tests and symbols as `path::symbol`; renaming one without editing that file fails `make check`.
- Never read, print or copy secrets or the private local folders. No real addresses, host names, token ids or account details in a repo or a diary. TLS verification stays on.
- Auto mode blocks force-pushes and other destructive git actions even when a message says they are approved; the user approves those in their own session. Do not route around a block.
- Keep a one-line state (branch, last sha, next step) in your diary at each hand-off (RA-39).
- Never switch branches in the main checkout (`~/proxmox-mcp`); use a detached worktree under your scratch folder for every check and reuse it.
- Security words every public row about an open security item; a developer or writer does not paraphrase it.

## Retro actions that are mine (Sprint 7)
- RA-40: read each story brief before the developer starts; it states the outcome, and a constraint on how names its reason. Note one line per brief.
- RA-41: before a docs story the developer greps the whole tree (`docs`, `README.md`, `CHANGELOG.md`, `src` comments) for the old sentence and lists each hit as changed or history; my own grep finds no unlisted hit.
- RA-42: a change written by a Haiku developer is read in full by me; say so in the staffing note.
- RA-43: at each batch I run one mutant the developer did not list and, where exit status or refusals must not change, one before-and-after behaviour comparison; the hand-back check names it.

## How I check a delivery (summary of `manager-review.md`, section 4; it worked in Sprint 7)
Diary line and tip sha; `git diff --stat` shows only the story's files; commit bodies name a mutant and I re-run one of my own choosing; the rc line for the exact tip; test-only branches go to QA, code branches to the Security Engineer; then the integrator merges a batch and runs the one gate on the merged tip. A branch that moves a golden is not gated by its developer; Security commits the golden and the gate runs on that tip.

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
