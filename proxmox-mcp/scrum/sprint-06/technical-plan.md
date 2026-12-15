# Sprint 6 technical plan (PM)

Date: 2026-12-15. Author: Marcus (Project Manager). Basis: `origin/main` at the 1.2.0 release (dfabd93), the PO proposal in `refinement.md`, the Sprint 5 records, `RETRO_ACTIONS.md` and the code. Nothing was implemented or run; no lab node was started. Generic wording only; paths are repo-relative.

Rules for every story: failing test first; own worktree and branch `s6-<story>` cut from `sprint-6` (itself cut from `origin/main` by the integrator); developers commit and do not push; the integrator pushes non-main branches only; `make check PYTEST_WORKERS=4; echo rc=$?` as its own foreground command, rc line read, one report after (RA-22, RA-27); Security-owned files (`tests/security/*.golden.json`, `tests/fixtures/tier_tools.json`, `tests/fixtures/pool_treatment.json`) are never committed by a developer: the developer hands over the diff, or stops if a golden moves that this plan says should not.

## 1. Where I disagree with the PO proposal (read this first)

| # | PO text | What the code says | Change |
|---|---------|--------------------|--------|
| 1 | T-256.3(a): "client UPID over 256 refused at input"; goldens "probable" | The parser limit (`_UPID_MAX_LEN` = 512 in `validation.py`) is shared by the argument path and the upstream path (`TaskRef.from_upstream`, task-list rows). Lowering the constant would make an over-256 upstream task row fail the whole list instead of being left out whole (the Sprint 5 identifier half; `test_identifier_scoping.py` pins "parser allows up to 512"). The tool input schemas carry `maxLength` 512 for the UPID argument | Limit only the argument side (`TaskRef.from_argument` and the argument schema); leave the upstream parse at 512. Goldens are certain, not probable: the six `mcp_surface*.golden.json` files each have 3 or 4 `maxLength` 512 lines, value-only. RA-32 applies in full (see section 4) |
| 2 | T-267.1 and T-267 in "one window, 6 node-hours", T-267 re-check "in the same window" | A re-check of T-267 needs T-267 built. If the code waits for the table, the nodes sit idle for the build, or a second window is needed | Build T-267 on the fake before the window (registry entry, handler, structure tests; live fixtures filled after Block A), merge only after the table. One window, 2 nodes, about 4 h each: **8 node-hours** (hard stop 9). Fallback: 6 node-hours for the table only, re-check deferred as a pair to Sprint 7 (about 3 more later) |
| 3 | T-256.2a "carries the caps with source" as a fresh table | `sprint-04/t246-output-scoping-design.md` already has the per-field table, and the Sprint 5 lab block 5 has the schema limits. Two rows now contradict shipped code or rulings: task `id` (note says clip to 32; condition 2 and the shipped `TaskIdStr` make it an identifier at 128, never clipped) and `pool` (identifier at 64, already shipped). The tag class filter is written `[a-z0-9_][a-z0-9_.+-]*`; verify whether Proxmox accepts upper case in a tag, since a filter that drops a valid value breaks "no valid value cut" | 2a is a reconcile-and-decide note, not a research story. Keep 2 points because Security's signature is the long pole. The tag-case question goes on its checklist |
| 4 | Sprint 6 has no docs or release-notes story | T-256.2b, T-256.1, T-256.3 and T-267 all touch `docs/TOOLS.md`, the SR-23 text, `CHANGELOG.md` Unreleased and the Known limits line. Four writers on four shared docs is the RA-29 failure from Sprint 5 | Add **T-270** (2 points), one docs writer after the code merges: CHANGELOG Security-relevant entry, TOOLS.md caps and `dropped` text, SR-23 and TRACEABILITY, Known limits removal, condition-7 wording ("reduces room, does not stop injection"), commands run. ID checked: no hit for T-270 in the backlog, `TASKS.md`, the sprint folders or the repo docs (RA-28). Developers write only story-local sentences in their own docs sections; CHANGELOG and PRODUCT_BACKLOG rows are written by T-270 and T-269 from the commit bodies |
| 5 | D-A "other choice costs about 2 points" | A record-level `_truncated_fields` is a new optional property on every record model that carries a clipped field (about 14 record models in `qemu_read.py`, `lxc_read.py`, `cluster.py`, `storage.py`, `tasks.py`, `task_tracker.py`) plus every constructor site, the golden property additions and the `FREE_TEXT_NAMES` and approved-type checks in `test_output_models.py` | If the user chooses it, T-256.2b is **8**, not 7. Marker only stays at 5 |
| 6 | T-256.1 "2 points" | `RecordPage.dropped` already exists in `_support.build_page`; the work is the field on the list models, the constructor sites, one parametrized test, the golden and a docs sentence. Ten list models | Keep 2. One extra test the PO did not name: a row hidden by the allowlists with an over-cap identifier counts in neither `total` nor `dropped` (a leak check for Security) |
| 7 | T-256.2b and T-256.1 "one branch, two commits" | Agreed. T-256.3(b) edits `task_tracker.py` and `tasks.py`, which T-256.2b also edits (task `id` and `user` types) | T-256.3 merges first; T-256.2b rebases on it |

