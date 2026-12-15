# Sprint 5 Security rulings on the lab results (T-251 clone, T-252 create-backup)

Author: Security lead (s5-sec-lab). Date: 2026-12-15. Status: ruling, binding on T-258 and T-257 unless the user overrides.
Inputs: the live-lab diary (generic), the two signed sketches with their pre-review answers, and the lab's private
detail (not copied here). Both Proxmox versions in scope (8.4 and 9.3) behaved the same unless a line says otherwise.
Generic wording only: no addresses, IDs, token IDs, no detail of unfixed flaws.
Fixed user decisions applied: clone is `destructive`; both switches share `allowed_storages` with a per-tool content-type
check plus a doctor warning; restore stays a no.

Verdict: no High finding. Two Medium items (section 7), both resolved by ruling here; the user is asked to confirm one
and accept the other. T-258: GO. T-257: GO.

Conventions: MUST = blocks sign-off; SHOULD = tracked, may follow in Sprint 6 with a backlog entry.

---

## 1. Clone and `SDN.Use` (network permission)

Verified (both versions, QEMU and LXC): a clone needs `VM.Clone` on the source, `VM.Allocate` on the target pool,
`Datastore.AllocateSpace` on the target storage, and, only when the source has a network device, `SDN.Use` on the
bridge path (a path under the SDN zones tree, bridge level). `Pool.Allocate` and `VM.Config.*` are not needed. A clone
refused for `SDN.Use` is refused before anything is allocated: no new guest, no volume, no lock is left behind. The
copy gets a fresh MAC address but keeps the rest of the network config (bridge, addresses, firewall flag).

Options weighed:

| Option | Blast radius | Verdict |
|---|---|---|
| A. Add `SDN.Use` to the documented clone role on a wide path | Token may attach guests to any bridge or zone under that path | Rejected |
| B. Require it only for guests with a NIC, on the bridge path of those guests | `SDN.Use` on named bridges only; a clone already lands on the same bridge as its source, so the grant adds no network reach the source guest does not already have | **Chosen** |
| C. Refuse or skip NIC guests in the tool | Safe but makes clone useless for most real guests; the refusal is already given by Proxmox | Rejected as the default |
| D. Operator-supplied role, outside our documented core roles | Same as B in effect | **Combined with B** |

**Decision: B plus D.** `SDN.Use` is never added to `MCPGuestClone`, `MCPGuestDestructive` or `MCPBackupStorage`. The
setup guide documents one optional role, `MCPCloneNetwork`, holding `SDN.Use` and nothing else, that the operator
grants on the bridge path of each bridge used by guests that are meant to be cloned. Guests without a NIC clone with no
extra grant. The server sends the clone request unchanged and relies on Proxmox's early refusal; no extra pre-read.

Required changes:

1. **privcheck (SR-37), with `clone_tools` on:** `SDN.Use` is accepted only on a bridge-level (or vnet-level) path below
   a zone. Zone-level path: accepted with a start-up and `doctor` warning (text below). Refused: `/`, the SDN root, the
   zones root. With `clone_tools` off, `SDN.Use` anywhere stays refused as an unlisted privilege. The tables get a
   separate `CLONE_NETWORK_PRIVILEGES` entry so that the clone role and the network role are checked separately.
2. **Doctor and start-up texts (fixed, ASCII, no names or IDs):**
   - Info, `clone_tools` on and no `SDN.Use` held: "clone_tools is on and the token holds no SDN.Use. Proxmox will
     refuse to clone any guest that has a network device. To allow it, grant the role MCPCloneNetwork (SDN.Use only) on
     the bridge path of each bridge those guests use (PROXMOX_SETUP.md, clone section). Guests without a network device
     are not affected."
   - Warning, `SDN.Use` at zone level: "SDN.Use is granted on a whole zone. A cloned guest can then use every bridge
     in that zone. Grant it on the bridge path instead."
   - Refusal, `SDN.Use` at the root, SDN root or zones root with `clone_tools` on: "SDN.Use on this path is not
     accepted with clone_tools. Grant it on a bridge path."
3. **Tool description (`pve_clone_vm`, `pve_clone_container`):** one sentence: "A guest with a network device can be
   cloned only if the token holds SDN.Use on its bridge; Proxmox refuses the clone before anything is created
   otherwise."
4. **PROXMOX_SETUP.md and SECURITY.md:** state that `SDN.Use` lets a guest of the token attach to that bridge, that the
   copy appears on the same bridge as its source with the same addresses and a new MAC (see section 4), and that the
   role is optional.
5. **Error path:** a Proxmox refusal naming the network privilege is returned through the existing `permission_denied`
   path (SR-22) with the fixed hint "see the setup guide, clone network role". No new pre-check, no new request.

Tests: privcheck matrix rows for each path class and switch state (accept, warn, refuse); a fake Proxmox that refuses
with the network message returns `permission_denied` with the hint and the request log shows exactly one POST; mutant:
accept the root path.

---

## 2. `pve_stop_task` for backup and clone tasks

