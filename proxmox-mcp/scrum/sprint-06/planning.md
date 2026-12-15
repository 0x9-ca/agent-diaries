# Sprint 6 planning

Date: 2026-12-15 | Milestone: public, toward the next minor (number and date are the Senior Manager's and the user's call, not a story) | Scrum Master: Bree | Work branch: `sprint-6`, cut from `origin/main` (dfabd93, 1.2.0) by the integrator
Sources: `refinement.md` (PO), `technical-plan.md` (PM), the three handoffs, `RETRO_ACTIONS.md`, `VELOCITY.md`, `IMPEDIMENTS.md`, `sprint-05/*`, `docs/PRODUCT_BACKLOG.md`. Status: proposed for the user's decisions (below); no agent has started and no lab node was started. Generic wording only.

**Sprint goal:** close the output-scoping gap that 1.2.0 shipped with (what the model sees is capped, marked and counted) and make the clone tools refuse any taken number up front, so that no known Security-relevant gap in output or clone stays open for the next minor. No tag, no PR and no release in this sprint.

## Reconciliation of the PO and PM inputs
Rule applied: the PM's sizing wins on points, the PO's order wins on rank. Where they differ I say so; I did not decide any technical matter.

| # | Point | PO | PM | Recorded as |
|---|-------|----|----|-------------|
| 1 | Total | 22 pts, no docs story | 24 pts with new T-270 | **24** (PM). The PO did not plan a docs story; four code stories touch the same shared docs, so I accept T-270 (RA-29). The PO should confirm it at planning (PO owns acceptance) |
| 2 | T-256.3 scope | "probable" golden change; one shared UPID limit implied | Limit the argument side only; six surface goldens are **certain** | PM (code-checked). Points unchanged (2) |
| 3 | Lab hours | 6 node-hours (table only) | 8 expected, hard stop 9 (table plus re-check of the built T-267 in one window) | PM's 8 is the **proposal**; 6 is the stated fallback (re-check deferred, about 3 more hours later). User decision D-D |
| 4 | T-267 timing | Gated on the T-267.1 table | Build on the fake in wave 1, merge only after the table | PM's build order, PO's gate kept: **no merge before the table**. Risk: up to 3 points of speculative build if the table ends T-267 (PO decides how the pair is counted; see descope) |
| 5 | T-256.2b size | 5 | 5, or 8 if D-A picks a record-level `_truncated_fields` | Committed at 5 on the PO's recommendation (marker only). If the user picks the other option the commit becomes 27 (see D-A) |
| 6 | T-256.2b dependency | none on T-256.3 | depends on T-256.2a and T-256.3 (both edit `tools/tasks.py` and `task_tracker.py`) | PM. Rank stays the PO's (T-256.3 is rank 7) but it is **built and merged early** |
| 7 | T-256.1 rank | rank 4, before T-267.1 | after T-256.2b, same branch, two commits | Rank is the PO's; build order is the PM's (it needs the new models of 2b) |
| 8 | T-255 | rank 10, 1 pt | 1 pt | Agreed |

Rank is the importance order; the build order is in the waves. They differ on purpose and the table says which is which.

## Velocity basis
Sprint 1: 44 of 44. Sprint 2: 46 of 46. Sprint 3: 36 committed, completion not recorded (not verified). Sprint 4: 21 of 21 (design-heavy). Sprint 5: 39 committed, 36 counted (build-heavy, three lab windows). Last three with a recorded figure: 21, 36 and Sprint 2's 46; the last two sprints average 28.5. Sprint 6 commits **24** with a **6** reserve (30 total), a little under the two-sprint average because four stories move goldens and Security is the narrow pipe again. Design-only share is small (T-256.2a and T-267.1, 4 of 24).

## Committed (by rank)
| Rank | Story | Pts | Gate | Lab | Needs user decision |
|------|-------|-----|------|-----|---------------------|
| 1 | T-256.2a design note and decision, clip half | 2 | yes, Security signs | no | D-A, D-B |
| 2 | T-256.2b clip half: caps, tag class filter, marker per decision | 5 | yes | no (gap check on the lab nodes, no extra hours) | D-A |
| 3 | T-258.1 create-backup: renew snapshot, require guest again before the request | 2 | yes | no | no |
| 4 | T-256.1 `dropped` count on list outputs | 2 | yes | no | D-B (drops 2 pts if no) |
| 5 | T-267.1 live check of the kind-independent free-number read, PVE 8.4 and 9.3 | 2 | yes | yes | D-D |
| 6 | T-267 clone pre-check, either kind | 3 | yes | yes (re-check in the same window) | D-D; gated on T-267.1 |
| 7 | T-256.3 UPID input limit, status id from the validated UPID | 2 | yes | no | no |
| 8 | T-266 fuzz test assertion hardening | 1 | no | no | no |
| 9 | T-269 backlog and release-checklist hygiene | 2 | reads only | no | no |
| 10 | T-255 attestation and PEP 740 check of 1.0.0, 1.1.0, 1.2.0 | 1 | no | no | D-C (drops 1 pt if no) |
| 11 | T-270 docs close-out (CHANGELOG Unreleased, TOOLS, SR-23, TRACEABILITY, VERSIONING if needed) | 2 | yes (docs of a Security-relevant change) | no | no |

