# s6-live diary (live-lab agent "Dara", Sprint 6 window)

Generic wording only; this repo is public. No addresses, hostnames, token ids, instance ids, account details, local paths or flaw detail.
Node type is named first everywhere (RA-19): "PVE 8.4, single node" (8.4.21) and "PVE 9.3, single node" (9.3.1).
Approval: the user, decision D-D, 2026-12-15: one window, one node of each version, 8 node-hours expected, hard stop 9, torn down and swept the same day.
Raw outputs, the fixtures-ready answer set for the T-267 developer and the scripts stay in the private local folder, not here.

## What I read first

The runbook (my own, written earlier today), the manager hand-off, the Sprint 6 planning, technical plan and refinement, the signed T-256.2a note (it now exists, so block 0 used its caps table verbatim plus its section 10 list of facts to get), the product setup guide sections 4, 6, 10 and 14, the config docs for `token import`, and the live harness support code of the built T-267 branch (to drive the server with the same client library). No secret file was opened by me; token secrets were only ever piped from the node into the product's own `token import`, and read by name inside my request helper.

## Ledger (node-hours)

Instance: 2 vCPU, 4 GiB, 8th-generation Intel flex size, nested virtualisation off, one 30 GiB general-purpose root volume each (delete on termination), one zone of the default region, one lab-only security group (SSH and web API from one address only), one lab key pair. No address allocation, image or snapshot was created. Everything tagged with this window's tag.

| Node type | Launch (UTC) | Build done | Block 0 | Block A | Hand-off wait | Block B | Terminate requested | Node-hours |
|-----------|--------------|------------|---------|---------|---------------|---------|---------------------|-----------|
| PVE 8.4, single node | 23:41:41 | 23:48 (lab content and tokens 23:51) | 23:51 to 23:54 | 23:54 to 23:56 | none | 23:56 to 00:01 | 00:01:47 (+1 day) | 0.35 (20 min 06 s) |
| PVE 9.3, single node | 23:41:39 | 23:48 (lab content and tokens 23:51) | 23:51 to 23:54 | 23:54 to 23:56 | none | 23:56 to 00:01 | 00:01:47 (+1 day) | 0.35 (20 min 08 s) |
| Total | | | | | | | | **0.70** (planned 8.0, hard stop 9.0) |

Hours are read from the cloud's own launch times and the terminate call time, rounded up to 0.05 per node. The window ran past midnight UTC (started on the 15th, terminated at 00:01 on the 16th); it was one continuous session and nothing was left overnight.
Checkpoints at 6.0, 8.0, 8.5 and 9.0 were never near. Planned versus held (RA-31): 8.0 planned, 0.70 held. Why so low: no hand-off wait (see the decision point note below), everything scripted in advance on the free side, nothing ever started a guest, and the build took 7 minutes (the runbook had 75).

## Block 0, caps gap check (PVE 8.4, single node and PVE 9.3, single node)

Method: the API description of each node (served without login) was read for every field of the signed T-256.2a caps table; live probes ran as root on throwaway guests (named with the window prefix, removed afterwards); the node's own data was read for observed maxima. Both nodes answered identically unless a row says otherwise. Fingerprint after the block: one difference (a datacenter option file left with a single newline after the only option was deleted); written down here, put back to empty, diff empty. Throwaway guests and the temporary bridge were removed.

**Fields with no schema limit:** guest name (format only), tags (format only, no length, no count), NIC name and bridge (pattern only), config format strings (`agent`, `boot`, `cpu`, `vga`, `startup`, `features`), task `user`, storage content `content` and `format`, snapshot `name` and `parent` on the read paths, pool ID.

**Caps below an accepted value (listed for Security; the live lead does not choose caps):** guest name 64 (300 accepted), container host name 64 (255 accepted, the schema limit), tag length 32 (200 accepted), tag count 16 (40 accepted), NIC name 64 (200 accepted in the config), **`boot` 128 (a boot order of 20 devices is 135 characters, the maximum 31 disks is 212)** and **`cpu` 128 (151 with one CPU type, eight flags and the vendor and phys-bits keys)**. The last two are the case section 10.2(d) of the note describes ("a valid value above 128: the cap rises to cover it"). Everything measured is below 256.