Verified: a token can abort its own backup task and its own clone task through Proxmox; the abort leaves no archive, no
temporary file, no storage snapshot and no lock, and a stopped clone leaves no new guest and no volume. A token cannot
abort a task owned by another user (needs a node-modify privilege the roles never hold). So stopping would technically be
safe; the question is policy.

**Ruling: `pve_stop_task` keeps refusing `vzdump`, `qmclone` and `vzclone`. No change to `STOPPABLE_TASK_TYPES`.**
Reasons: SR-42 admits only types whose interruption the operator can read and change with another lifecycle tool; the
clone task ID is the source VMID, so a stop would lock and scope on the source and not on the guest being created; a
clone is destructive tier and a stop is lifecycle tier, so the tool would gain a path into the higher tier's work; the
need is small (the operator has the Proxmox web interface); a widening needs its own Security review and golden-free
tests. Record "stop for backup and clone, verified safe on PVE 8.4 and 9.3" in the backlog as a Sprint 6 candidate
only.

What the product says instead:

- Refusal text for exactly these three types (exact match, fixed string, no Proxmox text): "Backup and clone tasks cannot
  be stopped by this server. Stop the task in the Proxmox web interface, or wait for it to finish." Every other
  unlisted type keeps the existing generic refusal.
- `pve_create_backup`, `pve_clone_vm` and `pve_clone_container` tool descriptions: "Once started, the task cannot be
  stopped through this server; `wait` only limits how long this call waits."
- Guide: a clone or backup that outlives `wait` keeps running; follow it with `pve_get_task_status` or
  `pve_wait_for_task`.

Tests (zero requests to the task path for each of the three types; the fixed text appears; a near-miss type such as a
prefix match is refused with the generic text; mutant: add a prefix match). The refusal wording is not in a golden.

---

## 3. Create-backup (T-258)

### 3.1 `remove=0` pinned, and `vmid`, `all`, `pool` never exposed

Verified facts that drive the rules:

- With `remove=0` the backup never prunes. Without it, on a storage with a keep-last limit, the same token pruned an
  older backup (a deletion it was otherwise unable to do). So the pin is a security control, not a convenience.
- Proxmox does not restrain the token: with the privilege pair it accepted a VMID list, `all` and a pool selector in a
  single request. The registry is the only control. (Same residual as T-165 2.2; add the list/all/pool and pruning
  forms to the residual text in SECURITY.md.)
- Options that need root or node-modify rights (script, dump directory, bandwidth, prune settings) are refused by
  Proxmox for this token, but the registry never lists them anyway.
- A malformed VMID is refused by Proxmox; the registry refuses it first.

Pinned: `mode=snapshot`, `remove=0`, `compress=zstd`. `zstd` is accepted on both versions for both guest types (archives
came out as zstd for QEMU and LXC). Pins win over caller values; no pass-through of unknown keys.

What proves it (all MUST; each with a named mutant):

1. Registry golden entry: POST, tier `lifecycle`, `requires_switch=backup_tools`, parameters exactly `vmid`, `storage`,
   pinned exactly the three above, privilege text, nothing else.
2. Wire-body test: for one QEMU and one LXC call the recorded request body equals the five expected keys exactly (string
   of digits for the VMID). This is the proof that no list, `all` or pool form can leave the server.
3. VMID validation matrix, zero requests each: `all`, empty, a comma list, a space list, a list value, a negative number,
   zero, below the Proxmox minimum, above the maximum, a float, a boolean, a null, a value with whitespace. Mutant: allow
   a comma list.
4. Non-parameter matrix generated from the sketch's section 2 list, each refused as an unknown key with zero requests,
   plus `pool`, `all`, `remove`, `mode`, `compress`. Mutants: drop each pin; let a caller key win.
5. The allowlist target check, not the path, binds the VMID (the path has no VMID): guest outside `allowed_vmids`,
   outside the pools, on another node than the one given, each refused with zero requests. Mutant: remove the target
   check.
6. Denylist exemption on the resolved template, POST only, anchored: GET, PUT and DELETE refused; trailing slash, extra
   segment, `..`, encoded slash, the defaults and config-extraction sub-paths, the cluster backup-job paths and the bare
   backup path stay refused. Mutants: unanchored pattern, method wildcard.

### 3.2 The node-wide backup lock and our own pre-check

Verified: Proxmox runs backups under one node-wide lock. A second backup request (even for another guest) does not fail;
it is accepted and queued ("waiting for the global lock"). A running container backup shows a non-empty `lock` in the
cluster resources row; a snapshot or clone of that container is refused by Proxmox while it runs. The task list (as the
read role sees it) shows the running backup with the caller as user. The lock field of a running QEMU backup was not
observed; the task list covers it. On PVE 9.3 one read of the running-task list as the token returned an empty body
that the lab did not explain; it worked on PVE 8.4 and for the clone type on both.

**Ruling:** the server refuses to queue a second backup. Before the request, with the sequence of reads already allowed
for the token:

