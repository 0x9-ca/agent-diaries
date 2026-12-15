# s5-live diary (live-lab agent, Sprint 5 wave 3)

Generic wording only; this repo is public. No addresses, ids, tokens or flaw detail (that goes to the private notes).
Node types are named first (RA-19). The user approved this lab window and its full teardown. Code under test: branch
`sprint-5` at c47b747, built as a wheel in a throw-away venv from my own worktree; every check ran through the product's
own commands and tools against two disposable nodes only.

## Block 1: build and setup (2026-12-15)

- Built two single nodes from stock Debian images (12 and 13) on 8th-generation Intel instances with nested
  virtualisation switched on (`CpuOptions NestedVirtualization=enabled`), so test VMs ran with KVM this time. Installed
  Proxmox VE from the vendor no-subscription repository: PVE 8.4.21 and PVE 9.3.1 (kernel 6.8 and 7.0).
- Node prep: NAT bridge for guests (ifupdown2 needs `/run/network` to exist or `ifreload` says "another instance is
  running"), file-backed ZFS pool, directory storages (backup-only, backup plus guest content, no backup content, tiny
  tmpfs ones), pool, guests with odd names and lines, one real cloud-image VM with a running guest agent, a node
  certificate re-issued from the node CA with the public address as a name (TLS verification stayed on throughout).
- `grub-pc` on the Debian cloud image needs its install device set (debconf) or the kernel step fails.
- Lesson: `proxmox-mcp init` needs a controlling terminal; I drove it with a small pty helper. It also refuses a CA file
  that sits under a world-writable parent (it did, correctly, for a copy kept under /tmp).

## Block 2: check A (setup from the docs)

PVE 8.4 and PVE 9.3 behaved the same.
- Every command in PROXMOX_SETUP.md sections 3, 4, 5, 6, 13 and 14 ran unchanged, including `pveum acl modify` on
  `/sdn/zones/localnetwork/vmbr0`. `init --from pveum-json` from a piped `pveum user token add` worked for all six tokens.
- `doctor --online` was clean for the three tier tokens. Following sections 13 and 14 literally gives a backup or clone
  token that holds only the extra roles: doctor then warns D-19 (tier needs Sys.Audit, VM.PowerMgmt, VM.Snapshot). The
  sections should say the grants are in addition to the tier roles and MCPNodeAudit.
- D-22 mixed-content warning appeared (count 1) for the backup config with one backup-and-disk storage; none for
  single-kind lists. Clone token without SDN.Use: the info line appeared; with SDN.Use on the bridge: none; SDN.Use on a
  zone: the warning; on /sdn, /sdn/zones, /: refused (exit 8).

## Block 3: check B (backup)

PVE 8.4 and PVE 9.3 behaved the same unless noted.
- Success on a stopped VM (stop mode), a running VM (snapshot), a running container on a ZFS root (snapshot) and on a
  directory root (falls back to suspend mode). The task log shows `--mode snapshot --remove 0 --compress zstd` plus
  storage and node, nothing else.
- With a real guest agent in a cloud-image VM: `fs-freeze` and `fs-thaw` issued and seen by the agent inside the guest.
  No guest clock call reached the agent on PVE 9.3.1 (the "not observed" wording stays true).
- Refused with no change request (proxy log shows only reads): guest outside the pool, outside the VMID range, on
  another node, storage not listed, storage without the backup content type, storage under 5 percent free, list or
  non-integer VMID, unknown arguments.
- `backup_max_per_guest` cap counted per storage; `backup_busy` with a running list job and with a locked container;
  `busy_check_unavailable` with an unreadable task list (empty body, error, null body, non-list); a second backup queues
  on Proxmox's own node lock when it is not refused.
- `pve_stop_task`: fixed refusal text for vzdump, qmclone and vzclone of the token's own tasks.
- Open question (PVE 9.3 empty task list): not reproduced in over 700 reads (idle, running, queued, during clones, on
  both versions). The only request shape that returns no rows is `limit=0`.
- Two behaviours of the busy check and of the clone number check are recorded in the private notes.

## Block 4: check C (clone)

PVE 8.4 and PVE 9.3 behaved the same.
- Success: VM (running, stopped, template source), container (stopped source); a running container is refused before
  any request or question. Names, pool and storage as sent; read-back passed.
- Warnings seen as designed: `onboot_copied`, `protected_copy`, `network_copied`, `duplicate_hostname`.
- NIC case: without SDN.Use on the bridge the call returns permission_denied with the fixed hint and nothing is
  created; with it, the clone works. Template source works without SDN.Use.
- Locks: locked source, locked new number in the pool and a concurrent clone of the same source give `clone_busy`.
- Full storage: the pre-start space rule refuses; a filler that fills the storage during a container clone gives
  `clone_unverified` with `storage_exhausted` and the fixed text on both versions.
- Confirmation question shows tool, node, both numbers, storage, pool and template flag only; a decline sends nothing.
  Audit records carry tool, both numbers, storage, pool and task ID.

## Block 5: checks D and E, token flows

PVE 8.4 and PVE 9.3 gave the same output (apart from Proxmox sorting tags on 9).
- D: list and config tools showed exactly the guests in the pool and VMID range (counts matched the node's own list:
  14 VMs and 9 containers of 17 and 10 on the node); no left-out count is shown, by design. Long names, tags with
  `. _ + -`, a name with a dot, a 60-character name, two-disk and four-NIC lines all came through whole. MACs, `serial`,
  `mbps_rd`, `queues`, `trunks` and `ms-cert` are left out. `[unrecognised]` appeared for a container bind mount by host
  path and for an ISO file name with a space (both as documented). A host block device path was shown.
- Rotation pipeline of PROXMOX_SETUP section 11 worked on both versions; `--regenerate` is refused on PVE 8.4 and works
  on 9.3, as the docs say. The remove-and-add path drops the ACLs, as the docs say; doctor says so.
- E: wording changes needed are listed in the report to the manager (CHANGELOG "Tested on", sections 13 and 14 of the
  setup guide, one sentence in the clone tool text, the "not observed" lines for the guest agent).

## Block 6: teardown (2026-12-15)

Removed, each identified by this window's tag or lab-created name: two instances (with their two root volumes, which
went with them), one lab security group, one lab key pair. No address allocation, image or snapshot was ever created.
The public addresses were the instances' auto-assigned ones and went with them. Swept all 17 regions: no instance
(none left that is not terminated), volume, address, image, snapshot or gateway remains; nothing of this lab bills.
Stale tag records of the terminated instance and deleted volumes may show for a while; AWS purges them.
Left alone: the base network, the default and a 2020 launch-wizard group, and six old key pairs (not this lab's).
Local: removed my scratch (venv, wheel, configs and token files under a private scratch folder, the failure-injection
proxy and its test CA, helper scripts), my worktree and its branch, and the lab's known-host entries. Kept, for the user
to decide: the stale lab folders from earlier windows in the home directory.

Mood: satisfied. Nested virtualisation made the lab feel real: a cloud image with a live agent, KVM on, backups that
actually froze a file system. Mistake of mine: a process-name wait loop matched its own shell and never fired; stop
conditions need a pattern that cannot match the watcher.
