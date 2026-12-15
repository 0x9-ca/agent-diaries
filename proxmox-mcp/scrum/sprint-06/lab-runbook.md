# Sprint 6 lab runbook (T-267.1, T-267 re-check, caps gap check)

Author: live-lab engineer. Date written: 2026-12-15. Status: **ready to run once the manager gives the go; no node has been started and no cloud call has been made while writing this.**
Generic wording only: this folder is public. No addresses, hostnames, token ids, instance ids, account details, secret paths or flaw detail. Raw outputs stay in a private local folder; this repo and the diaries get shapes, counts and times only.

Sources read: `refinement.md`, `technical-plan.md` (section 7), `planning.md` (lab window), `RETRO_ACTIONS.md` (RA-19, RA-21, RA-24, RA-27 to RA-32), the Sprint 5 lab diaries (`s5-lab.md`, `s5-live.md`, `s5-live2.md`), `lab-ops.md`, the product's `PROXMOX_SETUP.md` section 14 and the live harness README, and the names (not the contents) of the private Sprint 5 scripts.

## 1. Purpose and approval record

| Item | Entry |
|------|-------|
| Why | (1) T-267.1: a table that says whether the free-number read `GET /cluster/nextid` with `vmid` answers for a taken number of either guest kind, what a token with no extra privilege gets, how a hidden guest of each kind differs from a free number, what the failure shape is, and which privilege is needed. (2) T-267 re-check: the built clone pre-check against the nodes, visible and hidden cross-kind cases. (3) Caps gap check (block 0): the fields the T-256.2a note needs that the Sprint 5 schema table does not cover, read against the live API description, at no extra hours |
| Approved by | The user, 2026-12-15, decision D-D, relayed by the manager. Scope as approved: one window, one PVE 8.4 single node and one PVE 9.3 single node, 8 node-hours expected, hard stop 9, torn down and swept the same day. Nothing else costs money |
| Not covered by the approval | A second window, a third node, a cluster or HA, nested virtualisation, an address allocation, an image or snapshot, anything that outlives the day. Any of these needs the user's fresh approval (RA-31) |
| Owner | One live agent (the live lead) on the nodes; Security (S1) watching and owning the ruling; D2 (T-267 developer) on standby for fixtures |
| What the window does not decide | The live lead records facts. The go or no-go ruling for T-267 is Security's, written in `sprint-06/` (RA-33: any "before the tag" item goes on the release checklist with an owner) |
| Backlog IDs | None created by this runbook (RA-28). T-267.1 and T-267 are the plan's own IDs |

## 2. Rules for the whole window

- Node type is named first in every table, report line and commit (RA-19): "PVE 8.4, single node" or "PVE 9.3, single node", with the exact `pveversion` recorded once per node.
- **One commit per block** (RA-19): block 0, block A, block B, then a teardown-and-ledger commit. Each commit holds only that block's generic table. Table rows go to the "Sprint 6 live window" section of `docs/TEST_REPORT.md` on the live lead's own branch (cut from `sprint-6`; name given in that task; commit, never push); the diary section goes to `diaries/live-lab/` and is pushed after each block.
- **The lab restores what it changes.** Before the first block each node gets a baseline fingerprint (guest list of each kind, pool and member list, user, token and ACL listing, role list, storage configuration, `datacenter.cfg`, service states, each hashed). After each block the fingerprint is taken again and must equal the baseline plus only that block's intended additions; every throwaway object is removed (the name is checked before each delete) and the diff is empty before the next block. A fingerprint that differs is a finding, written down, not tidied silently.
- Shell: scripts are written and syntax-checked before the first node is started (cost: scripting time is free, node time is not). `set -u`, no pipe into `head` under `pipefail` (Sprint 4 lesson), literal absolute paths for any `rm -rf` (a variable path is refused), no `cd` into a downloaded folder.
- Secrets: token secrets are written once, from the `pveum ... --output-format json` output, into a 0600 file on the node (or the local private folder) by a small local writer; the shell never prints them. Requests read the header from the file. The CA file is `chmod`ed before the first `token import` (the CLI refuses a group-writable CA and the piped secret is then lost). Config folders that hold secrets live in the local private folder, never under `/tmp` (the CLI refuses a CA there). TLS verification stays on: the node certificate is re-issued from the node CA with the public address as a name, as in Sprint 5.
- No guest is ever started. The T-267 questions are about numbers and permissions, so every guest is created stopped, with 64 MB of memory and a 1 GB disk, and nested virtualisation stays off (it is out of the approval).
- A refused or blocked command is not retried another way (RA-21): report it.
- All throwaway objects carry the `qs6` name prefix; throwaway guest numbers sit in 9200 to 9399 (previous windows used 9100 to 9199).
- Gate runs (`make check`) are not part of the window. If the live lead edits the repo (table rows, an opt-in live test), the full gate is run only at hand-off, in the foreground, with its rc line read (RA-27).