1. Refuse if the guest's resources row (the snapshot already read) has a non-empty `lock`.
2. Refuse if the running-task list for the node shows any running `vzdump` task, whatever its VMID (including an empty
   ID, which is a list or all-guests job) and whatever its user. One extra read.
3. Both refusals use one fixed message: "A backup is already running on this node. Try again when it has finished."
   Code `backup_busy`. No request is sent, and the mutation slot is released.
4. If the task-list read fails or returns no list (the PVE 9.3 case), the server does not refuse for that reason alone:
   Proxmox queues and does not corrupt anything, and the rate limit bounds the pile-up. The call goes ahead only if
   check 1 passed, and the result carries the fixed warning `busy_check_unavailable`. This is the only fail-open
   decision in this story and it is deliberate; it is noted in the docs.
5. Best effort across several server instances and scheduled jobs; Proxmox's lock remains the real control. The docs say so.

Tests: a fake with each condition; the running list including an empty-ID task; a list read that errors; a list read
that returns a null body; mutants: skip each check; treat a read failure as "none running" without the warning. SHOULD:
re-run the exact PVE 9.3 read once in the live check of the built tool (section 7, item D-2) and tighten to fail-closed
if it is stable.

### 3.3 Pruning, the keep-last limit, and our per-guest cap

Verified: with `remove=0` a storage keep-last limit is not enforced by pruning; when the limit is already reached the
backup job fails (task status failed) and nothing is removed. Without `remove=0` the old backup would be removed.

**Rulings:**

- The server never prunes and never sends a prune parameter. A failed-by-limit backup is reported as a normal failed
  task with the UPID; no retry.
- The cap `backup_max_per_guest` (default 5, accepted range 1 to 50, startup refusal outside) stays as ruled in the
  pre-review; it is counted through the `pve_list_backups` read and refuses when the read fails. Docs: if the storage's
  own keep-last limit is below the cap, Proxmox fails the job first; set the cap at or below the storage limit, and
  free space by removing old backups outside this server (Proxmox web interface). This server has no delete.
- Tool text: "Nothing is pruned or deleted. If the storage already holds the maximum number of backups for this guest, the
  task fails."
- SECURITY.md residual text: the same privilege pair lets a direct API user prune old backups by omitting the retention
  switch (T-165 2.2 extended).

### 3.4 Failure leftovers

Verified: a backup that fails or is stopped leaves its log file only; no archive file, no temporary file, no storage
snapshot and no lock remain; the guest's state is restored. A wrong storage content type fails inside the task (the
request is accepted and a UPID returned); a nonexistent storage and a storage without the token's grant both give the
same permission answer (no existence leak). Not exercised: the temporary directory a suspend-mode container backup uses,
after a mid-way failure. **Ruling:** state in the guide "a failed backup leaves a log file but no archive; a
suspend-mode container backup may leave a temporary directory in the backup storage that only an administrator can
remove", and mark the second half "not lab-verified". The server cannot delete either; no endpoint is added.

Mode notes to put into the tool description and guide (verified): a stopped guest is backed up in stop mode; a running
container on storage without snapshot support falls back to suspend mode (a brief freeze of the container for the final
sync; the lab saw under a second for a tiny container, a large one will be longer); a running guest with a guest agent
configured and running gets a filesystem freeze and thaw (Proxmox's own step, SR-19 not engaged, Q8 stands); an agent
that is configured but not running is skipped without failure. The freeze was observed only as a skipped step for QEMU
(the lab guests had no running agent); with a live agent it remains Proxmox's documented freeze and thaw and nothing
else. The description must not say "the guest is not stopped or paused"; it says "the guest is not shut down".

### 3.5 Guest-agent time-sync note for PVE 9

Not observed in the lab (no agent was running inside a test guest), so the wording is conditional and marked as such in
the docs: "On Proxmox 9 a running guest agent may be asked to adjust the guest clock when the guest resumes after a
snapshot-mode backup. This is a Proxmox step under the guest's own agent settings, not a call made by this server, and
no extra privilege is involved. It was not observed in the lab." Where: guide section on backups and the tool
description's last line (short form: "a backup may briefly freeze the guest file systems and, on Proxmox 9, may trigger a
guest clock sync"). The lab must not be cited as verifying it. Nothing to implement.

### 3.6 Other verified backup facts to document

- The node's notification setup runs after each backup (on 9.3 a notification is queued; on 8.4 the lab's missing mail
  recipient was logged as an error line without failing the task). Administrators may therefore see guest names in their
  own notifications. One line in the guide.
- Storage status shows `content` (comma list), size and free fields for storages the token can see; one listed storage
  returned no fields at all. Rule: absent, empty or unparsable content or size fields means refuse (fail closed).

---

## 4. Clone (T-257)

### 4.1 Task ID, tracking the new guest

Verified: the task type is `qmclone` (QEMU) or `vzclone` (LXC), the task ID is the **source** VMID, the user is the
calling token. The new VMID appears in no task field. Consequences and rulings:

