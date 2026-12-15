# Sprint 5 security review: live-check fixes, branch s5-live-fixes

Scope: six developer commits (d1da782, e850fca, 6e627c4, 6fa69a4, 73e6dcd, 7fae93b) on top of sprint-5 (c47b747), read line by line against the Sprint 5 security rulings on the live-lab results (sections 1, 2 and 4). Review branch: qsec/s5-live-fixes-review (private, not pushed). Wording is generic on purpose.

## Gate
`make check PYTEST_WORKERS=4; echo rc=$?` on the review head: **rc=0** (14708 passed, 66 skipped; lint, mypy and the security scan clean). The run was moved to the background by the shell after 180 seconds and was waited for to its end.

## Verdict
PASS. No High, Medium or Low finding that blocks the merge. Four Info items and two small documentation SHOULDs below. No change to code is required.

## 1. BUG 1, the probe (backup and clone): accepted
- One `GET` of the node status for the node of the call (`node_audit_visible`), no parameter, sent on every call, before the task-list read and before any `POST`. No cache, no module state.
- The 403 case is decided by status only: the client maps 403 to `PermissionDenied` before any text is read (the 403 reason is read only to pick the fixed SDN hint, and that is the same class). `PermissionDenied` is raised nowhere else in the code. Hostile reason text on a 403 cannot change the result.
- Outcomes: success with an object body is True; 403 is False; every other failure (401, 5xx, 595, timeout, null, string or list body) is None. Backup: False refuses with `BackupCheckBlind` before the task list is read, so a blind token is refused even when the list read would fail; None or an unreadable list gives the one existing warning, once. Only True lets "no backup running" stand. Clone: the same helper, warning only, inserted first, once, and the task list is still read (a blind token still sees its own running clone).
- The refusal text is fixed: no node name, no Proxmox text, no path. The audit line holds the code only. The mutation slot is released (a second call after the node turns sighted goes ahead; tested).
- Mutants run by me on the code, with the developer's tests plus the error and node-audit tests: probe skipped (backup, clone), 403 as a warning, 403 as success, every failure as blind, any 2xx body accepted, probe sent to another node, probe result cached per node, probe after the task list, no warning on a failed probe (backup), no warning on a blind probe (clone). All 11 killed.

## 2. Privilege check: accepted, and ruling on the developer's note 6
- `BACKUP_NODE_AUDIT_MISSING`: WARN, fixed text with no path or ID, raised only inside the `backup_tools` branch, tier not `read`, and only when no `/nodes/<name>` path holds `Sys.Audit` (`/nodes` and `/` do not count). `pve_create_backup` is in the D-19 `Sys.Audit` list and the switch filter keeps it out when the switch is off. The doctor test that tied the tool to its own exemption is tightened (`mutating - listed` is now only `pve_stop_task`).
- Ruling on note 6 (Sys.Audit at `/` still gets the warning): **accept, do not suppress.** The token is already refused (or warned, with the override) for that grant, the warning is advisory and the call-time probe is the authority either way, so a spurious line cannot weaken anything. Suppression would rest on how Proxmox expands a propagated grant onto node paths, which cannot be verified without a live node, and it would add a second rule to one fixed-text finding. The test pins the current behaviour. The check is also not per node (a grant on one node passes it while a call for another node is refused at call time): documented behaviour of a start-up check, Info.

## 3. BUG 2, the taken number: accepted
- The match is `UpstreamError`, `http_status == 500` exactly, the literal phrase `already exists` in the sanitized reason (`_reason` only; the body `errors` object cannot set that key, the client drops it), and the caller's own `new_vmid` as a whole ASCII number (`(?<![0-9])N(?![0-9])`, N from the validated integer).
- Cases run by me against the real function: 1001 for 100 no; 100 for 1001 no; `0100` for 100 no; number inside a word (`x100y`, `vm-100-disk-0`) yes (harmless, see Info); 20 digit and 999999999 as expected; 501, 599, no status no; `ALREADY EXISTS` no; a different number no; Arabic-Indic digits no. Two harmless oddities, both caused by the existing sanitizer or by Proxmox text only: a zero-width space inside the phrase is stripped first (so it matches), and a non-ASCII digit next to the number does not count as a digit (so it matches). Neither can widen what the model sees.
- Container form: not recorded by the lab. Using the VM form for containers is **safe and fail-closed**: the rule reads no label, only the phrase and the number, and the refusal happens before anything is created (the mapped error is a synchronous 500 from the start of the call). A container wording that lacks the phrase or the number falls back to today's `upstream_error` with outcome unknown (the pre-fix behaviour), so nothing gets looser. The lab should record the container wording before the tag (SHOULD, docs and test only).
- Envelopes compared byte for byte (tool result JSON and the text content, correlation ID removed) for a hidden existing guest, a visible existing guest, a number outside the allowlist and a number equal to the source: identical. `NewNumberTaken` has the code `target_not_allowed` and the fixed text of every other refusal; the payload has exactly four keys (also with the untrusted-text opt-in on); `mark_outcome_unknown` is a no-op; it is raised `from None`.
- Mutants run by me on this: status check dropped, status >= 500, phrase dropped, number dropped, substring number, lookahead only, case-blind phrase, chained `from exc`. All killed (together with the earlier 11: 19 of 19).

