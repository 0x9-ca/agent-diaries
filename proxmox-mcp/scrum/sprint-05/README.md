# Sprint 5 (draft, 2026-12-15)

Status: draft for PO and user approval. Generic wording only; flaw detail stays in qsec-private.
Work branch: `sprint-5`, cut from `origin/main` (after the open `sprint-4` leftovers go in as PR 9).

## Starting state
- `main` = 41acc2a (PR 8). `sprint-4` (0e1f0cf) holds two extra commits: flaky-test fix and backlog (T-256 plus four Info items). Needs a PR first.
- No tag since v1.1.0. Lab nodes stopped. Sprint 4 velocity not yet recorded in VELOCITY.md.

## Proposed goal
Ship the output-scoping change (T-256) with Security sign-off, and turn the signed clone and create-backup sketches into verified facts (lab check) and, if the decisions below are yes, code.

## Candidate stories (order from mgr-dev and mgr-qsec handoffs)
| Rank | Story | Notes |
|------|-------|-------|
| 1 | T-256 output scoping, option B | Security's seven conditions; goldens only with Security; minor release entry |
| 2 | Lab check of every "unverified" line in the T-251 and T-252 sketches | Needs lab nodes started (cost); RA-07, RA-19 |
| 3 | T-257 clone code, T-258 create-backup code | Only after decisions 1 and 2 below and the lab check; Security code review plus live check |
| 4 | Four Info items | tool name left registered after removal; no audit record for unknown tool; add_tool private-API comment; CA check-then-load stays accepted |
| 5 | `DiskRecord.spec` and NIC field parsing by pattern | T-246 follow-up |
| 6 | Stretch: T-253 check-only for `init` and `token import`, T-254 terminal-check mutant test, T-255 attestation check (needs gh 2.49+) | |
| 7 | Live HA rows: hamigrate, harelocate, hashutdown | Needs two nodes or a restart |

## Decisions needed from the user
1. Fold `sprint-4` leftovers into PR 9 now (I open it, you merge)?
2. Start the lab nodes for the unverified-lines check (costs money while running)?
3. Confirm clone is `destructive` tier and both backup switches share `allowed_storages` (the Security condition), so code stories can start.
4. Release: cut 1.2.0 after T-256, or after clone and create-backup too?
5. Owner-only settings still open (ruleset review count, Dependabot security updates, pypi reviewer).

## Housekeeping
- Record Sprint 4 velocity and review/retro (sprint-04 still lacks review.md, retro.md).
- Clean merged worktrees and local branches (s4-*, worktree-agent-*, qsec/*); remote branch deletion only with your say-so.
- Agent ids are session-local; start fresh Sonnet agents from the diary briefs (leads only may use larger models).
