# T-251 Clone: design sketch (no code)

Status: sketch for Security pre-review. Not a story to build. Restore is out of scope.
Inputs read: docs/security/reviews/T-165.md (sections 2.1, 3, 4, 6), SECURITY_REQUIREMENTS.md
(SR-12, SR-17, SR-18, SR-30, SR-35, SR-37, SR-41), src/proxmox_mcp/{endpoints,policy,privcheck,guards,confirm,audit,config}.py.
Convention: "unverified: needs upstream source or lab check" marks Proxmox behaviour nobody has
read or run (RA-07). Nothing below was run against a node.

## 1. Where this differs from the backlog wording

- Refinement (A8) and the backlog list clone as `lifecycle (proposed)`. T-165 section 4.3 places
  clone at `destructive`: Proxmox needs `VM.Allocate` on the new guest or pool, and only the
  destructive role (SR-35) holds `VM.Allocate`. A lifecycle-tier token could not run it, and
  asking for `VM.Allocate` on the lifecycle role would break the tier split. This sketch follows
  T-165: `destructive`. PO must accept the change of tier (open question Q1).
- T-165 names a second switch `clone_tools`. Today only `backup_tools` exists in
  `SWITCH_NAMES` and in `Settings`. This sketch assumes `clone_tools`, same shape (file-only,
  boolean, default false, needs non-empty `allowed_storages`). Alternative: reuse
  `backup_tools` for both (Q2).

## 2. Tier, switch, names

- Tools: `pve_clone_vm` (QEMU) and `pve_clone_container` (LXC), as T-165 4.3. Two tools, not a
  `guest_type` argument, so each endpoint and each privilege path is one registry entry and one
  golden line.
- Tier `destructive`; `requires_switch="clone_tools"`. With the switch off the tools are absent
  from `tools/list` (same mechanism as `pve_list_backups`), and `VM.Clone` is refused by SR-37.
- Also absent when neither `allowed_vmids` nor `allowed_pools` is set (T-165 4.2: no guest
  allowlist, no clone tools). Needs a registration condition in addition to `requires_switch`
  (new mechanism, Q3).

## 3. Parameters and validation

| Argument | Type | Rule |
|---|---|---|
| `node` | NodeName | target kind `node`; `allowed_nodes` |
| `vmid` | VMID (source) | target kind `vmid`; allowlists and pool as for every guest tool |
| `newid` | VMID (new guest) | required, never chosen by Proxmox; new target kind `new_vmid` (see 5) |
| `pool` | pool ID | required when `allowed_pools` is set; must be in the list; sent to Proxmox |
| `storage` | StorageId | required; in `allowed_storages` |
| `name` | guest name | optional; same regex as the existing create/config name rule; QEMU `name`, LXC `hostname` (hostname is withheld from config updates by D-04: so for LXC `name` is omitted and the clone keeps the Proxmox default, unverified: needs upstream source or lab check) |
| `wait`, `timeout_s` | as other lifecycle tools | task wait, SR-30 caps |
| `confirm` | echo | destructive tier, see 9 |

Pinned by the registry (absent from the tool, sent fixed): `full=1` (never a linked clone; T-165
section 6). Not parameters at all: `target` (no cross-node), `snapname`, `bwlimit`, `format`,
`description`, `snapshot source`, `target storage per disk`. Any other key is refused by the
registry param allowlist (SR-09). Whether `full=1` is accepted for every storage type and whether a
template source needs different handling is unverified: needs upstream source or lab check.

## 4. Endpoints (registry additions, golden diff by Security only)

- `POST /nodes/{node}/qemu/{vmid}/clone`, tier `destructive`, privilege text
  `VM.Clone + VM.Allocate (+ Datastore.AllocateSpace, SDN.Use)`; params `newid`, `pool`,
  `storage`, `name`, pinned `full=1`.
- `POST /nodes/{node}/lxc/{vmid}/clone`, same, params without `name` (see above).
- The path denylist `FORBIDDEN_PATH_PATTERNS` currently refuses `/clone` for every method.
  Following the precedent of the two suspend/resume templates (M6, C-1), the denylist gets an exact
  exemption for these two templates and POST only; every near miss stays refused. Security owns
  that edit and its test.
- Read-back after the task: existing reads only (`/cluster/resources`, config GET). No new read
  endpoint.

## 5. Allowlist checks (all before any request, SR-12, SR-41)

1. `node` in `allowed_nodes`.
2. Source `vmid`: in `allowed_vmids`; with `allowed_pools`, the source guest is in a listed pool
   (existing per-call snapshot; fail closed; out-of-scope answered like not found).
3. Target `newid`: in `allowed_vmids` when set (T-165 4.2). New target kind `new_vmid` in
   `TargetKind` (today only `node`, `vmid`), declared as exactly one scalar (SR-18). It is checked
   against `allowed_vmids` only. Pool membership of a not-yet-existing guest cannot be read, so the
   pool rule is carried by the `pool` argument (item 4) and the read-back (item 8).