## 3. Preparation (free, before any node starts)

Do all of this first; the window should be one pass.

1. Confirm the approval record above is in the manager's hand-off, and that Security (S1) and D2 are reachable for the window. Read `sprint-06/` for the T-256.2a note (block 0 reads its caps table if it exists) and for any Security design note on T-267.
2. Ask the manager for the T-267 build: the branch name and sha that block B will test, or confirm that D2 will deliver one before the end of block A. Without a built branch block B does not run (see decision point DP3).
3. Local tooling check, read-only: the cloud CLI can call the identity and region listing calls; **do not copy the account identifier anywhere**. Note the region listing and its count (Sprint 5 swept 17).
4. Write, then syntax-check (`bash -n`, a dry run against a local temporary folder) the scripts named below. They live in the private local folder, not in a repo.

| Script | Does |
|--------|------|
| `s6-lib.sh` | helpers: `api` (token request from a secret file, TLS on, status and body class only), `upid`, `twait` (refuses an empty task id; capped), `tlog` |
| `s6-build.sh` | node build from the stock image: vendor repository, install, node certificate with the public address, directory storages, pool, throwaway guests, roles, tokens, ACLs |
| `s6-fp.sh` | baseline fingerprint and diff |
| `s6-b0.sh` | block 0 schema query (the Sprint 5 `apidoc` query script as a model: loads the API description JSON and prints type, format, `maxLength`, `pattern`, bounds per field) |
| `s6-a.sh` | block A cases and the table printer |
| `s6-b.sh` | block B cases, access-log counters |
| `s6-clean.sh` | per-block restore; removes by name check |
| `s6-sweep.sh` | the read-only region sweep (section 9) |

5. Pre-declare the guest layout (numbers are all inside 9200 to 9399; the product's `allowed_vmids` for block B is `9200-9299`; the token's pool is `qs6-pool`):

| Role in tests | Kind | Number | In pool | In allowed range |
|---------------|------|--------|---------|------------------|
| Visible VM (taken) | VM | 9201 | yes | yes |
| Visible container (taken) | CT | 9202 | yes | yes |
| Clone source VM (stopped) | VM | 9205 | yes | yes |
| Clone source container (stopped) | CT | 9206 | yes | yes |
| Hidden VM (taken) | VM | 9211 | no | yes |
| Hidden container (taken) | CT | 9212 | no | yes |
| Free number, in range | none | 9221, 9222 | n/a | yes |
| Taken, out of range (hidden) | VM | 9301 | no | no |
| Free number, out of range | none | 9321 | n/a | no |

"Hidden" means: the guest exists, the token has no privilege on its path (outside the pool, no `/vms/<id>` grant), as in the Sprint 5 window. A container template is needed for the containers: download one from the vendor appliance index on each node during the build.

6. Plan the ledger and checkpoints (section 8) and write the start of the ledger in the diary before launching.

## 4. Build (both nodes in parallel, ledger starts at launch)

Procedure as in the Sprint 5 final window, recorded here so nothing is rediscovered:

