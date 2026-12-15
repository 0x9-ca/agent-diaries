# T-252 Create-backup: design sketch (no code)

Status: sketch for Security pre-review. Not a story to build. Restore is out of scope.
Inputs read: docs/security/reviews/T-165.md (sections 2.1, 2.3, 3, 4, 6, 7), SECURITY_REQUIREMENTS.md
(SR-12, SR-17, SR-18, SR-30, SR-35, SR-37, SR-41), src/proxmox_mcp/{endpoints,policy,privcheck,guards,audit,config}.py,
src/proxmox_mcp/tools/{snapshots,storage}.py. "unverified: needs upstream source or lab check" marks
Proxmox behaviour nobody has read or run (RA-07). Nothing was run against a node.

## 1. Tier, switch, name

- Tool `pve_create_backup`, tier `lifecycle` (T-165 4.3: changes no guest state, like a snapshot;
  uses storage and the guest's backup lock). `requires_switch="backup_tools"` (exists today; with it
  off the tool is absent and `VM.Backup`/`Datastore.AllocateSpace` are refused by SR-37).
- Same switch as `pve_list_backups`: one operator decision covers listing and creating. Alternative
  of a second switch is Q1.
- `backup_tools` already requires a non-empty `allowed_storages` at config load; no change.
- One tool for QEMU and LXC (vzdump covers both). No `guest_type` argument is needed by the
  endpoint; the server does not need to know the type (unverified: needs upstream source or lab
  check whether snapshot mode behaves the same for both on every storage type).

## 2. Parameters and validation

| Argument | Type | Rule |
|---|---|---|
| `node` | NodeName | target kind `node`; `allowed_nodes` |
| `vmid` | VMID | exactly one guest; target kind `vmid`; never `all`, pool, list (SR-18) |
| `storage` | StorageId | required; in `allowed_storages`; must be a backup-capable storage (content type `backup`), checked with the existing storage-content read (see 4) |
| `wait`, `timeout_s` | as snapshots | SR-30 caps |

Pinned by the registry: `mode=snapshot`, `remove=0` (do not prune by retention), `compress` fixed to
one value. Which value (`zstd` versus none) and whether `zstd` is available on both PVE 8 and 9 for
both guest types is unverified: needs upstream source or lab check (Q2). Not parameters at all:
`all`, `exclude`, `pool`, `dumpdir`, `tmpdir`, `script`, `job-id`, `prune-backups`, `notes-template`,
`protected`, `bwlimit`, `performance`, `ionice`, `mailto`, `mailnotification`, `notification-*`,
`stdexcludes`, `zstd` threads, `pigz`, `lockwait`, `stopwait`, `quiet`, `fleecing`, `pbs-change-detection-mode`.
Several of these need `Sys.Modify` or `Datastore.Allocate` or are `root@pam`-only per T-165 2.1; the
registry never lists them regardless.

Fixed `mode=snapshot` means no stop of the guest and no suspend. In Proxmox, snapshot mode on a
guest whose storage cannot snapshot may fall back or fail, and for QEMU may use the guest agent
freeze. unverified: needs upstream source or lab check (what is sent to the guest agent, and
whether any guest-agent call is made by vzdump on this path; SR-19 bans exec and file access by the
server, but this would be Proxmox's own call).

## 3. Endpoint

- `POST /nodes/{node}/vzdump`, tier `lifecycle`, privilege text `VM.Backup + Datastore.AllocateSpace`;
  params `vmid`, `storage`; pinned `mode=snapshot`, `remove=0`, `compress=<fixed>`.
- The denylist has `/(?:vzdump|backup)(?:/|$)` for every method. It gets an exact-template
  exemption for POST on this one template (same technique as the suspend/resume exemption, C-1);
  `GET .../vzdump/defaults`, `extractconfig`, and every near miss stay refused. Security owns the
  edit. unverified: needs upstream source or lab check whether this path accepts `vmid` as an
  integer, and whether a `vmid` list string could slip through (the registry `vmid` rule is a
  single integer).
- The path has no `{vmid}`: the VMID is a body key, so `{vmid}` is not in the template and the guest
  allowlist is enforced by the policy target (`vmid` kind), not by the path. The tests must show
  that the target check is what binds the VMID.
- No new read endpoint. Free-space check uses the existing storage read; the backup list for the
  per-guest cap uses the `pve_list_backups` read (content `backup`, filtered by vmid).

## 4. Allowlist checks (before any request, SR-12, SR-41)

1. `node` in `allowed_nodes`.
2. `vmid` in `allowed_vmids`; with `allowed_pools`, the guest is in a listed pool, fail closed,
   re-checked with a new snapshot after the guard and before the request (P-10).
3. `storage` in `allowed_storages` (mandatory list). Content type of the storage must include
   `backup` and the storage must be on the node, read from `STORAGE_LIST` (the tool refuses
   otherwise; unverified: needs upstream source or lab check what Proxmox itself says).
4. Per-guest cap (T-165 section 6, retention as a target): refuse when the guest already has N
   backups on that storage (setting, default conservative; needs the list read to be allowed for the
   token, which `backup_tools` already grants). Setting name and default are Q3. The count can race
   with a second server instance: stated as best effort.
5. Free space margin on the storage before the call (Q4).

## 5. Privileges and role split

- `VM.Backup` on the guest or pool (role `MCPGuestBackup`) and `Datastore.AllocateSpace` on each
  `allowed_storages` entry (role `MCPBackupStorage`). Both already allowed by SR-37 with
  `backup_tools` on (privcheck `BACKUP_PRIVILEGES`). No new privilege, no new role, so no privcheck
  table change; the warning list for "switch on but privilege missing" already exists.
- Not granted and not needed: `Datastore.Allocate`, `Sys.Modify`, `Sys.Audit` on guest paths.
  Pinning `remove=0` and omitting `prune-backups` should keep the call within the pair (T-165 2.1).
  Whether `remove=0` alone is enough, and whether a storage's own retention setting will prune on
  completion for this token: unverified: needs upstream source or lab check (T-165 2.3).
- Proxmox residual (T-165 2.2): the same pair lets a direct API user delete backups and fill the
  storage. State it where T-165 asks (setup guide, SECURITY.md, startup summary, doctor). Already
  present for listing; this tool adds the "creates backups" half.

## 6. Wait and locking

- `start_task` then `tracker.follow(wait, timeout_s)`. Default 60 s, cap 300 s: a real backup of a
  disk of any size passes this, so the normal result is a UPID plus current status. Document that
  `wait=true` is for small guests only; `pve_get_task_status` / `pve_wait_for_task` follow it.
- Server lock: `MutationGuard` key `vmid=<n>`. The lock covers the tool call only, not the task
  (guards.py); a backup running for an hour holds no server lock after the call returns. A second
  `pve_create_backup` on the same guest is therefore not refused by the server while the first still
  runs; Proxmox's own backup lock on the guest (unverified: needs upstream source or lab check which
  concurrent actions it blocks, and whether a second vzdump queues or fails) is the only guard. Q5:
  does Security want a per-guest "running backup task" check through the task list (existing
  `TASK_LIST` read, task type `vzdump`) before starting? Costs one read; closes the double-start.
