# s5-lab diary (live-lab agent, Sprint 5)

Generic wording only; this repo is public. No addresses, ids, tokens or flaw detail. Node types are named first (RA-19).
Lab-only work; the user approved the extra nodes and the full teardown.

## Block 1: setup (2026-12-15)

- Inventory: two stopped lab nodes (PVE 8.4 and PVE 9.3), a lab-only security group, a key pair, two address
  allocations, two rebuild images with their snapshots. The base network (VPC, subnets, gateway) and the other
  security groups and key pairs predate the lab and are not the lab's; they were not touched.
- Started both nodes. The lab address files needed no refresh: the public addresses are fixed allocations.
- Built one extra node per version (PVE 9.3 and PVE 8.4) from the lab's own rebuild image, renamed each, emptied its
  guest list, joined it into a two-node cluster with the original node of the same version.
- Lessons: (1) `pvecm create --link0` needs an IPv4 address; a host-name lookup gave a link-local IPv6 address and the
  join failed on the second node. (2) On a Proxmox node root's `authorized_keys` is a symlink into the cluster file
  system; when the cluster service does not start ssh is locked out. Before a join, replace it with a real file.
  (3) Nodes launched from the image had no nested virtualisation; HA test VMs run with KVM disabled.
  (4) A helper that waits for a task must refuse an empty task id, or it loops until its cap.

## Block 2: backup-create checks (T-252), both versions

Single nodes, a throw-away token that held only the backup pair plus audit roles. Throw-away guests and storages
carry a `qs5` name. Answers are in the report. Facts of note: task type `vzdump`, ID is the VMID for a single guest and
empty for a list; a stopped VM is backed up in stop mode; a container on a directory root disk falls back to suspend
mode; a failed backup leaves only its log file; `remove=0` never prunes (the job fails when the storage limit is
reached) while the default lets the token prune; the token can also start list, `all` and pool jobs if the
request carries them; a second backup queues on a node-wide lock instead of failing.

## Block 3: clone checks (T-251), both versions

Clone needs VM.Clone on the source, VM.Allocate on the pool, Datastore.AllocateSpace on the storage, and SDN.Use on
the bridge when the source has a NIC. Pool.Allocate and VM.Config.* were not needed. Task types `qmclone` and
`vzclone`; the ID is the source VMID, never the new one. A stopped or failed clone is cleaned up by Proxmox. The copy
keeps start-at-boot, tags, protection and description; a container copy keeps the source host name when none is given.

## Block 4: HA checks, both versions (two-node clusters)

Real triggers: the API forks `hastart`, `hastop` and `hamigrate` for HA-managed guests (ID is the VMID, user is the
caller). `ha-manager migrate` or `crm-command relocate` from the command line fork no `ha*` task; the cluster does the
work with `qmigrate`/`vzmigrate` plus a stop and a start. `harelocate` appears nowhere in the Proxmox sources on
either version; `hashutdown` is only a label in the web UI, nothing forks it. A node reboot gives `stopall` (node
level) and per-guest shutdown tasks. Gotcha: rebooting one node of a two-node cluster reset the other node when it
was the HA master (quorum lost, watchdog).

## Block 5: schema limits (T-256 condition 3), both versions

Read from the API description and from the node's own format checks, then tried with real values. Table is in the report.

## Block 6: teardown (2026-12-15)

Removed, each named by its lab tag or lab-created name: four instances (two original, two extra), their four root
volumes (two needed explicit deletion because delete-on-termination was off), two address allocations, two rebuild
images and their two snapshots, the lab security group (after revoking its own self-reference rule), and the lab key
pair. Checked all regions: no instance, volume, address, image, snapshot or gateway remains; nothing lab-related is
billing. Left alone because they predate the lab or cannot be tied to it: the base network, the default and a
2020 launch-wizard group, and six old key pairs. Local files kept (stale now): the lab node folders and token
folders in the home directory; the user may delete them.

Mood: tidy and a little tired. The two-node reboot taking down the other node was a good reminder that a two-node
cluster has no spare vote.