- Launch time is the ledger start. One instance per version from the stock Debian image (12 for PVE 8.4, 13 for PVE 9.3), the smallest size that built Proxmox cleanly in Sprint 5 (an 8th-generation Intel size; **nested virtualisation off**), root volume set to **delete on termination** (Sprint 5 lesson: two volumes needed manual deletion), tags on the instance and volume `s6-lab` plus the date, an explicit subnet of the base network (instance launch needs one when there is no default network), a lab-only security group that allows the SSH and web-API ports from the live lead's own address only (a single-address rule, never open to the world), a lab-only key pair. The size is not offered in every zone: pick a zone that offers it before launching both.
- Install Proxmox VE from the vendor no-subscription repository on each node. Set the `grub-pc` install device in debconf first on the cloud image (else the kernel step fails). Make sure `/run/network` exists before `ifreload` (ifupdown2 lesson). The host name must resolve to the node's private address.
- Re-issue the node certificate from the node CA with the public address as a name; copy the CA out and `chmod` it.
- Lab content: one pool `qs6-pool`; a directory storage `qs6-dir` (content images and rootdir, the clone target) and `local`; the guests in the table above (created stopped); the throwaway user and the tokens listed below, roles from `PROXMOX_SETUP.md` sections 4 and 14 (reuse the product's role names, invent none: Sprint 5 flagged an invented role name).
- No guest network, no cluster, no HA, no second storage type.
- Tokens, all privilege-separated, secrets stored as described in section 2:

| Token | Holds | Used for |
|-------|-------|----------|
| `none` | no ACL at all | the "no privilege" baseline of block A |
| `clone-blind` | destructive-tier guest roles plus the clone roles on the pool, `MCPBackupStorage` and `MCPStorageAudit` on the target storage; **no** node audit | the clone token as `PROXMOX_SETUP.md` section 14 gives it, without the node line |
| `clone-sighted` | the same plus `MCPNodeAudit` on the node | the clone token with the recommended node grant |
| `read` (optional) | read-tier roles on the pool | the lowest product tier, only if time allows |

- Record the exact `pveversion`, take the baseline fingerprint, record the ledger line "build done" with the time.

Build exit check (decision point DP1): `doctor --online` style read works for `clone-sighted`; baseline fingerprint stored; both nodes healthy. If a node is not healthy 45 minutes after launch, stop and report to the manager with the running node-hours before spending more.

## 5. Block 0: caps gap check against the live schema (target 15 minutes, no extra hours)

Goal: for every field the T-256.2a note must give a cap for, show what the live API description and the node's own format checks say on PVE 8.4 and PVE 9.3, so that "no valid value is clipped" (T-246 condition 3) can be decided.

Field list, in this order:
1. If `sprint-06/` holds the signed T-256.2a note, use the field list of its caps table verbatim.
2. Otherwise start from the Sprint 5 table (the private Sprint 5 query output, `lim` and `lim2`, and the `apidoc` query list) and add what the T-246 table names but the Sprint 5 query list did not query. The Sprint 5 list covered: node, snapname, pool id, task upid, task id, task user, task type, vmid, volume, volid, storage, guest name, hostname, tags, NIC name and bridge, host interface, user id, token id, lock. **Gap candidates to check now**: guest config labels (`agent`, `arch`, `bios`, `boot`, `bootdisk`, `cpu`, `machine`, `ostype`, `scsihw`, `startup`, `vga`, `features`, `digest`, `description` if returned), status labels (`status`, `qmpstatus`, `running-machine`, `running-qemu`, `lock`), storage content `format`, `content`, `ctime`, storage record `type`, `content`, `plugintype`, `status`, the snapshot `parent`, the pending-change setting names, and the cluster and node status names and version strings. The manager or Security may add rows; the rule is "one row per field named in the note".
3. Always add these three, because the Sprint 6 stories depend on them:
   - `GET /cluster/nextid`: parameter `vmid` (type, minimum, maximum, optional), return type, and the **permission text** in the API description (it predicts block A's privilege answer; record it before block A runs so the prediction is on record).
   - Tags: the accepted character class and any count or length bound (the plan's tag class filter is `[a-z0-9_][a-z0-9_.+-]*` with 16 by 32 caps; no valid Proxmox value may be cut). Try as root: one tag of 32, 33 and 64 characters; 16, 17 and 40 tags; a tag with a character outside the class (expect a refusal), each on a throwaway guest, restoring the tag value afterwards.
   - NIC `name=` key and bridge name (the guest-NIC field): maximum length the format accepts. No guest network is configured; the check reads the format description and, where needed, sets and clears the line on a throwaway container with the bridge present (a bridge may need to exist: create and remove a throwaway one only if the fingerprint diff will then be empty).

Method per field (as in Sprint 5, ordered by cost):
1. Read the API description from the node (the web port serves the API viewer data without login; if that route is closed, read the file the documentation package installs on the node; confirm which on the first fetch). Pull the entry for the path and print only `type`, `format`, `maxLength`, `minLength`, `pattern`, `minimum`, `maximum`, enum values and `optional`.
2. Where the schema has no limit, find what the node accepts: set increasing lengths as root on a throwaway guest (or read the maximum seen in existing data), 64, 128, 256, 300, 512 for strings; record accepted or refused (status class only), then restore.
3. Write one row per field and version: schema limit (or "none"), longest accepted, character class, **differs between 8.4 and 9.3 (yes/no)**, and whether the proposed cap in the T-256.2a note is at or above it (a proposed cap below a value Proxmox accepts is a gap, listed for Security; the live lead does not choose caps).

Output: one table titled "Block 0, caps gap check", node type named first per column, committed alone. A short list of "fields with no schema limit" and "caps below an accepted value" at the top. Restore all changes (fingerprint diff empty).

## 6. Block A: the T-267.1 table (target 1 hour)

Goal: answer, per PVE version, with the node type named first:
- A1. Does `GET /cluster/nextid` with `vmid` answer for a taken number of **either kind** (VM and container)?
- A2. What does a token with no extra privilege get, for each case below?
- A3. How does a hidden guest of each kind differ from a free number, for that token?
- A4. What is the failure shape: the exact class of status, body and reason for "taken", "free", "permission denied", "bad token", "unreachable"?
- A5. Which privilege (if any) is required?

Identities: root (local `pvesh` on the node, the ground truth), `none`, `clone-blind`, `clone-sighted`, and `read` if built. Every token request goes over HTTPS to the node with the CA, from the node itself or from the live lead's machine, with `vmid` always present except in the one labelled control row.

Cases (each repeated three times to see whether the answer is stable; one row per case and identity):

| Id | Case | Number |
|----|------|--------|
| C1 | taken, visible VM | 9201 |
| C2 | taken, visible container | 9202 |
| C3 | taken, hidden VM | 9211 |
| C4 | taken, hidden container | 9212 |
| C5 | free, in range | 9221 |
| C6 | free, out of range | 9321 |
| C7 | taken, out of range, hidden VM | 9301 |
| C8 | just created: read the moment the create task ends | new throwaway VM and container |
| C9 | just destroyed: read the moment the destroy task ends | the same two |
| C10 | out of the schema range (below the minimum, above the maximum) | two values |
| C11 | taken, template VM (a template is still a VM) | one throwaway template |
| F1 | wrong token secret | any |
| F2 | token removed after the request path was prepared | any |
| F3 | web service stopped for the call (connection refused), then started again; the service state is in the fingerprint | any |
| Ctl | **control, root only, via `pvesh`, never through the product**: the same call without `vmid`, to document that Proxmox then chooses a number (the reason the product must never send it) | n/a |

Record per row, as class and not as text: HTTP status class and code, body class (`data` is the same integer / `data` is null / `data` is a number different from the input / an errors object / a message string / empty), the reason class from a fixed vocabulary (`none`, `already exists`, `verification failed`, `permission check failed`, `other`) and whether the answer is identical across the three repeats. Verbatim reason text stays in the private raw folder and goes to Security in the manager report (as in Sprint 5), not into the repo.

Derived columns (the table headings the plan asks for):
- **Answers for either kind: yes/no** per version (C1 to C4 for root and for each token).
- **No-privilege answer** (identity `none` and `clone-blind` against C1 to C7).
- **Hidden versus free: distinguishable yes/no** (compare C3 and C4 with C5 and C6 per identity).
- **Failure shape**: the status and body class pair for taken, for free, for permission denied, for each of F1 to F3. State whether "taken" can be told from "read failed" by status alone (the plan says the shape recorded here fixes the product's mapping).
- **Privilege required**: first the permission text recorded in block 0; then observed. If `none` gets the same answers as root, the answer is "none beyond a valid token". If it differs, find the single privilege that changes the answer: on the throwaway `none` token grant, one at a time and each time on the narrowest path that Proxmox's permission text names, then revoke it, and record it. Never grant on `/` or `/vms`.
- **Differs between 8.4 and 9.3: yes/no**, per row.
- **Side effects**: after all rows, the fingerprint and the task list show no new task, no reserved number and no changed state; the control row shows whether the no-`vmid` call changes anything (it is run last, on root).

Decision rule offered to Security (it writes the ruling, not the live lead):

| Outcome of the table | Reading |
|----------------------|---------|
| Both versions: taken answered distinctly for both kinds, for `none` or at least `clone-blind` and `clone-sighted`; free distinguishable; "taken" separable from failures by status and body class | Go for the T-267 design as planned; D2 fills the fixtures from this table |
| Hidden guest of a kind reads as free for the clone token | The endpoint cannot see it: T-267 does not close the residual; ruling and re-plan |
| The endpoint needs a privilege the clone token lacks and the product must not grant | Ruling: decline or re-plan (a grant is a policy decision, not a lab one) |
| Shapes differ by version in a way the product cannot separate | The T-267 estimate grows (3 to 5) or the mapping is declined |

At the end of the block: restore (throwaway guests, the `read` token, any granted privilege, the stopped and restarted service), fingerprint diff empty, commit "Block A" alone, push the diary section, send the table to S1 and D2 through the manager. **Decision point DP2**: if Security's reading is "no-go" or "re-plan", skip block B and go to teardown; that saves about one and a half node-hours.

## 7. Block B: re-check of the built T-267 against the nodes (target 45 minutes)

Input: the branch name and sha of the built T-267 (merge held until Block A). The live lead does not edit the branch.

Procedure:
1. Build a wheel from that sha in a throwaway virtual environment inside the private local folder (export the commit with `git archive` into a new empty folder, build there, install into a new venv). Do not run from the repo's own worktree. Record the sha in the table.
2. Use the product's own commands on the node's address: `token import` for `clone-blind` and `clone-sighted`, `doctor --online`, then the stdio server driven by the live harness client (the repo's `tests/integration/live` support code, or a small scratch MCP client). Configs live in the private local folder, with `clone_tools = true`, `allowed_storages = ["qs6-dir"]`, and the two flows below.
3. **Two protocol flows (RA-32)**: run every row under both server configs: flow P with `allowed_pools = ["qs6-pool"]` (the policy renews the source check before the handler) and flow R with `allowed_vmids = ["9200-9299"]` and no pools (nothing renews). A refusal row that passes in only one flow is a finding.
4. For each row, collect: the tool answer class and text (the text is the fixed `target_not_allowed` text or not), the number of requests that reached the node for the clone path (from the node's web access log, counts by method and status, for the token's own lines), the product's audit line for the call (checked for any Proxmox text), whether anything was created, and the fingerprint diff.

Rows (each on node type PVE 8.4 and PVE 9.3, both flows, both tokens where it matters):

| Id | Source | Target number | Expected (from the T-267 acceptance text) |
|----|--------|---------------|-------------------------------------------|
| B1 | VM 9205 | free in range 9221 | the clone is created; exactly one `nextid` read with `vmid` then one clone request; the new guest is removed afterwards |
| B2 | container 9206 | free in range 9222 | same, for a container |
| B3 | VM 9205 | visible VM 9201 | `target_not_allowed`, fixed text, no clone request, nothing created |
| B4 | VM 9205 | visible container 9202 (cross-kind, visible) | same |
| B5 | container 9206 | visible VM 9201 (cross-kind, visible) | same |
| B6 | VM 9205 | hidden VM 9211 | same text as B3 |
| B7 | **VM 9205** | **hidden container 9212 (the hidden cross-kind residual of Sprint 5)** | same fixed text, **no clone request, no disk copy, nothing created**; this is the row the story exists for |
| B8 | container 9206 | hidden VM 9211 | same text |
| B9 | container 9206 | hidden container 9212 | same text |
| B10 | VM 9205 | out of range 9321 and taken out of range 9301 | the existing range refusal, same text, no read at all (the range check comes first) |
| B11 | any | the source's own number | existing refusal, no read |
| B12 | VM 9205 | free in range, with the read made to fail: (a) `clone-blind` or `none` if Block A found a privilege that withholds the answer, (b) the token removed on the node after the server started, (c) the node's web service stopped for the call and started again | `upstream_error` (never a go-ahead); no clone request; the fixed refusal text is **not** used for a failed read |
| B13 | VM 9205 | every call above | every `nextid` request line in the access log carries `vmid=` (zero without); the order is confirmation answer, renewed source check, read, then clone request |

Comparisons recorded as one line each: the answer text of B3, B6, B7, B8, B9 and B10 is byte-identical (the single-answer claim in the docs); the audit lines of the refusals hold no Proxmox text; `clone-blind` and `clone-sighted` give the same answers (only the `busy_check_unavailable` warning differs, as in Sprint 5).

Evidence kept: counts and classes only in the repo; raw logs in the private folder; after the block, delete the guests B1 and B2 created, fingerprint diff empty, commit "Block B" alone with the sha tested in the heading.

## 8. Ledger and checkpoints

Node-hours = for each node, from its instance launch time to its terminate request, both read from the cloud's own timestamps (launch time; the terminate call time from the CLI output and the instance's state transition time), summed, rounded up to 0.05. The ledger lives in the diary and is updated at every block boundary, every checkpoint and every pause. The public address and the instance's other hourly costs ride on these hours; there is nothing else to meter because nothing else is created.

| Node type | Launch (UTC) | Build done | Block 0 | Block A | Hand-off wait | Block B | Terminate requested | Node-hours |
|-----------|--------------|------------|---------|---------|---------------|---------|---------------------|-----------|
| PVE 8.4, single node | | | start / stop | start / stop | start / stop | start / stop | | |
| PVE 9.3, single node | | | start / stop | start / stop | start / stop | start / stop | | |
| Total | | | | | | | | **expected 8.0, hard stop 9.0** |

Plan per node, minutes after launch (both nodes in parallel; 4.0 hours each is 8.0 node-hours):

| From | To | What |
|------|----|------|
| 0:00 | 1:15 | build (DP1 at 0:45 if not healthy) |
| 1:15 | 1:30 | baseline fingerprint, block 0 |
| 1:30 | 2:30 | block A |
| 2:30 | 3:00 | hand-off buffer: tables to S1 and D2, built branch delivered (DP2, DP3) |
| 3:00 | 3:45 | block B |
| 3:45 | 4:00 | teardown (section 9); terminate requested no later than 4:00 |

Checkpoints (node-hours summed over both nodes, written in the diary each time):
- **6.0** (wall 3:00): if block A is not committed, drop the optional rows (the `read` token, C11, tag counts in block 0) and report to the manager.
- **8.0** (wall 4:00): no new work starts. Teardown starts now, whatever is unfinished is reported as not done.
- **8.5** (wall 4:15): the terminate calls are made now if they were not.
- **9.0** (wall 4:30): the **hard stop**. Terminate is requested by here without exception. If it cannot be (blocked, see section 10), report at once with the running figure.

DP3: if the built T-267 sha has not arrived 30 minutes after block A ends, do not wait for it with the meter running: report, then tear down and defer block B; a second window is the user's decision (RA-31). The manager chooses between waiting a bounded time and deferring; the default is to defer.

Record in the same ledger the instance's size, volume size and count, to make the cost reconstructable by the user from the cloud's billing view. Actual node-hours go into `TEST_REPORT.md` and the review (planned versus held, RA-31).

## 9. Teardown and sweep (same day, before the diary is closed)

1. Local first: stop any local harness, remove the throwaway venv, wheel, configs, audit logs, token files and the lab key file from the private local folder (literal paths).
2. Remove, each identified by this window's tag or lab-created name and never by a bare listing: both instances (terminate), their root volumes (confirm gone; delete any that remain, which is why delete-on-termination is set at launch), the lab security group (revoke its own self-reference rule first if it has one, after the network interfaces are gone), the lab key pair. Nothing else should exist: no address allocation, image, snapshot, NAT gateway or extra volume is created in this window.
3. Sweep **every region the account has enabled** (Sprint 5: 17; record the count again): for each, list instances in all states, volumes, address allocations, snapshots and images owned by the account, security groups and key pairs carrying the lab tag or name, internet and NAT gateways, network interfaces left over. The sweep calls are all read-only. Pass criterion: no instance (except terminated ones that are about to vanish), no volume, no address, no snapshot, no image, no gateway of this lab anywhere, and no group or key of this lab. Things that predate the lab (the base network, default groups, old key pairs) are listed as "left alone", never touched.
4. Write the final ledger, the sweep result (count of regions, what was found, what was removed, what was left alone and why), and the teardown commit.
5. Send the manager: node types, hours (planned 8.0, hard stop 9.0, actual), blocks done and not done, tables, the sha tested, anything not verified.

AWS calls teardown needs, by kind:

| Kind | Calls (class) | Notes |
|------|---------------|-------|
| **Destructive (may be blocked by auto mode)** | terminate instances; delete volume (only if one remains); revoke a security group rule (the self-reference rule); delete security group; delete key pair | The user approved the full teardown in D-D, so each call is made once, as the user's approved step |
| Non-destructive, used at build | describe regions, images, subnets, VPCs, instances; run instances (with tags and delete-on-termination); create security group; authorize one ingress rule for the live lead's own single address; create or import key pair; create tags; wait for instance state | none touches anything outside this lab |
| Read-only sweep | describe instances, volumes, addresses, snapshots, images, security groups, key pairs, internet gateways, NAT gateways, network interfaces, in every region | read-only |
| Not used, not approved | stop or start instances (a restart changes the public address and so the certificate), allocate or release addresses, create images or snapshots | If one of these seems needed, stop and ask |

## 10. If a teardown call is blocked

Auto mode treats AWS destructive subcommands scoped to this project's use as blocked unless the user asked for that specific action, and a check outside the live lead's control makes the final call. The approval of D-D covers the teardown, but the check can still deny a call. If it does:

1. **Do not route around it.** No other tool, SDK script, wrapper, console route or helper agent for the same effect, and no retry in another shape (RA-21).
2. Do the rest of the teardown (every call that is allowed, the local cleanup, the read-only sweep).
3. Report at once to the manager, as a blocker: which call class was denied, which resources remain (by this lab's tag, with identifiers given to the manager only in the hand-back, not in a repo or diary), the node-hours accrued so far and the rate they accrue at (one more node-hour per instance per hour while they run), and that the user's own session is needed to approve or run the call.
4. Whether to **stop** (not terminate) the instances meanwhile to halt compute charges is the manager's or the user's decision; a stop is a different action and is not taken unprompted. Say in the report that a stop halts compute but leaves volumes billing and changes the public address.
5. The `pveum user delete` call that removes the throwaway user is also on the blocked list unless it only cancels this session's own setup; make one call per node at most, and if it is denied, leave the user (the node is terminated anyway) and report it. Throwaway tokens, ACLs and roles are removed with the commands for those objects.

## 11. Output files and who gets what

| Output | Goes to | When |
|--------|---------|------|
| Block 0 table | `docs/TEST_REPORT.md` section on the live lead's branch; to S1 for the T-256.2a note; to the PM for the caps table of T-256.2b | after block 0 |
| Block A table | same file, one commit; to S1 (ruling) and D2 (fixtures); raw reasons to Security through the manager | after block A |
| Block B table with the tested sha | same file, one commit; to S1 and the integrator | after block B |
| Ledger, teardown and sweep | the final commit; the diary; the manager's hand-back | at the end |
| Diary | `diaries/live-lab/s6-lab-runbook.md` (this runbook's diary; the window gets its own diary file when it runs) | each block |
| `VELOCITY` and review inputs | planned versus held, node-hours | to the SM through the manager |

## 12. What was not verified when this was written

- No node was started and no cloud call was made; every time in section 8 is a plan, not a measurement. The 4-hour per-node figure is the PM's; the minute split is the live lead's estimate from the Sprint 5 diaries, which did not record durations.
- The route for the API description (web port without login versus the documentation package's file on the node) is expected to work as in Sprint 5 but is confirmed only on the first fetch.
- The T-256.2a note did not exist when this was written, so block 0's field list is the Sprint 5 table plus the gap candidates in section 5; it must be re-read against the note on the day.
- Whether the `nextid` answer depends on a datacenter next-id range setting or on a privilege is read in block 0 and measured in block A; nothing here assumes it. If the API description suggests a range setting changes the answer for a given `vmid`, add one row that sets it and restores it.
- That the live harness client still drives the T-267 branch is unknown until D2's branch exists; the fallback is a small scratch MCP client.
- The cost per node-hour is not stated here (no billing data was read); the ledger counts hours as the user approved them.
