# Sprint 5 planning

Date: 2026-12-15 | Milestone: public, toward 1.2.0 | PO and SM: scrum-product | Work branch: `sprint-5`, cut from `origin/main` (after the open `sprint-4` leftovers merge as their own PR)
Sources: `refinement.md`, the signed T-246, T-251, T-252 notes, `VELOCITY.md`, both manager handoffs. Status: proposed for approval by the manager and the user.

**Sprint goal:** ship output scoping (T-256) with Security sign-off, turn the signed clone and create-backup sketches into verified facts on PVE 8 and 9, and build both tools (clone at `destructive`, both sharing `allowed_storages`) so that 1.2.0 can be prepared. No tag in this sprint.

## Velocity basis
Sprint 1: 44 of 44. Sprint 2: 46 of 46. Sprint 3: 36 committed (+9 reserve), completion not recorded in the records read. Sprint 4: 21 committed, 21 completed per the records (design-heavy). Sizing average of the two complete data points that are build-heavy: 45. Sprint 5 is build-heavy with one cost-bearing live window, so commit slightly under average and keep the reserve.

## Committed
| Rank | Story | Pts | Gate |
|------|-------|-----|------|
| 1 | T-256 output scoping, option B | 8 | yes |
| 2 | T-259 lab check of the unverified lines | 5 | yes |
| 3 | T-258 create-backup code | 5 | yes |
| 4 | T-257 clone code | 8 | yes |
| 5 | T-263 `DiskRecord.spec` and NIC parsing by pattern | 3 | yes |
| 6 | T-260 Info I-1 | 2 | yes |
| 7 | T-261 Info I-2 | 2 | yes |
| 8 | T-262 Info I-3 | 1 | no |
| 9 | T-264 HA live rows | 2 | yes |
| 10 | T-265 docs and release notes for 1.2.0 | 3 | yes |

Committed points: **39**. Reserve for Quality and Security findings: **6** (total 45, equal to the sizing average). Stretch from reserve only: T-253 (3), T-254 (2), T-255 (1) = 6. I-4 is an accepted risk, 0 points.

Descope order if the sprint runs long: stretch, then T-262, T-260, T-261, then T-264 (the live rows may carry to Sprint 6 without blocking the code). T-256, T-259, T-258, T-257, T-263 and T-265 are the 1.2.0 content and are not descoped without a user decision, because release waits for all committed stories.

## Waves (3 to 4 agents at once; sonnet; effort high or lower)

Each agent: own worktree, own branch from `sprint-5`, failing test first, commits, does not push; the integrator pushes non-main branches only. Never two full test suites at once.

- **Wave 1, no lab cost (4 agents):**
  A: dev, T-256 then T-263 (one branch, two commits; same output models and golden).
  B: dev, T-260, T-262, then T-261 once Security has ruled (policy, server registration).
  C: Security, T-256 rule check and line-by-line golden; Info I-2 ruling; refresh of the lab checklist.
  D: writer or QA, builds the lab runbook from the "unverified" lines in both sketches (docs only, in the sketch folder) so the lab window is short and scripted; starts the shared-list docs text.
- **Lab window (manager asks the user first; 1 live agent, plus Security watching):** T-259 and T-264 in one continuous run on PVE 8 and PVE 9, nodes named by type first, one commit per block, nodes stopped afterwards. Developers of wave 2 wait for the table, not for the nodes.
- **Wave 2 (3 agents, after the lab table):**
  E: dev, T-258 (first: smaller, and builds the shared content-type check and `doctor` warning).
  F: dev, T-257 (starts with failing tests for the parts already fixed by the sketch; rebases onto T-258 for the shared helper).
  G: Security, code review of T-256 (already merged), then T-258 and T-257 diffs as they arrive; QA Lead audit (duplicates, slowest tests).
- **Wave 3 (2 to 3 agents):** T-265 docs and 1.2.0 release notes; live check of the built tools against the lab (a second lab window only if Security asks; the manager asks the user again); stretch items if reserve remains; integrator merge to `sprint-5`; sprint review. The tag is not part of the sprint.

## Conflict map
- `output.py`, output models, `output_models.golden.json`: T-256 then T-263 (same branch, same golden).
- `policy.py`, `server.py`, registry: T-260, T-261, T-262 (branch B); T-257 and T-258 add registry entries and target kinds; merge T-258 first, then T-257 rebases.
- `tools/storage.py`, `doctor`, `config.py` (`allowed_storages`, switches): T-258 and T-257 share; build the helper once in T-258.
- Path denylist: T-258 (`/vzdump`) and T-257 (`/clone`) each add an exemption keyed on the resolved template; one test file, rebase.
- `docs/TOOLS.md`, `CONFIGURATION.md`, `CHANGELOG.md` (Unreleased): every story adds lines; the integrator resolves; T-265 does the final pass.

## Golden handling
No developer commits a golden. Order of Security hand-offs and regenerations: (1) T-256 and T-263 (`output_models.golden.json`, value-only changes), (2) T-258 (new registry entry, backup surface golden, output model, `tier_tools.json` if the tier fixture lists it), (3) T-257 (registry, new surface golden, output model, `tier_tools.json`). T-260 to T-262 should move no golden; the developer stops and hands over if one moves. With a switch off, no existing golden may change (tested). After every merge: diff the goldens and fixtures against `origin/main` and check sha256 against the value Security signed. `make check PYTEST_WORKERS=4; echo rc=$?` is run as its own command and read before any push (IMP-005 rule).

## Risks and dependencies
- The lab window gates T-258 and T-257 details; mitigation: failing tests first from the sketches, runbook prepared in wave 1.
- Lab cost: one window, started only with the user's approval, stopped by the manager afterwards; two-node HA rows may add a second node or a restart.
- Usage limits (IMP-003) and missing hand-backs (Sprint 4): every brief says to end with the Done/Next/Blockers block and a hand-back; check branches and diaries if none arrives.
- Release 1.2.0 waits for all committed stories; a descoped story needs a user decision.

Open impediments carried in: IMP-003, IMP-004 (soft budget per D-31).
Retro actions taken in: RA-01 to RA-07, RA-11 to RA-16, RA-18 to RA-21 (see `sprint-04/README.md` checklist), plus the new IMP-005 rule (check, then push as a separate command).
Definition of Done: `WORKING_AGREEMENT.md` and the Sprint 4 additions in `sprint-04/README.md`.