## 4. The developer's deviations
- `BackupCheckBlind` text of 197 characters ("web interface" for "Proxmox web interface", cap 200): **approved as written.** The setup guide and TOOLS.md already say "web interface" alone in the same context. (Optional wording that keeps the full name at 198 characters: "Grant it Sys.Audit on the node ... Proxmox web interface"; not required.)
- Extra `test_errors` row for `NewNumberTaken`: accepted (the table needs a row per class; the code is shared, and the new test pins equality with the plain refusal).
- `REASON_KEY` public: safe. A constant name only; the sanitized value was already exposed through `upstream_errors`; nothing new leaves the client.
- Fake PVE changes: additive (`blind_nodes`, empty by default; a 403 on the node status and an own-tasks-only task list on a blind node). The clone refusal text of the fake now follows the recorded live form; other tests still pass.
- Three existing tests edited: the pinned request order of the one-config-read clone test now lists the probe (still an exact ordered list ending in the POST); the two untrusted-output scenarios gained the status path among the guard reads that keep the fake's answer (a path added to an allow-list of reads, no check removed; the probe body is only tested for being an object and never reaches the model); the D-19 test is stricter. None weakened. "No request that changes anything" is still proved by the new tests (`posts == []`, zero POST on the blind refusal, and the ordered list `GET status < GET tasks < POST`).

## 5. Info 4, `ms-cert`: accepted
Pattern is exactly `2011|2023|2023w|2023k` (full match like the other keys). Tests: each value, `2023K`, `2024`, `2023k;x`, empty, `2023 k`, `2011w`, `20111`, `x2011`, `2023kk`, a repeated key (line becomes unrecognised), and not a container option. TOOLS.md and CHANGELOG name it.

## 6. Goldens: unchanged
sha256 of all 8 `tests/security/*.golden.json` and both `tests/fixtures/*.json` equal origin/sprint-5. A fresh regeneration with `PROXMOX_MCP_UPDATE_GOLDEN=1` (the golden tests fail by design when they write) left `git status` clean. No tool description was edited.

## 7. Docs against code
TOOLS.md, CHANGELOG and TRACEABILITY lines match the code and the rulings; wording is neutral, no flaw detail. Two small SHOULDs:
- docs/TOOLS.md, backup check 4 (around line 1000): it says the call goes ahead with `busy_check_unavailable` when the running-task list cannot be read; it should also say "or the node status read fails", since that is the second trigger.
- CHANGELOG, Known limits: the ruling's one-line "fixed during live testing" entry for the busy check is not present (the Known-limits bullet is). TRACEABILITY T-258 and T-257 still say "Live: pending".

Not in this diff and still open on the release path (rulings 7, items 3, 4 and 5): docs/PROXMOX_SETUP.md sections 13 and 14 (the grants are in addition to the tier roles and `MCPNodeAudit`, with the ACL line), the CHANGELOG "Tested on" rewrite, the guest agent wording, the `[unrecognised]` space sentence, and the live re-check of the two probe facts on both versions.

## Info items
1. Audit and confirmation: for the taken-number case the call has reached the confirmation question and the POST, so its audit lines carry the attempt record and `http_status` 500, where the pre-check refusals carry neither. Operator side only, truthful, no Proxmox text. The model-visible envelope is identical. The human is asked to confirm before the refusal; the question holds no new information. The extra request and the success of a free number are the residuals the ruling already accepted.
2. `raise ... from None` keeps `__context__` set (suppressed in display); the stderr log field `cause_type` can therefore read `UpstreamError`. A type name only.
3. A whole-number match in a storage-volume wording (`vm-100-disk-0 already exists`) would also map; the result is a harmless "not available".
4. Sys.Audit at `/` still gets the new warning (ruling above).

## Required developer changes
None for the merge. SHOULD: the one TOOLS.md clause and the CHANGELOG line above, before the release PR.

## Done / Next / Blockers
Done: line-by-line review, 19 mutants (all killed), envelope comparison, 19 match cases, golden hashes and regeneration, make check rc=0. Next: docs story (setup guide 13 and 14, Tested-on rewrite), lab recording of the container wording and the live re-check of the probe. Blockers: none.