- The tool result is `{ ok, node, source_vmid, new_vmid, guest_type, pool, storage, upid, status?, warnings? }`, with
  `new_vmid` taken from the validated argument, never from Proxmox. A reader of `pve_get_task_status` or
  `pve_list_tasks` sees the clone under the source guest; the guide says so and says to read the new guest by its VMID
  with the normal read tools.
- Allowlists and pool filters on the task apply to the source VMID (as for all guest tasks). `new_vmid` must be in
  `allowed_vmids` when set (pre-review Q5).
- The server tracks the new guest by read-back (section 4.6), not by the task.

### 4.2 Duplicate VMID, concurrent starts, locks

Verified: two clone requests to the same new VMID: both are accepted, one task creates the guest, the other fails with
"already exists" (the duplicate refusal is atomic, so the pre-check is advisory and Proxmox is the control). A second clone
of the same source with a different new VMID is accepted while the first runs (no refusal from Proxmox). During a QEMU
clone the source row shows no lock and the new guest holds a `clone` lock; during an LXC clone the source shows a `disk`
lock and the new guest a `create` lock; a backup of a locked container is refused by Proxmox. The running clone is
visible in the task list to the read role even when started by another user.

Rulings (replacing the unverified double-start line of the pre-review):

1. Before starting, refuse if the source row or the new-number row (if any) has a non-empty `lock`, or the node's
   running-task list shows a running `qmclone` or `vzclone` whose ID is the source VMID. (The new VMID cannot appear as a
   task ID; the lock row and Proxmox's atomic duplicate refusal cover it.) Fixed message and code `clone_busy`. Same
   fail rule as 3.2 step 4 for an unreadable task list (proceed, warning `busy_check_unavailable`).
2. The "new VMID exists" pre-check stays; its refusal text equals the text for "new VMID not available". SHOULD: map
   Proxmox's own synchronous "already exists" refusal to that same fixed text (so a guest the read role cannot see is not
   confirmed by Proxmox wording); if the mapping is brittle, accept as Info and pass through the existing sanitized path.
3. Lock keys: `vmid=<source>` and `vmid=<new>` taken in sorted order; `newid == vmid` refused before locking.

### 4.3 Protected source, copied settings, duplicate hostname

Verified: the copy keeps start-at-boot, tags, description, the protection flag and the guest-agent flag of the source;
a QEMU copy gets a new MAC; a container copy keeps the **source's hostname** when none is given (the QEMU `name` default
is "Copy-of-VM-<name>"). A copy of a protected guest is itself protected.

Rulings:

- LXC `hostname` stays out of the tool (D-04). QEMU `name` stays optional, validated by the existing name rule.
- Fixed `warnings` entries (enum, no free text), derived from the source config read already needed for the space rule
  (section 4.5), no extra request: `onboot_copied` (source has start-at-boot), `protected_copy` (source protected),
  `duplicate_hostname` (every LXC clone), `network_copied` (source has a NIC; same bridge and addresses, new MAC).
- Docs and tool text: "The copy keeps start-at-boot, tags, protection, description and network settings of the source.
  A container copy keeps the source host name and addresses; do not start both on one network before changing them. A
  protected source gives a protected copy; a protected copy cannot be deleted by this server's delete tools or changed
  by its config tool (protection is withheld), so remove protection in the Proxmox web interface first."
- This is the reason the "broken copy" advice in 4.6 names the web interface and not only the delete tool.

### 4.4 Source rules: template, running, container running

Verified: a template source (QEMU or LXC) clones with `full=1` and gives a normal guest; without `full` a template
clone with a target storage is refused by Proxmox ("not allowed for linked clones"), so the pin is essential and proven by
test. A running QEMU source clones fine. A running LXC source is refused by Proxmox on both versions (different wording)
for the storage type tested; a running container on snapshot-capable storage was not tested.

**Rulings:**

- Template sources: allowed (the source template flag is read from the config, shown to the confirmer in the prompt).
- Running QEMU source: allowed. The tool text says the disk is copied live and is crash-consistent.
- Running LXC source: **refused by the server before any request** with the fixed message "Stop the container first; a
  running container is not cloned." Applied to every running container, whatever its storage (user decision; the lab
  tested only one storage kind). Code `source_running`.
- Source with a non-empty `lock`: refused (4.2).
- `full=1` is the only mode: no linked clones, ever; no `snapname`, `target`, `bwlimit`, `format`, `description`.

### 4.5 Storage choice, size rule, shared list content type

Verified: Proxmox refuses a target storage that lacks the right content type (images for QEMU, rootdir for LXC) with a
parameter error before anything is allocated; both a zfs-pool and a directory storage worked as target for both guest
types (including zfs to directory and directory to zfs); a directory storage that offers both backup and image content
needed the allocation grant like any other. Storage status exposes `content`, `total`, `avail`, `used`, `active` for both
kinds; an unreadable one returned nothing.

**Rulings:**

