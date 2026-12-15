# Live-check request: HA task types (T-250) and PVE 9 snapshot state (T-244)

To: Security's live agent (via the manager). Nodes: one PVE 8 and one PVE 9 lab node,
on demand. Name the node type first. A single node cannot run HA failover, so use a
small lab cluster (or a node where HA can be enabled for one guest). Record no
addresses, hostnames, token ids or secrets.

## Setup
- One test guest (a VM, then a container) added to HA, with an `allowed_pools` pool
  and an `allowed_vmids` list that include it. Read tier plus lifecycle tier tokens.

## Task types to trigger on the HA-managed guest, on PVE 8 and on PVE 9
For each, record the exact task type string Proxmox shows in the UPID, then the
server's behaviour:
1. `hastart`: set the HA request state to started.
2. `hastop`: set the HA request state to stopped.
3. `hamigrate`: HA migrate to another node (needs two nodes).
4. `harelocate`: HA relocate.
5. `hashutdown`: shut down or reboot a node that holds an HA guest (only if safe on
   the lab; otherwise skip and say so).
Also note any other `ha*` type that appears.

## What to record per type and version
- The type string and the ID part of the UPID (is it the VMID or something else).
- `pve_list_tasks` with the pool and VMID allowlists set: is the task listed?
- `pve_get_task_status` and `pve_get_task_log` by UPID: allowed or `target_not_allowed`?
- `pve_stop_task` on a running one, if one can be caught: refused as expected?
- Verdict per row of the table in docs/TOOLS.md ("HA task types"): matches or differs.
  A difference is a finding for Security (validation.py `_GUEST_TASK_TYPE`).

## T-244 piggyback, PVE 9 only
On a VM with no OS agent: reboot it with `pve_reboot_vm`, leave the reboot pending,
then take `pve_create_snapshot` with `wait: true`. Record: does the snapshot task end
with an error exit status while the tool still returns a normal result? Record yes/no
and the exit text class only.

## Answer format
A short table (type, version, listed, readable by ID, stoppable, matches doc yes/no).
The docs agent then changes the "Live check" cells from `pending` to `confirmed`.
