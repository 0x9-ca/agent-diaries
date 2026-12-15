# Refinement 06 (Sprint 6)

Date: 2026-12-15. Author: Product Owner. Inputs: the three handoffs, Sprint 5 records (refinement, planning, review, retro, the cross-kind ruling), `RETRO_ACTIONS.md`, `VELOCITY.md`, `IMPEDIMENTS.md`, `docs/PRODUCT_BACKLOG.md` and `CHANGELOG.md` on `main` (dfabd93, 1.2.0). Generic wording only; no flaw detail. Points are PO sizes (1/2/3/5/8); the team re-estimates at planning.

## Sprint goal (one)

Close the output-scoping gap that 1.2.0 shipped with (what the model sees is capped, marked and counted) and make the clone tools refuse any taken number up front, so that no known Security-relevant gap in output or clone is left open for the next minor.

## Standing constraints (not up for debate)
- Restore stays a no. No tags, releases or PRs by agents; the user merges, the Senior Manager tags. Owner-only repo settings: "not at this time".
- Security-owned goldens (`tests/security/*.golden.json`, `tests/fixtures/tier_tools.json`, `pool_treatment.json`) change only with Security's say-so on the diff; developers hand over the diff, they do not commit a golden.
- Lab nodes cost money: nothing starts without the user's approval (RA-31). Plan below is a proposal.
- Version label: a value-only cap change plus a new output property plus a new registry entry is a minor release. The old backlog table calls 1.3.0 "restore"; relabel it when the number is chosen (Senior Manager's call, not a Sprint 6 story).

## Ranked stories

Order is by user risk times value; it is not the build order (the lab-dependent T-267.1 should start early, see Waves).

| Rank | ID | Story | Pts | Lab | Security gate | Goldens | User decision |
|------|----|-------|-----|-----|---------------|---------|---------------|
| 1 | T-256.2a | Design note and decision for the clip half | 2 | no | yes (signs) | none (note only) | yes, D-A and D-B |
| 2 | T-256.2b | Clip half: caps on free-form labels, tag class filter, marker per the decision | 5 | only if the caps table has gaps | yes | yes: output models (`maxLength` and `maxItems` values; plus a property only if D-A says so) | depends on 2a |
| 3 | T-258.1 | Create-backup: renew the guest snapshot and require the guest again just before the vzdump request | 2 | no | yes (policy re-check) | none expected | no |
| 4 | T-256.1 | `dropped` count on list outputs | 2 | no | yes | yes: property addition, revises condition 6 of the T-246 sign-off | yes, D-B |
| 5 | T-267.1 | Live check of the kind-independent free-number read on PVE 8.4 and 9.3 | 2 | yes | yes (Security live lead owns it) | none | lab cost approval |
| 6 | T-267 | Clone pre-check: refuse a taken number of either kind before the request | 3 | uses the 267.1 table; one re-check in the same window | yes | yes: registry entry, surfaces | none beyond lab |
| 7 | T-256.3 | UPID input limit (a) and status `id` from the validated UPID (b) | 2 | no | yes (input check) | probable: tool input schemas in the surface goldens for (a); none for (b) | no |
| 8 | T-266 | Harden the random-value `not in` assertions in the scope fuzz test | 1 | no | no (test only) | none | no |
| 9 | T-269 | Backlog and release-checklist hygiene (RA-28, RA-33, RA-10) | 2 | no | reads only | none | no |
| 10 | T-255 | Attestation and PEP 740 check of the published 1.0.0, 1.1.0 and 1.2.0 files | 1 | no | no | none | yes, D-C |

Committed: **22 points**. Reserve for Quality and Security findings: **6** (28 total). Sizing: Sprint 5 counted 36 (build-heavy, three lab windows), Sprint 4 counted 21 (design-heavy); Sprint 6 has four Security-gated stories that move goldens and Security is the bottleneck again, so I commit under the Sprint 5 count and keep the reserve.

Stretch, only from unused reserve, in this order: T-268 (1), T-253 (3), T-254 (2) = 6.

### Acceptance (testable, 1 to 3 lines each)

**T-256.2a (2).** A note under `sprint-06/` states, per candidate field (guest name, hostname, tags, NIC name, config and status labels, task user), its cap with the source (the Sprint 5 schema table, or the upstream API description where the table has a gap), and whether it is an identifier (never clipped) or a label. It decides D-A (marker only, or a record-level `_truncated_fields`) and D-B (`dropped` yes or no) and carries Security's signature. Check for the writer: `volid` is on the old clip list, but condition 2 of the T-246 sign-off already makes it an identifier that never clips; the note settles that in one line.

**T-256.2b (5).** Each label field has a cap from the note, a literal in the test table (not imported from `src/`), and a test that a value at the cap is shown whole and a value over it is cut with the marker (or flagged, per D-A). Tags keep the per-item filter `[a-z0-9_][a-z0-9_.+-]*` beside the 16 by 32 cap; no valid Proxmox value is cut. Golden diff read line by line by Security: only `maxLength` and `maxItems` values (plus the one agreed property if D-A says so); mutant per condition killed; `make check PYTEST_WORKERS=4; echo rc=$?` shows rc=0.

**T-258.1 (2).** The guest snapshot is renewed and the guest required again after the last pre-request read and immediately before the vzdump request. A test moves the guest out of its pool during the reads: the call is refused and no vzdump request is sent. The mutant "skip the renewed check" fails that test.

**T-256.1 (2).** Only if D-B is yes: every list output that can drop a row carries an integer `dropped` (rows left out whole); `total` is unchanged; the docs sentence "a `total` above the rows listed means rows were left out" is replaced. A test with an over-cap identifier row shows `dropped` equal to the number left out; golden diff is that one property per list model and nothing else.

**T-267.1 (2).** A table on both versions, named by node type before the first result, answers: does `GET /cluster/nextid` with `vmid` answer for a taken number of either kind; what does it answer for a token with no extra privilege (the clone token); the same for a hidden guest of each kind and a free number; and what is the failure shape. One commit per block; the lab restores what it changes; nodes stopped after; nothing but generic results recorded. If the endpoint fails the privilege or behaviour test, the story ends with a written ruling and T-267 is re-planned or declined (the accepted Low residual stands).

**T-267 (3).** Before the clone `POST`, the number is checked with the verified read: taken, or any answer that is not a clean "free", gives the fixed `target_not_allowed` text with no Proxmox text; a failed read is `upstream_error`, never a go-ahead. Tests with the live answers as fixtures (hidden container for a VM clone, hidden VM, free number, read failure, token without the privilege) and three mutants (skip the check, treat an error as free, send the clone before the check) killed. Registry entry limited to one method, path and parameter; goldens regenerated by Security. Live re-check of the visible and hidden cross-kind cases in the same window.

**T-256.3 (2).** (a) A client-supplied UPID over 256 characters is refused at input with a validation error, not as `upstream_invalid_data`. (b) The task status `id` is taken from the validated UPID, so an over-cap upstream `id` cannot fail a status read after a mutation. Tests for both with a mutant each; before changing what is refused, grep the tests for the old behaviour and name both protocol flows in the commit body (RA-32).

**T-266 (1).** The random-value `not in` assertions in `tests/fuzz/test_fuzz_scope.py` read only text after a fixed prefix, or use a fixed secret, as the masking test does; a mutant that leaks the secret still fails; the full suite is run three times with the same result and the rc line is read (RA-16, RA-25).

**T-269 (2).** (1) `docs/PRODUCT_BACKLOG.md` has a row for each of T-253, T-254, T-255 (they exist only in the sprint records today) and a row or a written decline for each live-fix and review Info item that Sprint 5 left without a recorded disposition, in generic wording; no duplicate ID or rank (`grep` shows it, RA-28). (2) `RELEASING.md` gains a pre-tag line: every "before the tag" item named in a Security ruling is on the checklist with an owner (RA-33). No code, no tag.

**T-255 (1).** With `gh` 2.49 or newer, the attestation and PEP 740 checks pass on the 1.0.0, 1.1.0 and 1.2.0 files, or the failure is recorded as a finding; result written generically; no secret. If D-C is "no", the story drops without penalty and the "verify a release" text keeps its present caveat.

### Stretch
| ID | Pts | Acceptance (one line) | Gate |
|----|-----|-----------------------|------|
| T-268 | 1 | The `doctor` zone warning prints only when no refused `SDN.Use` finding exists; test with a grant at `/`. | no |
| T-253 | 3 | `init` and `token import` have a check-only mode: every check runs, nothing is written, same exit codes and refusal text; a test shows the file system untouched. | yes (CLI, secrets path) |
| T-254 | 2 | A named mutant of the terminal check fails a test; proof in the commit body. | no |

## Decisions that belong to the user (ask with AskUserQuestion; PO recommendation first)

- **D-A: marker only, or a record-level `_truncated_fields`?** Recommend **marker only**: the `...[truncated]` marker already tells the model a label was cut; a new key on every record is a golden property addition on many models for almost no extra information, and it invites the same question for every later field. Document it in the SR-23 text and condition 4. Cost of the other choice: about 2 more points and a wider golden.
- **D-B: add `dropped` to list outputs?** Recommend **yes**: today a reader sees `total` above the rows listed with `truncated` false and has to guess; one integer fixes it. It is a public output change (minor release, Security-relevant entry) and revises a signed condition, so the user should say yes or no. If no, T-256.1 is dropped (minus 2 points) and the docs sentence stays.
- **D-C: may a newer `gh` (2.49 or newer) be installed for the provenance check?** This machine has 2.45. Recommend yes, user-local, installed by the user or with their approval. If no, T-255 drops.
- **D-D: lab window approval** (see below), asked by the manager when the window is due.
- Not for Sprint 6, noted so nobody asks twice: the release number and timing of the next minor (Senior Manager and user, after Security passes); branch housekeeping (user's say-so, listed in the senior handoff).

## Lab window proposal (RA-31; nothing starts without approval)

| Item | Proposal |
|------|----------|
| Reason | T-267.1 (free-number read, privilege, hidden cross-kind cases) and the T-267 re-check; plus any schema gap left by the Sprint 5 table for T-256.2b |
| Nodes | One PVE 8.4 and one PVE 9.3, single nodes, on demand; no nested virtualisation, no second node (no guest agent or HA needed) |
| Length | About 3 hours each including build, checks and teardown: **6 node-hours** |
| Stop | Same day; all instances, volumes, addresses, images and groups removed and all regions swept; the live lead records the actual node-hours in TEST_REPORT |
| Count | One window planned. A second one needs the user's approval and a TEST_REPORT line (RA-31). The review states windows planned versus held |
| Not needed | T-258.1, T-256.1, T-256.2a, T-256.3, T-266, T-269, T-255 and the stretch items |
| Before asking | The live lead first checks the Sprint 5 caps table and the upstream API description for T-256.2b, so a gap is known before the window, and prepares a runbook; this keeps the window to one |

## Retro actions RA-27 to RA-33

Working rules, checked at the review, no story: RA-27 (gates in the foreground, one report after the rc line), RA-29 (shared docs by diff), RA-30 (mutation runner clears bytecode, restores mtime), RA-31 (lab windows as above), RA-32 (grep for the old behaviour; both protocol flows; named in T-256.3 and T-267 commit bodies). RA-28 and RA-33 have a story, T-269. RA-28 also applies to this file: T-267.1 and T-269 were searched for in the backlog, the sprint records, `TASKS.md` and the repo docs and are unused; T-256.1 to T-256.3, T-258.1 and T-258.2 are existing IDs.

## Deferred or declined, with reasons

- **T-263.1 (a)**, a `pattern` keyword on the network models: decline. A model pattern cannot express the address parse or the VLAN and MTU ranges, so it is weaker than the parser, and a test already ties each field to its check. (b) and (c) are folded into T-256.2b and T-256.2a. Security to confirm the decline at planning.
- **T-263.2**, host CD-ROM device and bind-mount lines shown as `[unrecognised]`: leave as documented. They fail closed (availability only), are rare, and a bind mount by host path would put a host path in front of the model. Reopen on a user report.
- **T-258.2**, per-node backup lock: not scheduled. Proxmox's own node lock is the real control and several server instances would stay best effort; a lock is gold-plating without a reported queueing problem.
- **T-253, T-254, T-268**: stretch only, see above. T-253 has real first-user value but a Security-gated secrets path and no Sprint 6 Security time to spare.
- **Restore, owner-only repository settings, branch housekeeping, HA live rows `harelocate` and `hashutdown`** (not produced on either version, rows stay hidden), **pinning, HA read tools**: not in this sprint.

## Risks
- Security is the bottleneck: four stories move goldens. Queue: T-256.2a note, T-258.1 diff, T-256.2b and T-256.1 golden in one regeneration (one pass, not two), T-267 diff after the lab table, T-256.3 diff.
- T-256.2b and T-256.1 touch the same models and golden: one developer, one branch, two commits; T-256.3 goes to the same branch only if it stays small.
- The lab window gates T-267: if it slips, T-267 and T-267.1 carry to Sprint 7 as a pair; nothing else waits for it.
- The 1.2.0 clip-half limit stays documented in Known limits until T-256.2b lands.
- Sprint 3 completion is still not in `VELOCITY.md` (SM task, no points).