- Rate limit counts as one mutation (SR-17). A backup storm is bounded by the rate limit and the
  cap in 4.4.
- Stop: `pve_stop_task` (SR-42) applies if the task is a guest-typed UPID; UPID type for vzdump is
  `vzdump` and may not parse as a guest type (unverified: needs upstream source or lab check; if not,
  a running backup cannot be stopped through this server, say so).

## 7. Response

`{ ok, node, vmid, storage, upid, status?, audit_degraded? }`. Only validated values and the UPID.
No volume ID or backup file name in the response (the volume is read through `pve_list_backups`
under its strict pattern if the operator wants it). Tool text says: the backup is not a retention
decision, nothing is pruned, and the guest is not stopped.

## 8. Confirmation

Lifecycle tier: no confirmation, like snapshot create. Reasoning: it changes no guest state and
deletes nothing (`remove=0` pinned). Counter-view: it uses storage and a privileged pair; Security may
want a confirm echo (Q6). If so, the form is `backup VMID on NODE to STORAGE` in `target_guard`.

## 9. Audit fields

Existing: tool, tier, target (`node/vmid`), correlation id, outcome, UPID bound after `start_task`,
http status, duration. Additions: `args` includes `storage` (validated identifier). The record never
contains the volume name, notes or any Proxmox text.

## 10. Failure modes

| Case | Result |
|---|---|
| Allowlist (node, vmid, pool, storage) fails | `target_not_allowed`, zero requests |
| Storage has no `backup` content or is not on the node | refused before the call |
| Cap or free-space check fails | refused before the call, plain message |
| Missing privilege | `permission_denied` through the error path (SR-22) |
| Task fails (storage full, guest locked, snapshot not possible) | status `failed` with UPID; server does nothing more. A partial or failed backup file may remain; unverified: needs upstream source or lab check whether vzdump deletes it, and what a `.tmp` leftover looks like. The server cannot delete it (no endpoint) |
| `wait` times out | current status plus UPID; backup continues |
| Double start (see 6) | depends on Q5 |
| Guest outside scope | answered as out of scope, no existence leak |
| Rate limit or slot | `rate_limited` / `denied` |

## 11. Expected golden diffs (describe only; Security owns the goldens)

- `tests/security/registry.golden.json`: one new entry, POST, tier `lifecycle`, params `vmid`,
  `storage`, pinned `mode`, `remove`, `compress`.
- `tests/fixtures/tier_tools.json`: one name under `lifecycle`.
- `tests/security/mcp_surface_backup.golden.json`: one new tool (`read_only_hint` false,
  `destructive_hint` false, idempotent false). The other surface goldens (read, lifecycle without the
  switch, destructive) unchanged.
- `tests/security/output_models.golden.json`: one new output model.
- Denylist test: `vzdump` exact exemption, near misses refused. `pool_treatment.json`: one row.
- With `backup_tools` off: no existing golden changes.

## 12. Test plan (failing test first; each security test with a mutation proof)

