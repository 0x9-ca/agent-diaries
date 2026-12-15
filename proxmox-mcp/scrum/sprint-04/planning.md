# Sprint 4 planning

Date: 2026-12-15 | Milestone: public, post-1.1.0 | PO: manager (mgr-dev) | SM: scrum | Work branch: `sprint-4` (from `origin/main`)
Sources: `refinement.md` (PO stories, acceptance, points), `technical-plan.md` (PM files, golden flags, waves). Commitment is the PO's; waves are the SM's reconciliation of both. Status: proposed for PO approval.

**Sprint goal:** close the Security P2 items (CA bundle owner and mode check at start, a per-field design note for short text fields other parties control, a tighter argument canary rule), fix the P3 and info items, and produce design sketches for clone and create-backup that pass a Security pre-review before any code.

## Committed stories

| Rank | Story | Type | Pts | Owner (role) | QA | Security gate? | Ready? |
|------|-------|------|-----|--------------|----|----------------|--------|
| 1 | T-245 CA bundle owner and mode check at start (tls.py, reuse `ca_exposure`; doctor parity; CONFIGURATION.md, CHANGELOG) | build | 3 | dev A | mutant per comparison | yes, trust path | after Security confirms the rule |
| 2 | T-246 Output scoping design note (per field: keep, clip, wrap, drop; golden effect; VERSIONING impact) | design-only | 3 | Security (owner) | - | Security sign-off line | yes |
| 3 | T-248 Unknown tool name returns the error envelope (policy.py `call_tool`) | build | 2 | dev B | hostile-input test: empty, long, control chars, near-miss, higher-tier name | yes; stop if a golden moves | yes |
| 4 | T-249 `add_tool` guard on an in-process server (policy.py) | build | 2 | dev B (after T-248, same branch) | late tool cannot list or call; mutant | yes; Security picks guard or startup assertion | yes |
| 5 | T-247 Tighter argument canary rule (test_leakage_e2e.py, harness tests) | build (test-only) | 2 | QA/test | mutant echoes an argument | yes (Security-area test, not a golden) | yes; after T-248 |
| 6 | T-250 HA task types: docs table plus live-check request | docs + request | 2 | docs; lab via manager | docs check | live part is Security's live agent | docs yes; live part waits |
| 7 | T-244 Close TOOLS.md behaviour notes (verify three statements; backlog row to Done; snapshot sentence decision) | docs | 1 | docs, PO | re-grep | none | yes |
| 8 | T-251 Clone design sketch plus Security pre-review | design-only | 3 | writer/dev, Security gate | - | pre-review in writing before any code story | yes |
| 9 | T-252 Create-backup design sketch plus Security pre-review | design-only | 3 | writer/dev, Security gate | - | same | yes |

Committed points: **21** (build and docs 12, design-only 9). Velocity: 44, 46, Sprint 3 36 committed (completion pending); average of the first two 45.
Reserve for Quality and Security findings: **6** (covers the P3 and info fixes that surface in review; no new scope without the PO). Total 27, about 60 % of average velocity, because the design-only stories depend on Security's review time.
Stretch, only if the PO adds it from reserve: T-254 stricter terminal-check mutant test (2), T-253 check-only mode for `init` and `token import` (3), T-255 attestation and PEP 740 check (1, needs `gh` 2.49+). Descope order: T-250 live part, T-244, then stretch.
Not in the sprint: restore, any clone or create-backup code, the T-246 build follow-up (T-256), T-257 and T-258.

## Golden handling

No story edits a Security-owned golden (`tests/security/*.golden.json`, `tests/fixtures/tier_tools.json`, `pool_treatment.json`). T-246 is design-only. If T-248 or T-249 moves any golden, the developer stops and hands the diff to Security. Later code from T-246, T-251, T-252 is "prepare the change, hand to Security". sha256 check after every merge.

## Wave order (3 to 4 agents at once; sonnet; effort high or lower)

Each agent: own worktree, own branch from `origin/main`, failing test first, commits but does not push; integrator pushes non-main branches only.

- **Wave 1 (4 agents):**
  A: dev, T-245 (needs Security's rule first; start with the failing tests).
  B: dev, T-248 then T-249 (one branch, two commits; both in policy.py).
  C: Security, T-246 design note, then the pre-review of T-251 and T-252 as sketches arrive.
  D: docs, T-244 then T-250 (owns docs/TOOLS.md); manager asks Security's live agent for the HA task-type check in parallel.
- **Wave 2 (3 agents):**
  E: QA/test, T-247 (after T-248 merges so the unknown-tool probe joins the leakage run; otherwise rebase).
  F: writer/dev, T-251 and T-252 sketches (can start in wave 1 if a slot is free; docs only).
  G: reviewers, Security review of the T-245, T-248, T-249 diffs and the QA Lead check (duplicate audit, slowest tests).
- **Wave 3 (2 to 3 agents):** follow-ups from live results (T-250 mismatch, PVE 9 snapshot sentence for T-244); Security sign-off on the sketches; integrator merge to `sprint-4`; PO closes T-244 in the backlog; a follow-up code story for T-246 only if Security decides.

## Conflict map

policy.py: T-248 and T-249 together. tls.py, config.py, cli/files.py: T-245 only. test_leakage_e2e.py: T-247 (T-248 may add a probe; sequence). docs/TOOLS.md: T-244, T-250, T-248's error text, one docs agent. CHANGELOG.md Unreleased: every item adds a line; the integrator resolves.

## Risks and dependencies

- T-245 waits on Security's exact owner and mode rule (refinement question 1); T-249 waits on guard versus assertion; T-250 needs the lab agent on PVE 8 and PVE 9 (RA-07, RA-19: on-demand nodes, node type named first).
- Security's time is the bottleneck: T-245, T-248, T-249 reviews, T-246 and two pre-reviews. Order Security's queue: T-246, T-251, T-252, then diffs.
- Design sketches are not done until Security signs them; unsigned means carried over, not Done.

Open impediments carried in: IMP-003 (usage limits, recurring), IMP-004 (runtime budget, soft per D-31).
Retro actions taken into this sprint: checklist in `README.md` (RA-01 to RA-07, RA-11 to RA-16, RA-18 to RA-21).
Definition of Done: `README.md` (rc=0 line from `make check PYTEST_WORKERS=4; echo rc=$?`, goldens untouched without Security).