- Per-tool content check from the storage status read: `pve_clone_vm` needs `images`, `pve_clone_container` needs
  `rootdir`, `pve_create_backup` needs `backup`; exact token match on the comma-split list; missing or unparsable
  content, the storage not on the node, or `active` false, refuse before any request.
- Space rule (replaces the pre-review wording "from the same resources row", which counts only one disk): required size =
  the larger of the source row's `maxdisk` and the sum of all disk sizes parsed from the source config (QEMU disks, EFI
  and TPM disks, LXC root and mount points; use the T-263 pattern parser). Refuse when `avail` is below required size plus
  5 percent of the storage `total`. Refuse when any disk size cannot be parsed or the status has no size fields. A thin
  or sparse storage that is conservative here is accepted.
- Storage types verified for `full=1`: zfs pool and directory. Others (lvm, ceph, nfs, ...) pass through Proxmox's own
  refusal; docs list the two tested kinds only.
- Shared list (`allowed_storages` for both switches): `doctor` and the start-up summary warn when any listed storage
  offers `backup` together with `images` or `rootdir`, when either switch is on (count only, never names): "A listed
  storage holds both backup and guest-disk content. With both switches on the token can write guest disks and backups
  there. Use storages that hold only one kind where you can." A second warning counts listed storages whose content could
  not be read: "N listed storages could not be classified; clone and backup to them are refused." The helper that reads
  and classifies content is written once, in T-258, and reused by T-257.

### 4.6 Read-back, and the broken copy on a full storage

Verified: a QEMU clone onto a full storage fails inside the task and Proxmox cleans up completely. An **LXC clone onto a
storage that fills up is reported by Proxmox as successful** (task OK), but the new container has an unusable root file
system and stays in the cluster; both versions. A stopped clone leaves nothing behind (QEMU and LXC). So "task OK" is not
proof of a good copy.

**Read-back requirement (MUST, both guest types), run after a task that finished within `wait`:**

1. Read the new guest by `new_vmid` (cluster resources row plus the guest config read).
2. Check: it exists; it is on the requested node; it is in the requested pool; its `lock` is empty; every disk volume
   named in its config is on the requested storage.
3. Re-read the target storage status: if `avail` is zero or below 1 percent of `total`, treat the copy as suspect.
4. Any failure returns an error result with code `clone_unverified`, the reason enum (`missing`, `wrong_node`,
   `wrong_pool`, `wrong_storage`, `locked`, `storage_exhausted`), `new_vmid` and the UPID. No cleanup by the server (Q10).
   Fixed text for `storage_exhausted`: "The task reported success but the storage is full. Treat the new guest as
   broken and remove it in the Proxmox web interface (protection may need to be cleared first)."
5. If `wait` times out the result is `status: running` with `new_vmid` and the UPID, and the read-back is not run; the
   guide tells the caller to check the new guest when the task ends.
6. Read-back text never echoes a Proxmox name or message.

Residual (accepted, section 7 item M-2): a storage filled by another writer during the clone, finishing above the 1 percent
threshold, can still give an unusable container copy that no field shows. The pre-start space rule and the post-check
reduce but cannot remove this; the docs say "verify a container clone before use."

---

## 5. Unverified lines turned into verified conditions

### 5.1 T-251 (clone sketch)

| Sketch line | Result (PVE 8.4 and 9.3) | Condition for T-257 |
|---|---|---|
| LXC `name` omitted: copy keeps default (section 3) | Copy keeps the source host name | Warning `duplicate_hostname`; `hostname` stays out (D-04) |
| `full=1` accepted for every storage type; template sources (section 3) | Verified for zfs pool and directory, QEMU and LXC, template and non-template; template without `full` plus storage is refused | Pin proven by test; docs list the two tested kinds |
| `SDN.Use` needed? (section 6) | Yes for a guest with a NIC, on the bridge path; early refusal, nothing left behind | Section 1 |
| `Pool.Allocate` or `VM.Config.*` needed (section 6) | No. Ladder: `VM.Clone`, then `VM.Allocate` on pool, then `Datastore.AllocateSpace`. Omitting the pool is refused for a token whose allocate grant is on the pool only | `pool` required when `allowed_pools` is set (unchanged); optional otherwise |
| New VMID duplicate refusal atomic (section 5.6) | Verified, also for parallel starts | Pre-check stays advisory (4.2) |
| Task type, `pve_stop_task` behaviour (section 7) | `qmclone`/`vzclone`, ID = source, user = caller; stop is clean; token cannot stop another user's task | Stop stays refused (section 2) |
| Proxmox lock blocks a concurrent backup or snapshot (section 7) | Container: backup refused while cloning; QEMU: backup of the source proceeds, a snapshot waits on a file lock; a second clone of the same source is accepted | Section 4.2 rules; lock row is reliable for containers only, task list covers QEMU |
| Partial clone cleaned up, what lock remains (section 11) | Failed or stopped clone: nothing left (QEMU, LXC). Exception: LXC onto a filling storage reports success with a broken copy | Section 4.6 read-back |
| Source template, running, locked (section 11) | Template: fine. Running QEMU: fine. Running LXC: refused by Proxmox (version-specific wording) | Section 4.4; running LXC refused by the server |
| Storage types that report sizes (pre-review Q6) | Zfs pool and directory report total, avail, used, content; one storage the token could not audit returned no fields | Fail closed on missing fields (4.5) |