Committed: **24**. Reserve for Quality and Security findings: **6**. Stretch from unused reserve only, in this order: T-268 (1), T-253 (3), T-254 (2) = 6.
Points if the user decides otherwise: D-B no is **22**; D-C no is **23**; both no is **21**; D-A record-level is **27** (24 + 3 for T-256.2b at 8); lab not approved moves T-267.1 and T-267 (5) to Sprint 7: **19**.

ID check (RA-28), by me with grep on the backlog, `TASKS`-style files, all sprint folders and the repo docs: T-267.1, T-269 and T-270 appear only in this sprint's PO and PM records (not used elsewhere); T-256.1 to T-256.3, T-258.1, T-258.2, T-263.1, T-263.2, T-266, T-267 and T-268 are existing backlog rows. Not verified: any ID held only in a private folder (not read, by rule).

## Descope order (the PO decides; the SM records)
1. Stretch (not started unless reserve remains).
2. T-255 (needs the user's install and has no code).
3. T-266 (test-only, cheap to carry).
4. T-256.1 (value depends on D-B; carries without harming T-256.2b; the docs sentence stays).
5. T-267.1 and T-267 together, as a pair, if the lab window slips or the table rules it out. T-267 never merges alone, and never without the table.
6. T-269 (but its RA-33 line is wanted before the next tag).
Not descoped without a user decision: T-256.2a, T-256.2b, T-258.1, T-256.3, T-270 (the T-270 text shrinks with whatever is carried).

## Waves (at most 4 agents at once, WIP limit 5; Sonnet except the Security and live leads; effort at most high)
Every agent: own worktree, own branch `s6-<story>` from `sprint-6`, failing test first, commits and does not push; ends with Done/Next/Blockers and a hand-back; integrator pushes non-main branches only (RA-23, RA-27).

- **Before wave 1 (Senior Manager, AskUserQuestion):** D-A, D-B, D-C and the lab approval D-D. The integrator cuts `sprint-6` from `origin/main`. Wave 1 does not start the stories that depend on a decision until it is answered.
- **Wave 1, no cost (4 agents):** S1 Security lead writes the T-256.2a note (needs D-A, D-B). D1 developer: T-266, then T-258.1, then T-256.3 (three small branches). D2 developer: T-267 on the fake (live fixtures left as placeholders, not merged). L1 live lead: runbook for T-267.1 and the re-check, plus the caps-table gap check against the upstream API description (no node).
- **Wave 2, lab window (one live agent, Security watching), only after approval (D-D):** Block 0 schema gap check; Block A the T-267.1 table on PVE 9.3 and 8.4, one commit per block, node type named first; D2 fills the fixtures; Block B re-check of the built T-267; teardown and region sweep the same day; actual node-hours into `TEST_REPORT.md`.
- **Wave 2b, parallel, no cost:** D3 developer: T-256.2b then T-256.1 on one branch, two commits, once the note is signed and T-256.3 is merged. W1 writer: T-269 (single writer of the backlog, one closure commit at the end) and T-255 if D-C is yes.
- **Wave 3:** W2 writes T-270 after the merges; Security reviews every diff; **the lead team follows up with a complete adversarial review and the attack-surface map**; QA Lead duplicate audit and slowest tests (>5 s named); integrator merge in the order below; sprint review, retro, velocity row.

Merge order into `sprint-6`: T-266, T-258.1, T-256.3 (with six surface goldens), T-256.2b then T-256.1 (output golden as two Security commits), T-267 (registry golden, only after the table), T-269, T-270; T-255 any time.

## Conflict map
- `tools/tasks.py`, `task_tracker.py`: T-256.3(b), T-256.2b and T-256.1; merge T-256.3 first, then 2b with 1.
- `output.py` and the qemu_read, lxc_read, cluster, storage, snapshots modules: T-256.2b and T-256.1, one developer, one branch, two commits.
- `validation.py`: T-256.3 only, argument side only (the upstream parse keeps its shared 512 limit; `test_identifier_scoping.py` must still hold that).
- `tools/backup.py`: T-258.1 only. `endpoints.py`, `tools/clone.py`: T-267 only.
- `tests/fakes/pve.py`: T-267 (route) and over-cap rows of T-256.2b and T-256.1; add-only edits, applied as a diff (RA-29).
- `tests/security/test_identifier_scoping.py`: T-256.3 then T-256.1.
- `docs/TOOLS.md`, SR-23, `CHANGELOG.md` Unreleased: story-local sentences only; the remainder is T-270's.
- `docs/PRODUCT_BACKLOG.md`: T-269 is the only writer.

## Golden handling
No developer commits a golden; Security regenerates, reads each line, and commits it alone. Four passes, queued in this order: (1) six `mcp_surface*.golden.json` for T-256.3 (value-only); (2) `output_models.golden.json` for T-256.2b (`maxLength`, `maxItems` values only, plus one property only if D-A says so); (3) the same file for T-256.1 (one integer `dropped` per list model, ten models, a separate commit); (4) `registry.golden.json` for T-267 (one GET entry, after the table). `tier_tools.json` and `pool_treatment.json` are expected unchanged; a developer whose golden moves where this plan says none will stop and hand over. sha256 checked after every merge (RA-03, RA-29). `make check PYTEST_WORKERS=4; echo rc=$?` is its own foreground command, rc read, push in a separate command only on rc=0 (RA-22, RA-27).

## Lab window (proposal; nothing started; RA-31)
Reason: T-267.1 and the T-267 re-check (plus the caps gap check at no extra hours). One PVE 8.4 and one PVE 9.3 single node, on demand, node type named first; no second node, no nested virtualisation, no HA. **8 node-hours expected (about 4 h each), hard stop 9;** same-day teardown and region sweep; actual hours into `TEST_REPORT.md`. One window planned; a second needs the user's approval. The review lists windows planned versus held.

## Risks and dependencies
- Security is the bottleneck: one note and four golden passes. Mitigation: the queue above; the PO wants the 2a note signed first.
- The user decisions gate 4 to 9 points (D-A, D-B), 1 point (D-C) and 5 points (D-D). If they stall, wave 1 still has T-266, T-258.1, T-256.3 and the T-267 build (merge held).
- T-256.2b waits for both the signed note and the T-256.3 merge: D3 may idle; if T-256.3 slips, 2b starts on its own files and rebases (PM to confirm).
- Table may end T-267 (privilege or behaviour fails): up to 3 points of speculative build; the accepted Low residual stands and a ruling is written.
- T-256.3(a) must not lower the shared upstream limit (an over-256 upstream task row would fail a whole list). RA-32 grep and both protocol flows named in the commit body.
- A tag class filter `[a-z0-9_][a-z0-9_.+-]*` may drop a valid upper-case tag; Security checks the upstream description before signing the note.
- `dropped` must not count rows hidden by the allowlists (information leak); test required.
- T-267 must never send `GET /cluster/nextid` without `vmid` (Proxmox would choose a number); test and mutant required.
- Hand-backs: the Sprint 5 background-gate problem (IMP-003 usage limits too). Every brief ends with Done/Next/Blockers and a hand-back; if none arrives the manager reads branches and diaries.
- Sprint 3 completion is still blank in `VELOCITY.md`; I will not guess it. The Sprint 6 velocity row is written at close (RA-26).

Open impediments carried in: IMP-003 (usage limits), IMP-004 (runtime budget, soft per D-31). No new impediment logged by this planning.

## Retro actions taken in
| RA | How it is taken in | Check at the review |
|----|--------------------|---------------------|
| RA-27 | Every brief says: gate in the foreground, one command with the rc line, one report after | No report delivered twice; no agent ended with a gate pending |
| RA-28 | IDs grepped (see above); T-270 and T-269 and T-267.1 new; T-269 audits the backlog | Backlog has no duplicate ID or rank |
| RA-29 | Shared docs by diff; T-270 is the single docs closer; fake add-only edits | `git diff` of each shared doc after a merge shows no unintended removed line |
| RA-30 | QA brief: mutation runner restores with a later mtime and clears bytecode; no edits during a run | Runner script does both |
| RA-31 | Lab window above with reason, approval need, stop time, node-hours | Review: windows planned versus held; TEST_REPORT line |
| RA-32 | Named in T-256.3 and T-267 acceptance: grep for the old behaviour; both flows | Commit bodies name the grep and both flows |
| RA-33 | T-269 adds the release-checklist line; every "before the tag" item in a Security ruling written this sprint is given an owner on the day | Release checklist lists each such item |
| Standing | RA-01 to RA-07, RA-11 to RA-16, RA-18 to RA-26 as before; RA-12: this sprint **a `daily-NN.md` per batch of reports is expected** (not met in Sprint 5) | One daily file per batch |

Definition of Done: `WORKING_AGREEMENT.md`; the SM checks only that the evidence exists and cannot waive any line.

## Decisions for the user (full options in the hand-back)
D-A marker only or record-level `_truncated_fields` (recommend marker only). D-B `dropped` count yes or no (recommend yes). D-C a newer `gh` for T-255 (recommend yes, user-local). D-D lab approval, 8 node-hours, hard stop 9 (recommend approve once the runbook is ready; fallback 6). Not asked: the next release number and timing (after Security passes), housekeeping of remote branches, owner-only settings, restore (all settled or out of scope).