## 2. Sizing (Sprint 1 to 5 scale: 1, 2, 3, 5, 8)

| ID | PO | PM | Why | Risk |
|----|----|----|-----|------|
| T-256.2a | 2 | 2 | Reconcile the existing T-246 table with shipped code and the lab schema table; decide D-A and D-B; Security signs. Little code, long signature queue | Low. Blocks 2b and 1 |
| T-256.2b | 5 | 5 (8 if D-A is `_truncated_fields`) | New label and token types in `output.py`; about 90 annotation changes across five tool modules; tag class filter (new behaviour); caps table as literals in `tests/security/test_output_models.py`; a mutant per condition; about 90 value-only golden lines; SR-23 text | Medium. Widest diff of the sprint; Security review is the bottleneck |
| T-258.1 | 2 | 2 | One handler in `tools/backup.py`: renew the call snapshot after the last read, require the guest and its lock again, then the request. One test with a pool move during the reads, on both flows (section 4) | Low |
| T-256.1 | 2 | 2 | Field `dropped` on ten list models from the existing `RecordPage.dropped`; one parametrized test over every list tool; golden property addition; docs sentence | Low code, medium review (revises T-246 condition 6) |
| T-267.1 | 2 | 2 | Lab table, one agent, runbook prepared in advance; no code | Medium: lab cost, and the answer may end T-267 |
| T-267 | 3 | 3 | One GET registry entry, handler check before the clone request, fake route, five fixtures, three mutants; goldens: registry only | Medium: failure shape from the table decides how "taken" is told apart from "read failed". Can grow to 5 if the shapes differ by version |
| T-256.3 | 2 | 2 | (a) argument-side limit and six surface goldens; (b) status `id` from the validated UPID; a test and mutant each | Low to medium (see row 1 above) |
| T-266 | 1 | 1 | Test only, `tests/fuzz/test_fuzz_scope.py` (the `not in` assertions at the confirm-echo and secret-intake tests) | Low. Three full runs only on a quiet machine |
| T-269 | 2 | 2 | Three backlog rows (T-253, T-254, T-255: grep shows none today), dispositions for the Sprint 5 Info items, one `RELEASING.md` line; single writer of `PRODUCT_BACKLOG.md` | Low |
| T-255 | 1 | 1 | Only if D-C is yes; no repo file except a generic result line | Low. Needs the user to install a newer `gh` |
| **T-270 (new)** | n/a | 2 | Docs close-out, see row 4 | Low |

Totals: PO 22; PM **24** (with T-270). Sprint 5 counted 36, Sprint 4 counted 21.

## 3. Files touched

