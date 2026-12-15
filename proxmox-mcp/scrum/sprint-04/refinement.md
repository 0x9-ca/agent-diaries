# Refinement 04 (Sprint 4)

Date: 2026-12-15. Author: Product Owner. Inputs: manager handoff, team charter, Sprint 3 records, docs/PRODUCT_BACKLOG.md, docs/BACKLOG_V1X.md, CHANGELOG.md, docs/security/. Next free id was T-245 (T-244 exists). Points are PO sizes; the team re-estimates at planning. Wording is generic on purpose: Security's finding detail is private and stays out of every file. Type: build = code or tests change; design-only = no code, a written note or sketch is the deliverable.

Rule for goldens: tests/security/*.golden.json, tests/fixtures/tier_tools.json and pool_treatment.json change only with Security's say-so on the diff. No story below edits a golden except where marked "with Security".

| Story | Type | AC | SR refs | Tier | Test notes | Pts | Ready? |
|-------|------|----|---------|------|------------|-----|--------|
| T-245 CA bundle file owner and mode check at start | build | See A1 | SR-27 (TLS trust), SR-22 secrets-file rules by analogy (Security to confirm) | none | Unit tests per owner/mode case; mutant that drops the check is caught | 3 | Yes, after Security confirms the rule (owner = server user, not group/world writable) |
| T-246 Short attacker-controlled text fields in default mode: DESIGN NOTE | design-only | See A2 | SR-23 to SR-25 (untrusted text) | none | None; no code, no golden edit | 3 | Yes |
| T-247 Tighter argument-canary rule in the leakage test | build | See A3 | SR-13, SR-23 | none | Test-only; mutant proof | 2 | Yes |
| T-248 Unknown tool name returns the error envelope | build | See A4 | SR-32 | none | Hostile-input test through the server entry point; golden untouched | 2 | Yes |
| T-249 `add_tool` guard on an in-process created server | build | See A5 | SR-05, SR-19 | none | Test registers a tool after construction and expects refusal or the surface check to fail | 2 | Yes; Security to say whether a guard or a startup assertion |
| T-250 HA task types: doc line plus live-check request | build (docs) + request | See A6 | none | none | Docs check; the live check is Security's live agent's | 2 | Docs yes; live part waits on Security |
| T-244 Close the TOOLS.md behaviour notes | build (docs, verification) | See A7 | none | none | grep the three statements; no code | 1 | Yes |
| T-251 Clone: DESIGN SKETCH and Security pre-review gate | design-only | See A8 | SR-12, SR-18, new-VMID target kind, storage allowlist | lifecycle (proposed) | None; no code | 3 | Yes |
| T-252 Create-backup: DESIGN SKETCH and Security pre-review gate | design-only | See A9 | SR-17, SR-30, `allowed_storages`, `backup_tools` | lifecycle (proposed) | None; no code | 3 | Yes |

Committed total: 21 points (build and docs 12, design-only 9).

## Acceptance criteria

**A1, T-245 (Security P2).** The check runs at start, server side, in the same place the other config file checks run.
- A `ca_bundle` that is a regular file owned by the server's user and not writable by group or others starts normally.
- A file owned by another user, or with group or world write bits, is refused at start with a plain message that names the path and the rule and contains no file content. No fallback to system trust.
- `doctor` reports the same refusal text as the server (one rule, one wording).
- Symlink, FIFO and directory cases keep the existing refusals; a test pins each.
- Docs: CONFIGURATION.md states the owner and mode rule; CHANGELOG line under Security-relevant, generic wording.
- Mutant: removing the owner check, and separately the mode check, each fails a named test.
- Dependency: Security confirms the exact rule first (comment on the story, no code before).

**A2, T-246 (design only).** A note under docs/security/reviews/ (neutral file name) that:
- Lists each short text field in default mode (not under the untrusted-text option) that another party can set and the server returns, by tool.
- Per field: leave as is, truncate, or wrap in the untrusted-text marker; with the reason, and the effect on each golden (which files change and how).
- Says what stays a breaking change versus not under docs/VERSIONING.md.
- Ends with a sign-off line from Security. No golden is edited in this story; the follow-up build story is written only after sign-off (T-256, unscheduled placeholder).
- No finding detail or attack text in the note.

**A3, T-247.** The argument-canary rule in the leakage test is tightened so that (a) a canary is checked against whole values, not only substrings of one field, (b) each tool's canary must reach the request builder (a test asserts the canary was sent, so a tool that drops an argument cannot pass), and (c) a mutant that echoes an argument into output fails. `make check PYTEST_WORKERS=4; echo rc=$?` shows rc=0. Test names neutral.

**A4, T-248.** Calling a tool name that is not registered returns the same error envelope as other refusals (stable code, no echo of the raw name beyond a length-capped, escaped form, no stack trace, no list of registered tools). The audit record is written the same way as for other refusals. A test covers empty, very long, control-character and near-miss names. No golden changes; if one does, stop and ask Security.

**A5, T-249.** On a server object created in process, registering a tool through `add_tool` after the surface is built is refused or detected (Security picks which). A test shows a late tool cannot be listed or called in any tier, and a mutant that removes the guard fails. No change to the public tool surface; `tools/list` golden unchanged.

**A6, T-250.** (a) TOOLS.md lists the HA task types the server can show, in generic wording, marked "confirmed on a live node" only after the live check. (b) A written request goes to Security's live agent (via the manager) naming the task types to check on PVE 8 and PVE 9 lab nodes; the answer is recorded without addresses or ids. Until the answer, the docs say "expected".

**A7, T-244 (verification).** Verified today against docs/TOOLS.md: the `wait=false` meaning (ok = accepted, not the result; read the task) and the no-OS-agent reboot note (pending reboot, later stop) are present for the lifecycle tools, and the `wait` result description is present; CHANGELOG records it under Unreleased. AC: re-grep the three statements; update the backlog row to Done (docs only); confirm the PVE 9 snapshot-fails-as-task sentence is or is not in TOOLS.md and either add one generic line or record that the row's part (2) was accepted without it. No code, no Security re-check.

**A8, T-251 clone sketch.** A design note (no code) that states: tool name, arguments, the new-VMID target kind and how policy checks it, storage allowlist use, tier and role (the optional provisioning role), privilege list, what the response and audit record show, failure and partial-state cases (a half-made clone), confirmation (if any), and the open questions for Security. Gate: Security pre-review in writing before any code story exists. Restore is explicitly out of scope and stays a separate decision.

**A9, T-252 create-backup sketch.** Same shape for a snapshot-mode backup: arguments, storage allowlist, compress and mode fixed or bounded, interaction with `backup_tools`, privileges, task and wait behaviour, audit, what is refused. Same Security pre-review gate; no code; restore out.

## Unscheduled (queued ideas, not in Sprint 4)

| Story | Type | Idea | Pts |
|-------|------|------|-----|
| T-253 Check-only mode for `init` and `token import` | build | A flag that runs every check and validation and writes nothing, exits with the same status codes; AC: no file or directory created, same refusal texts, a test that the file system is untouched | 3 |
| T-254 Stricter test for the terminal check mutant | build (test-only) | Make the test fail on a mutant of the terminal check; AC: named mutant fails, mutation proof in the commit | 2 |
| T-255 Attestation and PEP 740 check on published files | ops | Someone with `gh` 2.49 or newer verifies the published 1.0.0 and 1.1.0 files; AC: result recorded, no secrets | 1 |
| T-256 Build story for T-246 outcome | build | Written only after Security signs the design note; goldens change only with Security | tbd |
| T-257 / T-258 Clone and create-backup build | build | Written only after T-251 / T-252 pass Security pre-review | tbd |

Split or rejected: restore stays out of Sprint 4 (separate decision, D3b). No code for T-246, T-251, T-252.
Questions for PO / Security: (1) T-245 exact owner and mode rule. (2) T-249 guard versus startup assertion. (3) T-250 live check on PVE 8 and 9. (4) Dev pairing: T-245, T-247, T-248, T-249 touch different files and can run in parallel; T-246/T-251/T-252 are writing work for one developer or the Security team.