4. `pool` argument in `allowed_pools`; required when the list is set. Proxmox side: `VM.Allocate`
   is granted on the pool path only, so a missing pool is refused by the ACL as well.
5. `storage` in `allowed_storages` (reuse `storage_allowed`); the list is mandatory and non-empty
   when `clone_tools` is on (startup refusal, as for `backup_tools`).
6. `newid` must not exist: read `/cluster/resources` in the same snapshot; if any row has that
   VMID the call is refused (cheaper and clearer than relying on Proxmox). A race between the check
   and the clone is closed by Proxmox itself refusing a duplicate VMID (unverified: needs upstream
   source or lab check that the refusal is atomic).
7. `newid != vmid`.
8. After the task: read the new guest back; if it is missing, not on the requested node/pool, or
   not in the pool, return an error result that carries the `newid` and the task ID (no cleanup;
   see 10).
9. Re-check pool membership of the source with a new snapshot after confirmation and before the
   request (SR-41 item 5, P-10), as the other destructive tools do.

## 6. Privileges and role split

- Token needs, on the paths of SR-35 and T-165 section 3: `VM.Clone` on the source (role
  `MCPGuestClone`, pool or `/vms/<id>`, never `/`, `/vms`, `/pool`); `VM.Allocate` on the target pool
  (role `MCPGuestDestructive`, already the destructive tier); `Datastore.AllocateSpace` on each
  `allowed_storages` entry (role `MCPBackupStorage`; same role as backups, so one grant serves both
  switches).
- `SDN.Use`: not granted (T-165). Whether a clone of a guest with a network device fails without it
  is unverified: needs upstream source or lab check. If it fails, clone works only for guests
  without one, or the question returns to Security (Q4).
- Does `VM.Allocate` also need `Pool.Allocate`, or `VM.Config.*` on the source? Unverified: needs
  upstream source or lab check (T-165 2.1 lists only the privileges in the permission text).
- SR-37 change (already drafted in T-165 section 5): with `clone_tools` on, `VM.Clone` accepted on
  pool and `/vms/<id>` paths, refused on `/`, `/vms`, `/pool`; `clone_tools` with off-list
  `VM.Clone` is refused; `clone_tools` without `allowed_storages` refuses to start. The privcheck
  tables need a `CLONE_PRIVILEGES` set beside `BACKUP_PRIVILEGES` and a new switch case.
- Residual in Proxmox (to be stated in SR-35/SECURITY.md): `VM.Clone` on a guest also lets a direct
  API user copy its disks and configuration to any storage they hold space on.

## 7. Wait and locking

- `start_task` then `tracker.follow(wait, timeout_s)`, as snapshots. SR-30 caps apply (default 60 s,
  hard cap 300 s). A full clone of a large disk will not finish in 300 s: `wait` returns the current
  status and the UPID; the guest keeps cloning. Document it. No server-side cancel beyond the
  existing `pve_stop_task` (task type for clone: unverified: needs upstream source or lab check
  whether `pve_stop_task` accepts it and what a stopped clone leaves behind).
- Lock: the `MutationGuard` key is `vmid=<n>` per `vmid`-kind target. The clone must lock both the
  source and the `newid` (a second guest operation on the new number must not slip in). So the new
  target kind must produce a lock key too, a change in `_lock_keys` (Q5). Proxmox's own lock on the
  source guest (`clone` lock) is also in play; whether it blocks a concurrent backup or snapshot of
  the source is unverified: needs upstream source or lab check.
- Rate limit: counts as one mutation (SR-17). Mutation slot is held through confirmation, as for
  other destructive calls.
- Storage exhaustion (T-165 section 6): check free space of the storage before the call and refuse
  under a configured margin. Needs `Datastore.Audit` on the storage, which the read role holds. The
  margin setting and how to size the source disk for the check (config read of the source) is open
  (Q6).

## 8. Response

`{ ok, node, source_vmid, new_vmid, guest_type, pool, storage, upid, status?, audit_degraded? }`
Only server-validated values and the UPID. No config of the source, no name echo from Proxmox
(names go through the untrusted-text path if shown at all). Tool text says: the copy keeps
start-at-boot and network devices of the source and may start at node boot (T-165 section 6);
whether to clear `onboot` on the copy is Q7.

## 9. Confirmation

`destructive` tier: confirmed like the other destructive tools (elicitation, or the `confirm` echo
when `confirm_destructive` decides). Echo form: `clone GUEST_TYPE VMID on NODE to NEWID` (a new
`target_guard` form, one fixed sentence in the prompt, ASCII, no Proxmox text). The prompt names
source, new VMID, pool and storage as validated values. Consequence sentence: creates a new guest and
uses storage space. Whether to require confirmation at all for a clone (it destroys nothing) is Q8;
default in this sketch: yes, because it creates a guest with the source's configuration and uses the
`VM.Allocate` privilege.