| Story | Source | Tests | Security-owned | Docs |
|-------|--------|-------|----------------|------|
| T-256.2a | none | none | none | note under `sprint-06/` (Security signs) |
| T-256.2b | `output.py`, `tools/qemu_read.py`, `tools/lxc_read.py`, `tools/cluster.py`, `tools/storage.py`, `tools/snapshots.py`, `tools/tasks.py`, `task_tracker.py` | `tests/security/test_output_models.py` (approved types, caps literals), `tests/security/test_untrusted_output.py`, per-model tests in `tests/tools/`, a tag-filter test | `output_models.golden.json` | TOOLS.md caps paragraph, SR-23 and TRACEABILITY (text via T-270) |
| T-256.1 | the ten list models in the same tool modules; `tools/__init__.py` docstring sample | one parametrized test in `tests/tools/` or `tests/security/test_identifier_scoping.py` | `output_models.golden.json` (property added to each list model) | TOOLS.md lines on `total` and `truncated` |
| T-258.1 | `tools/backup.py` | `tests/tools/test_backup_create.py` | none expected (stop if one moves) | none |
| T-267 | `endpoints.py` (new `EndpointId`, one GET entry, one `vmid` key), `tools/clone.py` | `tests/unit/test_endpoints_clone.py`, `tests/tools/test_clone.py`, `tests/fakes/pve.py` (route `GET /cluster/nextid`: visible, hidden of each kind, free, error, no privilege) | `registry.golden.json`; surface goldens only if a clone tool description changes (do not change it) | TOOLS.md clone text, `docs/BACKLOG_V1X.md` sentence that the server never calls `nextid` (update: only with the `vmid` parameter) |
| T-267.1 | none | none | none | the table in `docs/TEST_REPORT.md` (generic) and a Security ruling in `sprint-06/` |
| T-256.3 | `validation.py` (argument side only), `task_tracker.py` (status `id`), `tools/tasks.py` | `tests/security/test_identifier_scoping.py` (keeps the 512 upstream case), `tests/tools/test_tasks.py`, task tracker tests | six `mcp_surface*.golden.json` (3 or 4 `maxLength` lines each) | TOOLS.md one sentence |
| T-266 | none | `tests/fuzz/test_fuzz_scope.py` | none | none |
| T-269 | none | none | none | `docs/PRODUCT_BACKLOG.md`, `docs/RELEASING.md` |
| T-255 | none | none | none | one result line in `docs/TEST_REPORT.md` |
| T-270 | none | none | none | `CHANGELOG.md`, `docs/TOOLS.md`, `docs/security/SECURITY_REQUIREMENTS.md`, `docs/security/TRACEABILITY.md`, `docs/VERSIONING.md` if the entry needs it |

The new `tests/fakes/pve.py` route already has what it needs: the fake hides guests by pool and kind (`_guest_visible`), so hidden-guest and visible cases are small.

## 4. Conflict map and dependencies

| Shared file or area | Stories | Handling |
|---------------------|---------|----------|
| `tools/tasks.py`, `task_tracker.py` | T-256.3(b), T-256.2b (task `id`, `user`), T-256.1 (`TaskList`) | Order: T-256.3, then T-256.2b, then T-256.1 (last two on one branch) |
| `output.py`, `qemu_read.py`, `lxc_read.py`, `cluster.py`, `storage.py`, `snapshots.py` | T-256.2b, T-256.1 | One developer, one branch, two commits |
| `validation.py` | T-256.3 only | none |
| `tools/backup.py` | T-258.1 only | none |
| `endpoints.py`, `tools/clone.py` | T-267 only | none |
| `tests/fakes/pve.py` | T-267 (new route), T-256.2b and T-256.1 (over-cap rows) | add-only edits, applied by diff (RA-29) |
| `tests/security/test_identifier_scoping.py` | T-256.3, T-256.1 | T-256.3 first; the 512 upstream assertion must still hold |
| `docs/TOOLS.md`, SR-23, `CHANGELOG.md` | all four code stories | story-local sentences only; the rest in T-270 |
| `docs/PRODUCT_BACKLOG.md` | T-269 plus status of every story | T-269 is the only writer, one closure commit at the end |
| Goldens | see section 5 | Security only |

Dependencies: T-256.2a (and D-A, D-B) before T-256.2b and T-256.1. T-267.1 table before T-267 merges; T-267 builds on the fake in parallel. T-269 and T-266 and T-258.1 depend on nothing. T-270 after the code stories merge. T-255 after D-C.