### 5.2 T-252 (backup sketch)

| Sketch line | Result (PVE 8.4 and 9.3) | Condition for T-258 |
|---|---|---|
| Snapshot mode for both guest types, every storage (section 1) | Running QEMU and LXC (snapshot-capable storage): snapshot; stopped guest: stop mode; LXC on directory storage: suspend-mode fallback | Mode text in 3.4; pins stay `mode=snapshot` |
| `compress` value (section 2, Q2) | `zstd` accepted for both guest types on both versions | Pin `zstd` |
| Guest-agent calls in snapshot mode (section 2, Q8) | Freeze and thaw only when the agent is configured and running; skipped without failure otherwise; nothing else seen | Tool text per Q8; time-sync note 3.5 |
| `vmid` integer vs list string (section 3) | Proxmox accepts a list string, `all` and a pool selector from the token; rejects a non-integer | Registry is the only control: 3.1 tests |
| Storage content check, Proxmox's own message (section 4.3) | Wrong content: accepted, then the task fails; unknown or ungranted storage: identical permission refusal | Server pre-check on `content`; fail closed |
| `remove=0` enough; storage retention (section 5) | Yes: no pruning; at the limit the job fails. Without the pin the token prunes | Pin proven by test; text in 3.3 |
| Double start, lock, queue (section 6) | Second backup queues on a node-wide lock; container row shows `lock`; task list shows the running task | 3.2 |
| UPID type for `pve_stop_task` (section 6, Q9) | `vzdump`, ID = VMID for one guest, empty for a list or all job; own-task stop works and is clean | Stop stays refused (section 2) |
| Failed-backup leftovers (section 10) | Log file only | 3.4 |
| `vzdump` POST path accepts VMID as integer (section 3) | Yes | 3.1 wire-body test |

---

## 6. HA rows in `docs/TOOLS.md` (`harelocate`, `hashutdown`, and the rest)

Lab evidence (both versions, two-node clusters): the API starts `hastart`, `hastop` and `hamigrate` for HA-managed guests
(ID = the VMID, user = the caller). A command-line migrate or relocate forks no `ha*` task (the cluster does the work with
`qmigrate`/`vzmigrate` plus a stop and start). `harelocate` is not produced by any operation tried and its name is absent
from the Proxmox sources searched; `hashutdown` exists only as a label in the web interface and nothing forks it. A node
reboot gives a node-level `stopall` plus per-guest shutdown tasks.

Do not write "never". Absence of an event is shown for these two versions and these triggers, not for all versions. Replace
the two table rows and the sentence in the "Task types tied to a guest" list as follows.

Rows (columns as today: treated as guest task, visible, stoppable, live check):

| Task type | Treated as a guest task | Visible under `allowed_pools` and `allowed_vmids` | Stoppable by `pve_stop_task` | Live check |
|---|---|---|---|---|
| `hamigrate` | no | no (hidden, refused by ID) | no | confirmed on PVE 8.4 and 9.3: started by an API migrate of an HA-managed guest, ID is the VMID |
| `harelocate` | no | no (hidden, refused by ID) | no | not seen on PVE 8.4 or 9.3 (API and command-line migrate and relocate tried; name not found in the sources read); kept hidden in case another version produces it |
| `hashutdown` | no | no (hidden, refused by ID) | no | not seen on PVE 8.4 or 9.3 (a web-interface label only, nothing forks it); kept hidden in case another version produces it |

Sentence for the list item: "`harelocate`, `hashutdown`: not produced by Proxmox 8.4 or 9.3 in the lab; hidden and
refused by ID anyway, because any type not listed above counts as node-level." Add one line under the table: "Command-line
HA migrate and relocate start no `ha*` task; the cluster uses ordinary guest migrate, shutdown and start tasks, which this
server shows as such. A node reboot starts a node-level `stopall` task, which stays hidden." Add to the test report:
"an unobserved type is not evidence of absence on other versions."

`hamigrate` stays hidden and unstoppable: its ID is a guest VMID like `hastart`, so treating it as a guest task is a
reasonable later change, but it needs its own review and is not part of this sprint (backlog candidate, no urgency).

---

## 7. Items for the user

Two Medium items, no High.

- **M-1 (Medium, decision):** clone of a guest with a network device needs the network permission, which is a new
  privilege in the documented set. Ruling in section 1: an optional separate role on bridge paths only, never in the core
  roles. **Decision needed from the user, one sentence:** confirm that the new optional role (network permission on named
  bridge paths) may be documented and accepted by the permission check; recommendation: confirm. T-257 proceeds on this
  ruling meanwhile; if the user declines, the fallback is option C (refuse guests with a network device) and the
  privcheck rows of section 1 are dropped.
