# Sprint 5 security review: T-258 (pve_create_backup), branch s5-t258

Scope: eight developer commits on top of sprint-5, read line by line against the Sprint 5 lab rulings (section 3 MUSTs, section 8 tests BK-01 to BK-19), the T-252 sketch with its pre-review, and the T-165 review. Review branch: qsec/s5-t258-review (private, not pushed). Wording is generic on purpose.

## Gate
`make check PYTEST_WORKERS=4; echo rc=$?` on the review head with the approved goldens: see the rc line at the end of this file.

## Verdict
PASS with required changes. No High or Medium finding. Required changes are documentation only (three small items). Two SHOULD items go to the backlog.

## Denylist exemption (probed first)
- Old and new pattern compared over about 15.7 million generated strings (segments, dot segments, empty segments, encoded slash text, upper case, trailing newline, carriage return, look-alike slash, extra tails, with and without a leading slash). The only string whose answer changes is the exact template `/nodes/{node}/vzdump`. Every other `vzdump` or `backup` path stays refused for every method, including the trailing slash, `defaults`, `extractconfig`, any sub-path, other node templates, double slash, the cluster backup paths and the bare backup rule.
- The second pattern refuses GET, PUT and DELETE on the exact template. Net effect: one template, one method.
- Case: the patterns are case sensitive (as before); a template is a registry literal and Proxmox paths are case sensitive, so an upper-case template would be a different (unknown) path, not a bypass. A trailing newline counts as a near miss (refused).
- The registry golden invariant test names the entry, template, method, tier, parameters and pins in the test file, so a regenerated golden cannot widen it.

## Rulings on the developer's three deviations
1. New tier-table group `backup_switch_lifecycle` and new golden `mcp_surface_backup_lifecycle`: accepted. The tool exists only with the switch, so it cannot sit in the plain lifecycle list; the existing read-tier backup surface correctly stays unchanged (the tool is absent at read tier). The lab ruling text "one name under lifecycle" and "one tool in the backup surface" is read as this.
2. Registry-invariant exemption: accepted. It is exact (name, template, method, tier, parameter set, pins), lives in the test, and the vzdump segment is exempt only for that entry.
3. Denylist regex: accepted (above).
Also accepted: a read-tier call answers `unknown_tool` (the tool is not registered there, as for every tool above the tier since T-248); the test also checks the tier check itself.

## Goldens
- Regenerated independently with the update switch; byte-identical to the developer's scratch set (sha256 of all five match the developer's list). The four existing tool-surface goldens are byte-identical to sprint-5 after regeneration; no other existing golden changed.
- Registry: one entry, POST, lifecycle, five parameters, pins `mode=snapshot`, `remove=0`, `compress=zstd`, privilege text as ruled. Tier table: one new group with the one name. Surface: the lifecycle golden plus this tool and the existing list tool, hints all false (read-only, destructive, idempotent, open-world), closed argument list (node, vmid, storage, wait, timeout_s), description carries every sentence the ruling lists. Output models: one new model and the fixed warning enum with the single value. Pool treatment: one row, guest target with re-check (same class as snapshot create).
- Approved and committed on the review branch only, in the order registry, tier table, surface, output models, pool treatment.

## Probed and held
- Body: exactly five keys, nothing in the query; list, `all`, pool, script, dump directory, bandwidth and the rest never reach the wire (wire test for one QEMU and one LXC guest, VMID matrix, 33 keys by 4 values).
- Target check binds the guest: node, pool, lock, allowlists; a guest on another node or outside the pools is refused with no POST; a guest that leaves the pool while the call waits at the guard is refused by the standard re-check.
- Storage: listed, on the node, one row, active exactly, content token exact (`backups`, `xbackup` refused), missing or unparsable content refused, size fields required and sane, strict below 5 percent refused, boundary allowed, read failure refuses.
- Cap: refuse at N, allow at N-1, other guests and storages not counted, failed or malformed read refuses.
- Busy check: lock refuses first (also when the task list is unreadable); any running backup of any guest or user, including an empty task ID, refuses; the single fail-open path is an unreadable task list (error, null body, non-list, or a non-object row with no running backup seen), and it carries the one fixed warning. No other fail-open path was found: every other read failure or unexpected shape refuses.
- Stop tool: the three types get the fixed text by exact match; other types keep the generic refusal.
- Audit and redaction: storage, node, VMID and task ID recorded; canary through storage rows and error text absent from output and audit.
- Mutants run by the reviewer (all turned a test red): method wildcard on the exemption, task-list failure treated as none running, lock ignored, content match by substring, 5 percent boundary, non-list body treated as none running, cap comparison off by one, compress pin changed, one stop type dropped.
- Doctor D-22 and start-up warnings: counts only, no names, silent with the switch off; privilege text change only (no table change).

## Findings
- F-1 (Low, docs, required): the cap counts only backups of the standard file-name form (same rows as the listing). Backups on a Proxmox Backup Server storage and non-standard names are not counted, so the cap is silently inactive there. `docs/TOOLS.md` and `docs/CONFIGURATION.md` say "counted as pve_list_backups counts them" without that consequence. Add one sentence. (Security-owned requirement text already carries it; see below.)
- F-2 (Low, SHOULD): between the policy re-check and the request the tool does three more reads (storage list, backup count, running tasks). A guest moved out of its pool in that short window is not re-checked. Cheap fix: renew the guest snapshot and require the guest again just before the request. Not blocking; backlog.
- F-3 (Info, docs, required): `CHANGELOG.md` now has two `### Security-relevant` headings under Unreleased. Merge the new entry into the existing one. Also the line "Security regenerates them" is process wording in a public file; say only which goldens change.
- F-4 (Info): two concurrent calls for different guests on one node can both pass the busy check and Proxmox queues the second. This is the best-effort behaviour the ruling accepts and the docs state; a per-node lock would close the same-instance case (backlog candidate).
- F-5 (Info): a backup task with an empty task ID (list or all-guests job) is refused by the guest-required rule before the type text, so the fixed stop text is not shown for it. Zero requests either way.
- F-6 (Info, for T-257): the mixed-content warning text differs from the lab ruling's wording (it names the backup privilege instead of both switches) because the clone switch does not exist yet; T-257 must extend it for `clone_tools`.

## Security-owned doc edit on the review branch
`docs/security/SECURITY_REQUIREMENTS.md`: the line that said the backup tools "will list nothing" now says "list and start nothing"; one sentence added to the listing residual that the per-guest cap does not count PBS-storage backups or non-standard names. Separate commit on the review branch.

## Classification
Minor (a new tool at an existing tier, a new optional file-only key, no new privilege requirement beyond the optional backup pair). The Security-relevant entry exists and lists the golden changes; fix F-3.

## Required developer changes
1. F-1 sentence in the tool docs and the configuration docs.
2. F-3 CHANGELOG heading merge and wording.
3. Take the review branch goldens and the doc commit (or re-regenerate); do not commit goldens yourself.

## Gate result
`make check PYTEST_WORKERS=4; echo rc=$?` on the review head (approved goldens and the doc edit in place): rc=0 (13591 passed, 66 skipped).