RA-32 for T-256.3(a) and T-258.1. Before each change, grep the tests for the old behaviour (`512`, `upid` length, "no re-check", `renew`). The two protocol flows to name in the commit body: for T-258.1, the flow with `allowed_pools` set (policy renews the snapshot before the handler) and the flow without it (nothing renews; this is the flow Sprint 5 T-257 F-1 could not see); for T-256.3(a), the argument path (by-ID tools and `pve_stop_task`) and the upstream path (task list rows and `TaskRef.from_upstream`), which must keep dropping an over-cap row rather than fail.

T-267 design points for Security's note (not assumed): `GET /cluster/nextid` must never be sent without `vmid` (without it Proxmox chooses a number, the concern recorded in `BACKLOG_V1X.md`); a test asserts the parameter on every call and a mutant removes it. The registry allows the one key. "Taken" is told from "read failed" by the exact shape the table records (status and reason fixed by the live answer); every other non-clean answer that is a refusal is `target_not_allowed`, and transport failures, timeouts and 5xx are `upstream_error`. The check sits in the handler after the confirmation answer and the renewed source check, before the clone request.

## 5. Golden handling (Security owns every golden)

| Order | Story | File | Expected diff | Rule |
|-------|-------|------|---------------|------|
| 1 | T-256.3(a) | six `mcp_surface*.golden.json` | 3 or 4 `maxLength` 512 to 256 lines per file, value only | Security regenerates, reads line by line |
| 2 | T-256.2b | `output_models.golden.json` | `maxLength` and `maxItems` values only (about 90 lines, repeated per tool), no property, `required` or type change; plus the one property only if D-A says so | T-246 condition 6 |
| 3 | T-256.1 | `output_models.golden.json` | one added integer property `dropped` per list model (ten) and nothing else | Revises condition 6; needs the user's D-B first. A separate Security commit from step 2 so each diff is read against its own condition, in one sitting |
| 4 | T-267 | `registry.golden.json` | one new GET entry, one parameter, no pinned value | After the table |

`tier_tools.json` and `pool_treatment.json` are expected unchanged (no tool added or removed). T-258.1, T-266, T-269, T-255, T-270 move none; a developer whose run moves a golden stops and hands over. After every merge: diff the goldens against `origin/main` and check sha256 against the value Security signed (RA-03). Shared docs merge by applying the diff, never a whole-file checkout (RA-29).

## 6. Wave plan

Agents: Sonnet for developers, writers, QA and the integrator; the Security and live leads are the existing lead roles. Effort at most high. At most 4 agents at once; never two full test suites at once. Each agent starts in its own worktree, creates `s6-<story>` from `sprint-6`, commits, hands back with Done/Next/Blockers, and does not push.

Before wave 1 (Senior Manager, AskUserQuestion): D-A, D-B, D-C, and the lab approval D-D (asked now so the window can be scheduled; nothing starts until approved). The integrator cuts `sprint-6` from `origin/main`.

| Wave | Agents (max 4) | Work | Exit |
|------|----------------|------|------|
| 1 (no cost) | S1 Security lead; D1 developer; D2 developer; L1 live lead | S1: T-256.2a note (needs D-A and D-B). D1: T-266, then T-258.1, then T-256.3 (three branches, small, no shared files with D2; T-256.3 last because it waits for Security on six goldens). D2: T-267 on the fake (registry entry, handler, structure tests and mutants; live fixtures left as placeholders). L1: runbook for T-267.1 and the T-267 re-check, plus the caps-table gap check against the upstream API description (no node needed); the lab proposal | Note signed; D1 stories each reviewed by Security (S1 after the note); runbook ready; D-D answered |
| 2 (lab window, one live agent) | L1 on the nodes; D2 on standby for fixtures; S1 watching | Block 0: schema gap check on a node (15 min). Block A: T-267.1 table on 9.3 and 8.4, one commit per block. D2 fills fixtures from Block A. Block B: re-check of the built T-267 branch on visible and hidden cross-kind cases. Teardown and region sweep the same day, node-hours written in `TEST_REPORT.md` | Table and ruling; T-267 merge decision (or decline) |
| 2b (parallel to the window, no cost) | D3 developer; W1 writer (T-269) | D3: T-256.2b then T-256.1 (one branch, two commits) once 2a is signed. W1: T-269 backlog rows and `RELEASING.md` line (no code), T-255 if D-C is yes | each reviewed by Security |
| 3 | S1, Q1 (QA lead), W2 writer, integrator | T-270 docs after the merges; Security code review of every diff plus the adversarial pass and attack-surface map by the second team; QA duplicate audit and slowest tests; integrator merge order: T-266, T-258.1, T-256.3, T-256.2b with T-256.1, T-267, docs; stretch only from unused reserve | Review, retro, velocity row |