## 10. Audit fields

Existing record: tool, tier, target (`node/vmid`), correlation id, outcome, UPID (bound after
`start_task`), http status, duration, confirmation. Additions (validated identifiers only, no free
text): `args` carries `vmid`, `newid`, `pool`, `storage`, `node`; the audited target string names both
VMIDs. Outcome `ok` records the UPID even if the call returns before the task ends. The read-back
result is not an audit event; a failed read-back returns an error with the UPID and `newid`, and the
`finish` record carries the error code.

## 11. Failure modes

| Case | Result |
|---|---|
| Any allowlist fails | `target_not_allowed`, no request |
| `newid` exists | refused before the call |
| `pool` missing or not listed | refused before the call |
| Proxmox permission refusal (missing `VM.Allocate`, `VM.Clone`, `Datastore.AllocateSpace`, `SDN.Use`) | `permission_denied` with the Proxmox message passed through the error path (SR-22) |
| Task fails mid-way (half-made clone: new guest config exists, disks partly copied) | task status `failed` with UPID; the server does NOT delete the partial guest (no delete endpoint in clone tools; deleting needs a destructive confirm of its own). Operator uses `pve_delete_vm`/`pve_delete_container` if `allowed_vmids` and the pool include the `newid`. Proxmox usually leaves the new guest locked with a `create` lock; unverified: needs upstream source or lab check whether it is cleaned up on failure and what lock remains |
| Timeout of `wait` | current status plus UPID; guest keeps cloning |
| Read-back shows guest outside the pool | error result with UPID and `newid`; no cleanup |
| Rate limit, lock held, slot full | `rate_limited` / `denied`, no request |
| Source is a template or a running guest, or has a lock | Proxmox behaviour unverified: needs upstream source or lab check; pass Proxmox's refusal through |

## 12. Expected golden diffs (describe only; Security owns the goldens)

- `tests/security/registry.golden.json`: two new entries (QEMU and LXC clone), method POST, tier
  `destructive`, params list as in 4, pinned `full: 1`.
- `tests/fixtures/tier_tools.json`: two names under `destructive`.
- `tests/security/mcp_surface*.golden.json`: a new golden (like `mcp_surface_backup`) for the
  clone-switch surface, two tools with `destructive_hint` true, `read_only_hint` false; the existing
  four surfaces unchanged (the tools are absent with the switch off).
- `tests/security/output_models.golden.json`: one new output model.
- The denylist unit test for `/clone` gains the two exact exemptions and keeps every near miss
  refused. `tests/fixtures/pool_treatment.json`: two rows (guest target, `vmid` and `newid`).
- Secure-by-default check: with the switch off, no existing golden changes.

## 13. Test plan (failing test first; each security test with a mutation proof)

- Registry: golden, pinned `full=1` cannot be overridden, unknown key refused, near-miss paths still
  denied; mutant: drop the exact exemption anchor, drop `full` pin.
- Policy: tool absent with switch off or with no guest allowlist; `newid` outside `allowed_vmids`
  refused with zero requests; `newid` exists refused; pool missing/not listed; storage not listed;
  source outside pool; pool changed during confirmation (renew); mutants for each check removed.
- Locking: second call on source or on `newid` while one runs is refused; mutant: lock only source.
- privcheck: matrix cases of T-165 section 5 for `clone_tools` (switch off, paths, no storages).
- Task: success, failure (UPID returned), timeout (status returned); fake PVE returns a partial guest.
- Audit: both VMIDs, pool, storage, UPID present; no free text.
- Leakage: canary through name, error text, Proxmox response.
- Live check on PVE 8 and PVE 9 (lab agent): resolves every "unverified" above; Security signs after.

## 14. Open questions for Security

- Q1 Tier: destructive (T-165) versus lifecycle (backlog)? PO also.
- Q2 Separate `clone_tools` switch or one switch for both optional roles?
- Q3 A registration rule "needs a guest allowlist" is new. Acceptable, or fail at startup instead?
- Q4 `SDN.Use`: stay without it and accept that guests with network devices may fail?
- Q5 New target kind and lock key for the new VMID: design acceptable?
- Q6 Space margin: server setting, or leave to Proxmox?
- Q7 Clear `onboot` on the copy (extra config request = extra endpoint and privilege)? Or only warn?
- Q8 Confirmation required for a clone, or only when the source is not on a listed pool/VMID?
- Q9 Denylist exemption for `/clone`: exact-template pattern like suspend/resume, agreed?
- Q10 Partial clone: leave it and say so, or add a clean-up path (needs delete in the same switch)?

Restore is not covered.

Security pre-review (mgr-qsec):