- **M-2 (Medium, risk acceptance):** a container clone onto a storage that fills during the copy can be reported
  successful by Proxmox with a broken copy. Mitigation in the product: size and 5 percent reserve rule, content check,
  read-back and the 1 percent post-check; the residual stays. Recommendation: accept and document.
- **D-2 (cost decision, not a security gate):** one short lab window during wave 3 to re-run the PVE 9.3 running-task read
  and a live-agent backup on both versions, folded into the planned live check of the built tools. Recommendation: yes
  (about the same single-window cost already planned); T-258 does not wait for it.

---

## 8. Acceptance tests and goldens per story

General: failing test first; every security test has a named mutant that must turn it red; developers do not commit goldens
(Security regenerates); with the new switch off, no existing golden changes (test); `make check PYTEST_WORKERS=4; echo
rc=$?` read before any push.

### 8.1 T-258 `pve_create_backup` (merges first)

Config and registration
- BK-01 `backup_max_per_guest`: default 5; 1 and 50 accepted; 0, 51, a string, a bool, an environment value refused at
  start-up (file only).
- BK-02 Tool absent with `backup_tools` off; `tier_not_enabled` when called directly; a lifecycle token with the switch
  on lists it; read tier does not.
Wire and registry
- BK-03 to BK-08: section 3.1 items 1 to 6 (registry golden, wire body, VMID matrix, non-parameter matrix, target check
  binds the VMID, denylist exemption).
Policy (all zero requests unless stated)
- BK-09 node, VMID, pool allowlists; guest on another node; pool changed between guard and request (P-10 re-check).
- BK-10 storage: not listed; `content` lacks `backup` (exact token: `backups` and `xbackup` refused); `content` missing,
  empty or unparsable; storage not on the node; inactive; status without size fields; avail below 5 percent of total
  (strict) refused, at the boundary allowed.
- BK-11 cap: refuse at N, allow at N-1; backups of other guests or other storages not counted; list read fails refuse.
- BK-12 busy: section 3.2 cases including empty-ID running task, error on the task read, null body, and the
  `busy_check_unavailable` warning.
- BK-13 per-VMID lock refuses a concurrent second call; a second guest on the same node is not refused; one mutation of
  rate quota.
Result, audit, text
- BK-14 FakePVE success, failure (limit reached) and timeout (status running plus UPID); response has no volume name and no
  Proxmox text; canary through storage-side text and error text absent from output and audit; audit has `storage`, UPID,
  node, VMID.
- BK-15 `pve_stop_task` refuses a `vzdump` UPID with zero requests and the fixed text (section 2).
- BK-16 description test: the tool description contains the sentences on no pruning, no stop, file-system freeze,
  container suspend fallback, cap, one at a time, time-sync (conditional wording).
Shared helper and doctor
- BK-17 `storage_offers(content_kind)` unit tests for `backup`, `images`, `rootdir`; both consumers call it (mutant: a
  consumer skips it).
- BK-18 doctor and start-up: mixed-content warning (backup with images or rootdir) when either switch is on, count only;
  unclassifiable warning; none for single-kind storages; no storage names in any output.
- BK-19 privcheck: no table change; one test that the existing "switch on, privilege missing" warning still appears.
Golden entries (Security regenerates, in this order of review)
1. `tests/security/registry.golden.json`: one entry (POST, lifecycle, `backup_tools`, params `vmid`, `storage`, pins
   `mode=snapshot`, `remove=0`, `compress=zstd`).
2. `tests/fixtures/tier_tools.json`: one name under `lifecycle`.
3. `tests/security/mcp_surface_backup.golden.json`: one tool (`read_only_hint` false, `destructive_hint` false, not
   idempotent). The read, lifecycle, destructive and no-switch surfaces unchanged.
4. `tests/security/output_models.golden.json`: one new model and the shared `warnings` enum model
   (`busy_check_unavailable`; the clone values are added in T-257).
5. `tests/fixtures/pool_treatment.json`: one guest-target row.
6. Any settings or configuration-key golden (new key `backup_max_per_guest`).
Nothing else moves; Security checks the sha256 of each regenerated file against its signed value after merge.

### 8.2 T-257 `pve_clone_vm`, `pve_clone_container` (rebases onto T-258)

Config and registration
- CL-01 `clone_tools`: file only, default false, environment refused; start-up refusal without `allowed_storages`, and
  without `allowed_vmids` or `allowed_pools`; a call-time guest-allowlist check with a mutant.
- CL-02 Tools absent with the switch off; destructive tier only; with both switches on the union of three new tools
  registers (test, no golden).
Wire and registry
- CL-03 registry golden: two POST entries, destructive, `clone_tools`; parameters `newid`, `pool`, `storage`, `name`
  (QEMU only), pinned `full=1`; LXC has no `name`.
- CL-04 wire-body test for each tool: exact body (`newid`, `storage`, `pool` when given, `name` QEMU only, `full=1`);
  nothing else can leave the server (no `target`, `snapname`, `bwlimit`, `format`, `description`, `hostname`). Mutants:
  drop the pin; let a caller key win; pass unknown keys.