- Registry: golden; pinned values cannot be overridden or replaced; `all`, `exclude`, `pool`,
  `dumpdir`, `script`, `prune-backups` etc. refused as unknown keys; mutants: drop each pin, widen the
  exemption.
- Policy: absent with switch off; vmid outside `allowed_vmids`; guest outside pool; changed pool
  during the call; storage not listed; storage lacking backup content; cap reached; space margin;
  mutants per check; proof that the VMID check is the control (path has no `{vmid}`).
- Locking and rate limit: concurrent second call refused during the call; with the Q5 check, refused
  while a `vzdump` task for the guest runs.
- privcheck: no change; add one test that the existing warning appears when `backup_tools` is on and
  the pair is missing, to guard the premise of section 5.
- Task: success, failure, timeout against FakePVE; response has no volume name.
- Audit: `storage` and UPID present; canary text in Proxmox error absent from audit and output.
- Live check on PVE 8 and 9 (lab): resolves every "unverified" above, including that no pruning
  happens, what a failed backup leaves, and the guest-agent point in 2. Security signs after.

## 13. Open questions for Security

- Q1 One switch (`backup_tools`) for list and create, or a separate create switch?
- Q2 Which fixed `compress` value, and is a fixed value acceptable across both PVE versions?
- Q3 Per-guest backup cap: setting name, default, and whether it is mandatory.
- Q4 Free-space margin: server setting, or leave to Proxmox?
- Q5 Refuse a second start while a backup task for the guest runs (extra read), or rely on Proxmox?
- Q6 Confirmation at lifecycle tier: none, or a confirm echo given the privileged pair?
- Q7 Exact-template exemption in the denylist for `POST /nodes/{node}/vzdump`: agreed?
- Q8 Is the guest-agent freeze Proxmox may do in snapshot mode acceptable under SR-19 (no server
  call, but a side effect on the guest)? Needs the lab result first.
- Q9 If a backup cannot be stopped through `pve_stop_task`, is that acceptable?

Restore is not covered.

Security pre-review (mgr-qsec):
 Verdict: **may proceed to a story**, conditions marked MUST. Date 2026-12-15.
 Answers to the open questions:
 - Q1 Switch: one switch, `backup_tools`, for list and create. Creating needs no privilege beyond the pair the
   listing already requires, so a second switch adds no boundary. Tier `lifecycle` accepted.
 - Q2 `compress`: pin `zstd` if the live check shows it accepted on PVE 8 and 9 for both guest types (PBS
   storages ignore it); otherwise the lab names the fallback and Security signs the value. A pinned value matters
   because the default would come from node-level settings an administrator controls.
 - Q3 Per-guest cap: mandatory, always enforced, setting `backup_max_per_guest`, default 5, accepted range 1 to
   50 (startup refusal outside it). Count the guest's backups on that storage through the `pve_list_backups`
   read; refuse when the list read fails (fail closed). Best effort across instances; say so.
 - Q4 Free space: fixed tested rule, no setting: refuse when free space is under 5 percent reserve of the
   storage; refuse when the status has no size fields. Backup size cannot be known, so no size estimate.
 - Q5 Double start: yes. MUST: refuse when the guest row in the resources snapshot already read shows a non-empty
   `lock`, or the task list shows a running `vzdump` task for that VMID (one extra read). The guard is best
   effort (another instance, a scheduled job); Proxmox's lock stays the real control. Mutants: skip each check.
 - Q6 Confirmation: none, as for snapshots. It deletes nothing (`remove=0`), is bounded by the cap, the space
   rule and the mutation rate limit, and is fully audited. Revisit only if the live check shows pruning happens.
 - Q7 Denylist exemption: agreed on the same terms as clone Q9: resolved template, anchored, POST only, near
   misses refused, including `vzdump/defaults`, `vzdump/extractconfig`, the cluster backup job paths and the
   bare `/backup` rule, which stay denied.
 - Q8 Guest-agent freeze: acceptable. It is Proxmox's own step in any snapshot-mode backup, not a server call, so
   SR-19 is not engaged. MUST: the tool text and the guide say that a backup may freeze guest file systems
   briefly; the lab records what vzdump sends. If it turns out to run guest commands beyond freeze and thaw,
   the question comes back.
 - Q9 No stop: acceptable, stated in the tool text and the guide. Do not widen `pve_stop_task` for this story.
 Additional MUSTs:
 - `vmid` is built from a validated single integer; the registry rule refuses a string, list, `all` or empty
   value; the test shows the allowlist target check, not the path, binds the VMID; mutant: allow a comma list.
 - The target check also verifies that the guest in the snapshot is on the given `node`.
 - Pins (`mode`, `remove`, `compress`) win over caller values; unknown keys refused; every non-parameter in
   section 2 is absent from the registry. Mutant per pin.
 - Content-type check as in clone Q2: the storage must offer the backup type.
 - Setup guide and `SECURITY.md` carry the T-165 2.2 residual text; the lab confirms `remove=0` leaves the
   storage's own retention alone for this token (T-165 2.3), and that a failed backup's leftovers are named.
 Findings: no High or Medium; conditions only.
