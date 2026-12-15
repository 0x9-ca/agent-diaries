# Sprint 4 technical plan (PM draft, 2026-12-15)

Basis: repo at origin/main after PR 7 (1.1.0 plus `pve_list_backups`). Nothing implemented. Generic wording only; no finding detail.
Rules for every item: failing test first, then the fix; own worktree and branch from origin/main; developers commit, integrator pushes; `make check PYTEST_WORKERS=4; echo rc=$?` must show rc=0; Security-owned files (tests/security/*.golden.json, tests/fixtures/tier_tools.json, tests/fixtures/pool_treatment.json) are not edited by developers.

## Golden flags (split into "prepare + hand to Security")
| Item | Changes a golden? | Handling |
|---|---|---|
| 1 CA file check | No (start-up behaviour; no tool or output-model change) | Plain dev story; Security reviews diff (trust path). |
| 2 Output scoping | Yes, later (output_models.golden.json, maybe registry golden) | THIS sprint: design note only. Any later code story = "prepare change + hand to Security". |
| 3 Canary rule | No golden; touches tests/security/test_leakage_e2e.py (Security-area test, not a golden) | Dev prepares, Security approves the diff. |
| 4 Unknown tool envelope | Probably no (golden lists tools, not error shapes). Developer must run test_mcp_surface/test_registry_golden to confirm; if any golden moves, stop and hand to Security. | Dev; Security review. |
| 5 add_tool guard | No (registry is built in register_enabled; guard only blocks later adds). If the guard changes the surface golden: stop. | Dev; Security review. |
| 6 HA doc + live check | No | Docs + lab. |
| 7 T-244 | No | PO/docs. |
| 8 Clone/backup sketches | No (docs only). Later code will change all four mcp_surface goldens, tier_tools.json, registry.golden.json: "prepare + hand to Security" then. | Docs + Security pre-review gate. |

## Item 1: ca_bundle owner and mode check at start
- Files: src/proxmox_mcp/tls.py (`_load_ca_bundle` already stats the file: add owner/mode rule next to the S_ISREG test, raises TLSError, which `build_start_client` maps to the TLS exit code); reuse the existing predicate `ca_exposure` in src/proxmox_mcp/cli/files.py (used by doctor D-09 and token import) rather than a second copy; possibly src/proxmox_mcp/config.py (`_existing_file`, line ~480, and the existing mode check near line 792) if the check belongs at config load. Mirror the secret-file rule in src/proxmox_mcp/auth.py (`_check_secret_metadata`: owner = euid; refuse group/other write). Decide in test: root-owned also allowed? (the intent-file check allows euid or 0; use the same).
- Test first (tests/unit/test_tls_dev.py or test_tls.py; start-up path in tests/unit/test_server_dev.py): file owned by other user (monkeypatch stat uid) refused; mode with group/other write refused; 0644 owned by user accepted (a CA is public, read bits are fine); symlink case as `ca_exposure` defines; error text names no content. Then implement. Add a mutant-style test for each comparison (QA).
- Also: doctor parity test (tests/unit/test_cli_doctor_parity_dev.py) must still agree; docs/CONFIGURATION.md "a CA file others can change" section and the `ca_bundle` row (line ~528) updated from "warning" to "start-up refusal"; CHANGELOG Unreleased line; SR text and docs/security/TRACEABILITY.md only if Security adds an SR (traceability gate runs in `make check`).
- Conflicts: tls.py/config.py (alone among items). Docs CONFIGURATION.md shared with item 6 (different sections, low risk).
- Roles: developer, QA (mutants), Security (review of trust path), docs (small).

## Item 2: output scoping design note (default mode, short attacker-controlled text fields)
- Docs only, Security-owned: new note under docs/security/ (or agent-diaries until Security releases it). Inputs to inspect: src/proxmox_mcp/output.py (sanitising/clipping of names, descriptions, notes; untrusted_text placement), tests/security/test_untrusted_output.py, test_output_models.py, output_models.golden.json. Note lists fields per tool, per-field decision (keep, clip, scope to allowlisted guests, move under untrusted_text, drop in default mode), and the golden diff it would produce.
- No test or golden edits this sprint. Follow-up code story (Sprint 5 or later) is "prepare change + hand to Security": dev prepares code and tests with the golden diff shown, Security applies/approves goldens.
- Conflicts: none with code items; touches no src. Can run any wave.
- Roles: security-engineering (owner); developer only to answer "where in output.py" questions.

## Item 3: tighter argument canary rule
- File: tests/security/test_leakage_e2e.py, check at ~line 307: the argument canary is allowed in any failed call in phase "invalid" (`not (failed and phase == "invalid")`). Tighten to the exact SDK-refusal shape (string result from the SDK, or the envelope allowed to hold the argument canary only where the documented text does). Generator `_bad_arguments` (~line 466) and tests/fakes/leakage.py (`Canaries.argument`) are context. Note that item 4 changes what an unknown tool returns, and `_bad_arguments` does not call unknown tools yet: coordinate (item 3 first or after 4, rebased).
- Test first: a mutant/harness test in tests/harness/test_leakage_canaries.py or test_safety_nets.py proving the tightened rule fails when an invalid-phase result echoes the argument outside the allowed shape (failing against the old rule), then tighten.
- Conflicts: same file as item 4 if item 4 adds an unknown-tool probe to the leakage run. Sequence 3 then 4, or one developer owns both test edits.
- Roles: QA/test (lead), Security review. Not a golden.

## Item 4: unknown tool name returns the error envelope
- Files: src/proxmox_mcp/policy.py `_ToolServer.call_tool` (~line 1383; today only argument validation `ToolError` is converted; an unknown name raises a plain `ToolError`/SDK text) and `Policy.refuse_arguments` or a sibling refusal helper; src/proxmox_mcp/errors.py for the envelope code; docs/TOOLS.md error section.
- Test first: tests/unit/test_strict_arguments_dev.py or test_server_qa.py: call an unregistered name (and a name from a higher tier, which must look identical to a name that does not exist, SR-10/SR-14) and assert same envelope, no echo of the supplied name, is_error true. Add the probe to the leakage run (item 3 file). Then implement the catch in `call_tool`.
- Conflicts: policy.py `_ToolServer` region, same area as item 5.
- Roles: developer, QA, Security review.

## Item 5: add_tool guard on an in-process created server
- Files: src/proxmox_mcp/policy.py (`create_server` / `_ToolServer`, `register_enabled`, `_check_fixed_surface`). Idea: override `add_tool` in `_ToolServer` to refuse after `register_enabled` has finished (seal flag) or when the name is not a registry spec for the enabled tier; failing closed with ConfigError. Keep scope to library use (stdio start-up path already registers once).
- Test first: tests/unit/test_server_dev.py/test_policy_dev.py: after register_enabled, `server.add_tool(...)` raises; before it, the registry path still works; a server not from create_server still refused (existing). Then implement.
- Conflicts: policy.py, same region as item 4: one developer, one branch for 4 and 5 (two commits), or run 5 after 4 merges.
- Roles: developer, QA, Security review.

## Item 6: HA task types doc plus live-check request
- Files: docs/TOOLS.md (lines ~72-80 list `hastart`, `hastop` as guest types; `hamigrate`, `harelocate`, `hashutdown` as hidden; and `STOPPABLE_TASK_TYPES` in src/proxmox_mcp/tools/tasks.py excludes HA); src/proxmox_mcp/validation.py `_GUEST_TASK_TYPE` is the code truth. Write one generic table: type, treated as guest task?, visible under allowed_pools?, stoppable?, and a short "verified on PVE 8/9 on <date>" cell left for the live result.
- Live-check request: a short request document to Security's live agent (lab owner) listing the task types to trigger on an HA-managed guest and what to record (UPID type field and whether the guest ID is present). No addresses. PM does not run lab work.
- Test first: if the live result differs from `_GUEST_TASK_TYPE`, add a validation test (tests/unit/test_task_guest_type_dev.py) first, then fix; otherwise docs only. A code change here would touch validation.py (shared by pools/tasks) and is flagged for Security.
- Conflicts: docs/TOOLS.md shared with item 7 and item 4 (distinct sections).
- Roles: docs, Security live agent (lab), developer only on a mismatch.

## Item 7: T-244 closure check
- State: docs/TOOLS.md already has both statements (wait=false, lines ~789-791; no-OS-agent reboot, ~792-794), generic wording. Gaps against the backlog row: the PVE 9 clause "a snapshot taken in that state fails as a task while the tool answer says ok" is not in the text; "checked on PVE 9" is not recorded. The row in docs/PRODUCT_BACKLOG.md (line 52) still says "Sprint 4 candidate".
- Steps: reader checks wording against policy/tools code (tools/_power.py and snapshots.py for the ok field); if the snapshot sentence is wanted, docs adds one generic sentence to the pve_create_snapshot section; live-ops confirms on PVE 9 (can piggyback on item 6 request); PO flips the row to closed with the PR reference. No code, no Security re-check.
- Conflicts: PRODUCT_BACKLOG.md owned by PO; TOOLS.md shared. Roles: docs, PO, lab (piggyback).

## Item 8: design sketches for clone and create-backup (docs only)
- Inputs: docs/security/reviews/T-165.md (pre-review of M7), docs/security/SECURITY_REQUIREMENTS.md (SR-35, SR-37), src/proxmox_mcp/privcheck.py and endpoints.py (denylist, where clone/backup paths are refused today), policy.py tier/`requires_switch` mechanism (`backup_tools`), tests/security/test_tier_matrix.py. Sketch per tool: tier and switch, parameters and validation, endpoint, privileges, allowlist checks (source VMID, target VMID, storage via `allowed_storages`), wait/locking, audit fields, confirmation, failure modes, golden diff expected, test plan. Restore stays out.
- Gate: Security pre-review signs each sketch before any code story is created; PO then estimates. Output: two sketches under docs/ (or agent-diaries) plus a Security pre-review note. Not code.
- Conflicts: none with code; docs only. Roles: developer or architect-style writer (sketches), security-engineering (gate), PO (acceptance).

## Parallelism and conflict map
- Code-touching: item 1 (tls.py, config.py, cli/files.py, docs CONFIGURATION), items 4+5 (policy.py), item 3 (test_leakage_e2e.py, harness tests). Item 3 and item 4 share the leakage test file (small, rebase-able). 1, (4+5) and 3 touch disjoint src files, so they run in parallel in separate worktrees.
- Docs-only: 2, 6, 7, 8. Shared file risk: docs/TOOLS.md (6, 7, and 4's error text): assign to one docs agent. CHANGELOG.md Unreleased: every code item adds a line; the integrator resolves, or the PM supplies the lines at merge time.

## Waves (3-4 agents at a time, Sonnet, effort <= high)
- Wave 1 (4 agents): A developer item 1 (QA mutants inside the story); B developer items 4 then 5 (one branch, two commits, policy.py); C Security: item 2 design note and then item 8 pre-review; D docs agent: items 7, 6 (TOOLS.md owner) plus the live-check request, with the lab agent asked in parallel by the manager.
- Wave 2 (3 agents): E QA/test item 3 (after 4 merges so the unknown-tool probe can join, else rebase), F developer/writer item 8 sketches (clone, create-backup), G reviewer pass: Security review of waves-1 diffs (items 1, 4, 5) and QA Lead check.
- Wave 3 (2 to 3 agents): follow-ups from live results (item 6 mismatch, item 7 PVE 9 confirmation), Security sign-off on item 8 sketches, integrator merge, PO closes T-244 and updates backlog; item 2 follow-up code story only if Security decides.
- Queued ideas (check-only mode for init and token import; stricter terminal-check mutant test; gh attestation verify) stay out of this plan unless the PO adds them; the first two touch src/proxmox_mcp/cli/ and would not conflict with the above.