- CL-05 denylist: exact POST exemptions on the two resolved templates; GET, PUT, DELETE, trailing slash, extra segment,
  `..`, encoded slash, the snapshot sub-path each refused. Mutants: unanchored pattern, method wildcard.
privcheck (SR-37)
- CL-06 matrix: `VM.Clone` on pool and per-guest path accepted, refused on the root, guests root and pool root; with
  the switch off refused; `SDN.Use` per section 1 (bridge accepted, zone warned, root, SDN root and zones root refused, switch
  off refused); `VM.Allocate` stays destructive-only; the info line when no `SDN.Use` is held.
Policy (zero requests unless stated)
- CL-07 source: node, VMID, pool allowlists; source on another node; pool re-check after confirmation.
- CL-08 `new_vmid`: exactly one scalar (SR-18); in `allowed_vmids`; equals source refused before locking; exists in the
  snapshot refused with the same text as "not available"; `pool` required when `allowed_pools` is set and must be listed.
- CL-09 locks: keys source and new taken sorted; concurrent call on either refused; mutant: lock only the source.
- CL-10 busy: non-empty lock on source or new row; running clone task with ID = source; unreadable task list proceeds with
  `busy_check_unavailable`.
- CL-11 source rules: template allowed; running QEMU allowed; running LXC refused (`source_running`, zero requests);
  locked source refused.
- CL-12 storage: not listed; content lacks `images` (QEMU) or `rootdir` (LXC); content unparsable; inactive; size rule
  (larger of `maxdisk` and config disk sum, plus 5 percent of total; unparsable disk refuses; no size fields refuses).
- CL-13 confirmation required, no exception: echo form `clone GUEST_TYPE VMID on NODE to NEWID`, elicitation path; prompt
  shows only validated values and the template flag.
Result and read-back
- CL-14 FakePVE: success; failure (UPID returned, no guest left); timeout (running, `new_vmid`, UPID, no read-back);
  QEMU full storage fails cleanly; LXC full storage returns task OK and the post-check yields `clone_unverified` with
  `storage_exhausted`.
- CL-15 read-back reasons each tested: `missing`, `wrong_node`, `wrong_pool`, `wrong_storage`, `locked`,
  `storage_exhausted`; each result has `new_vmid` and UPID; no cleanup request is sent (request log).
- CL-16 warnings enum: `onboot_copied`, `protected_copy`, `duplicate_hostname` (LXC), `network_copied`, from the one config
  read; no extra read (request count asserted); canary through name, description, hostname, tags and Proxmox text absent
  from output and audit.
- CL-17 error mapping: the network-permission refusal becomes `permission_denied` with the fixed hint; one POST only.
- CL-18 `pve_stop_task` refuses `qmclone` and `vzclone` UPIDs with zero requests and the fixed text.
- CL-19 audit: both VMIDs, pool, storage, UPID.
- CL-20 description test: sentences on copied settings, protection, host name, network role, live copy of a running VM,
  running container refused, cannot be stopped, wait limit, VMID reuse exposes older backups.
Golden entries (after T-258's are merged)
1. `registry.golden.json`: two entries (QEMU and LXC clone, POST, destructive, pinned `full=1`).
2. `tier_tools.json`: two names under `destructive`.
3. New `tests/security/mcp_surface_clone.golden.json`: the two tools (`destructive_hint` true, `read_only_hint` false, not
   idempotent), switch on, backup off. The existing five surfaces unchanged.
4. `output_models.golden.json`: one clone model; the `warnings` enum gains the four clone values and `clone_busy`/
   `clone_unverified` codes where the error codes are listed.
5. `pool_treatment.json`: two rows (guest target with `vmid` and `new_vmid`).
6. Settings or configuration-key golden for `clone_tools`, if one exists.
Any golden that lists confirmation echo forms gets the new form.

### 8.3 Golden regeneration order

1. T-258 first (it adds the shared helper, the doctor warning and the common `warnings` model). Security regenerates its
   goldens from the T-258 branch, diffs against `origin/main`, records sha256, then T-258 merges.
2. T-257 rebases onto the merged T-258; its goldens are regenerated on top so the diff contains only clone lines; Security
   diffs, records sha256, then it merges.
3. After the second merge: one test with both switches on (no golden) and a check that the T-258 lines in every shared
   golden are byte-identical to the signed ones.
T-260 to T-262 must move no golden; a developer whose change moves one stops and hands over.

---

## 9. Go / no-go

- **T-258 create-backup: GO.** Conditions are the MUSTs of section 3 and the 19 tests above. The unexplained PVE 9.3
  task-list result does not block it (designed around in 3.2).
- **T-257 clone: GO.** Conditions are sections 1 and 4 and the 20 tests above. M-1 confirmation by the user is requested;
  work starts on the ruling.
- Security reviews both diffs line by line on arrival (the golden diffs, the registry entries and the denylist edits first).