| Field | Proposed cap | Schema limit | Longest accepted or observed | Class and charset | 8.4 vs 9.3 | Cap vs accepted |
|-------|--------------|--------------|------------------------------|-------------------|------------|-----------------|
| Guest name (QEMU) | 64 | format `dns-name`, no length | 300 (a single label over 63 refused) | DNS name | same | below (label clip, as designed) |
| Container host name | 64 | `maxLength` 255 | 255 (256 refused) | DNS name | same | below (label clip) |
| Tag, one item | 32 | none | 200 (33 and 64 accepted) | first `[A-Za-z0-9_]`, then also `.+-`; colon, slash, equals sign, leading hyphen and non-ASCII refused; `;` `,` and space separate | same | below |
| Tag count | 16 | none | 40 (16 and 17 accepted) | | same | below |
| Upper case in a tag (10.2a) | filter case-insensitive | `tag-style` has `case-sensitive` (default 0) | default style: stored lower-case; with `case-sensitive=1`: stored and read back as typed, on the config read and on the cluster resource list | | same | the filter is right; option put back |
| NIC `name` (container) | 64 | pattern only | 200 | `[-_.\w\d]+` | same | below |
| NIC `bridge` | 64 | pattern only (VM: bridge-ID format) | 15 (an existing bridge; longer names fail because the bridge must exist, not on format) | | same | not reachable above 15 here |
| Guest `status` | 32 | enum `stopped` or `running` on the status read; plain string on resource rows | 9 (resource rows) | | same | fine |
| `lock` | 32 | enum, longest 15 (`snapshot-delete`) | 15 | | 9.3 adds the value `import` (6) | fine |
| `qmpstatus`, `running-machine`, `running-qemu` | 32, 64, 64 | plain strings | **not measured** (no guest is ever started) | | | not verified |
| Config tokens `arch`, `bios`, `bootdisk`, `ostype`, `scsihw`, `cpulimit` | 32 | enums (longest `virtio-scsi-single`, 18), `bootdisk` pattern, `cpulimit` a bounded number | schema-bound | | `ostype` gains a default on 9.3 | fine |
| `agent` | 128 | format, keys differ | 65 (all 8.4 keys) | key=value list | 9.3 has more keys (not measured at its longest) | fine for 8.4; 9.3 not at its maximum |
| `boot` | 128 | format, no length | 79 (12 devices), 135 (20), **212 (31)** | `order=a;b;...` | same | **below** |
| `cpu` | 128 | format, no length | **151** | key=value list with a flag list | 9.3 adds two keys (not measured) | **below** |
| `machine` | 128 | format; the `type` key has `maxLength` 40 | 29 | | 9.3 adds `aw-bits` | fine |
| `vga` | 128 | format | 34 | | same | fine |
| `startup` (VM and container) | 128 | format | 25 | | same | fine |
| `features` (container) | 128 | format; the `mount` list is free | 83 (six keys, six file systems) | | same | fine at this size; a longer `mount` list is possible |
| Task `user` (list and status) | 128 | no limit | 7 for a task run by an API token (the status `user` is the bare user, the token name is not in it, 10.2b); longest in the lists 8 | | same | fine |
| Storage content `content` and `format` | 32 | not in the schema | content `images`, `rootdir`, `vztmpl`; format `raw`, `txz` | | same | fine |
| `digest` | 64 | `maxLength` 40 on both | 40 | hex | same | fine |
| Snapshot create name | 40 (identifier) | `maxLength` 40 | | | same | fine |
| Task `id` and `upid` | 128 and 256 (identifiers) | no limit | 41 and 97 on these nodes | | same | fine |
| Pool ID, node, volume ID | identifiers | no limit or format | not re-probed here (Sprint 5 results stand) | | | not re-measured |

Answers to the four facts the note asked for (10.2): (a) yes, upper case reads back upper case with `case-sensitive=1`, live on both versions; (b) the task status `user` carries no token part on either version; (c) tag counts 16, 17 and 40 and lengths 33 and 64 are all accepted, so the read caps are narrower than what Proxmox allows; (d) the longest config formats are above 128 for `boot` and `cpu`, see above.
Also recorded before block A ran, so the prediction is on record: the API description gives `GET /cluster/nextid` the permission text "user: all" on both versions (any valid login), `vmid` an integer from 100 to 999999999, optional, and the return type integer.