Merge order into `sprint-6`: 1 T-266, 2 T-258.1, 3 T-256.3 (+ surface goldens), 4 T-256.2b then T-256.1 (+ output golden, two Security commits), 5 T-267 (+ registry golden, only after the table), 6 T-269, 7 T-270, T-255 whenever. The integrator pushes only after `make check` rc=0 read in a separate command.

## 7. Lab window (proposal only; nothing started; RA-31)

| Item | Proposal |
|------|----------|
| Needed | Yes |
| Reason | T-267.1 (does the free-number read answer for a taken number of either kind, for the clone token with no extra privilege, for a hidden guest of each kind, and what is the failure shape) and the live re-check of the built T-267; the caps-table gap check for T-256.2b reads the API description on the same nodes (no extra hours) |
| Versions | One PVE 8.4 single node and one PVE 9.3 single node, on demand, node type named first in the report. No second node, no nested virtualisation, no HA |
| Node-hours | **8** expected (about 4 h each: build, Block 0, Block A, fixtures hand-off, Block B, teardown); hard stop at 9. Fallback 6 if the re-check is deferred to Sprint 7 (then roughly 3 more later, so the single window is cheaper) |
| Stop | Same day; all instances, volumes, addresses, images, snapshots and groups removed and all regions swept; live lead records actual node-hours in `TEST_REPORT.md`; one window planned, a second needs the user's approval |
| Before asking | L1 checks the gap table and prepares the runbook, so the window is one pass |

## 8. Recommended commit

| | Points |
|-|--------|
| T-256.2a 2, T-256.2b 5, T-258.1 2, T-256.1 2, T-267.1 2, T-267 3, T-256.3 2, T-266 1, T-269 2, T-255 1, T-270 2 | **24** committed |
| Reserve for Quality and Security findings | 6 (30 total) |
| Stretch from unused reserve only | T-268 (1), T-254 (2), T-253 (3) |

Basis: Sprint 5 counted 36 (build-heavy, three windows), Sprint 4 counted 21 (design-heavy). Sprint 6 is mixed (3 design or lab stories, 8 build), three stories wait for user decisions, and Security gates seven of eleven. 24 is under the Sprint 5 count with the reserve kept. Swing: D-B no is minus 2; D-C no is minus 1; D-A `_truncated_fields` is plus 3; if the table kills T-267 the pair counts 2 of 5 and T-267 is declined with a ruling (the PO decides how to count). Descope order if the sprint runs long: stretch, T-255, T-266, T-269, then T-256.1; T-256.2a and T-256.2b and T-267.1 are the sprint goal.

## 9. Risks (Marcus's list)

1. Security is the bottleneck: four Security-gated golden passes plus one note. Queue them in the order of section 5; give S1 the 2a note first.
2. Merge conflicts: all in the T-256 family. One developer, one branch, T-256.3 first.
3. The window and T-267: if the table says no, the speculative build is waste (3 points at most); it is cheaper than a second window.
4. Docs collisions: single writers for the backlog (T-269) and the release docs (T-270).
5. Mutation runner (RA-30): T-256.2b has many named mutants; the runner restores files with a later mtime and clears bytecode caches, and no edit happens during a run.
6. Two full suites at once oversubscribe the machine (IMP-004); T-266's three runs go in a quiet slot.
7. Backlog IDs: T-256.2a, T-256.2b, T-267.1, T-269 and T-270 appear only in sprint records; T-269 adds the rows. T-256.2 already has a backlog row (rank 14); the a and b sub-rows keep their own ranks (RA-28).
8. User-decision wait: D-A and D-B hold T-256.2b and T-256.1; ask before wave 1.
