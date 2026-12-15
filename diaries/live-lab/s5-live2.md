# s5-live2 diary (live-lab agent, Sprint 5 final short window)

Generic wording only; this repo is public. No addresses, ids, tokens or flaw detail (that goes to the private notes).
Node types are named first (RA-19). The user approved this window and its full teardown. Code under test: branch
`sprint-5` at fa9ed27, built as a wheel in a throw-away venv from my own detached worktree; every check ran through
the product's own commands (token import, doctor, the stdio server) against two disposable nodes only.

## Block 1: build and setup (2026-12-15)

- Two single nodes from stock Debian images (12 and 13) on 8th-generation Intel instances with nested virtualisation
  on, Proxmox VE from the vendor no-subscription repository: PVE 8.4.21 and PVE 9.3.1. Node certificate re-issued from
  the node CA with the public address as a name; TLS verification stayed on throughout.
- Lab content per node: pool, two directory storages (guest disks; backup only), stopped VM, template, a VM and a
  container outside the pool but inside the VMID range, a spare VM and a container in the pool. No guest network.
- Four throw-away tokens per node via `token import --from pveum-json`: backup token without and with Sys.Audit on
  the node (tier lifecycle, backup_tools), clone token without and with it (tier destructive, clone_tools).
- Lessons: with no default network in the account, instance launch needs an explicit subnet, and the instance type is
  not offered in every zone. `token import` refuses a CA file that is group-writable and the piped secret is then lost;
  chmod before the first import. A vzdump hook script that sleeps holds a list job open without touching the storage.

## Block 2: check 1, backup probe (BUG 1), PVE 8.4 and PVE 9.3 (same result)

- Token without Sys.Audit on the node: status read answers 403; `pve_create_backup` refuses `backup_check_blind`;
  the node's access log shows only reads for that token (status 403 last), no POST to the backup path. Doctor shows
  the BACKUP_NODE_AUDIT_MISSING warning (D-18) and D-19 lists `pve_create_backup`.
- Token with Sys.Audit: status 200, backup of a stopped VM succeeds.
- Root-owned list job running: the blind token sees no running rows (own tasks only) and is refused, nothing
  queued; the sighted token sees the job and gets `backup_busy`.
- Clone with the blind token: the call works and carries only `busy_check_unavailable`.

## Block 3: check 2, clone onto a number the token cannot see (BUG 2), PVE 8.4 and PVE 9.3 (same result)

- Container onto a hidden container number, and VM onto a hidden VM number, both give HTTP 500 whose reason holds the
  phrase and the number; the product answers `target_not_allowed` with the same text as an out-of-range number, one
  POST, nothing created, audit line holds no Proxmox text. Verbatim reasons are in the report to the manager.
- One more observation (detail in private notes): a cross-kind case that Proxmox does not refuse synchronously.

## Block 4: check 3, smoke, PVE 8.4 and PVE 9.3

Backup of a stopped VM and clone of a template succeed with the merged build, no warnings with the sighted tokens.

## Block 5: teardown (2026-12-15)

Removed, each identified by this window's tag or lab-created name: two instances (their two root volumes went with
them), one lab security group, one lab key pair. No address allocation, image or snapshot was created. Swept all 17
regions: no instance, volume, address, snapshot, image or gateway remains, and no group or key of this lab; nothing of
this lab bills. Left alone: the base network, the default and a 2020 launch-wizard group, six old key pairs.
Local: removed my worktree, venv, wheel, configs, token files, audit logs and the lab key. Kept for the user to decide:
the stale lab folders from earlier windows in the home directory.

Mood: efficient. The probe and the refusal behaved exactly as ruled, which is the pleasant kind of live check.
