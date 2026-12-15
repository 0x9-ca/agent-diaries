# T-256.2a Design note and decision: the clip half of output scoping

Date: 2026-12-15. Author: Security (Ines, Security Engineer). Status: **signed by Security**, with the three
points in section 10 that need an acknowledgement or a live fact. Binding on T-256.2b and T-256.1 unless the user
overrides.
Basis: `sprint-04/t246-output-scoping-design.md` (Option B, 7 conditions), the Sprint 5 identifier-half review
(rulings 1 to 8), the Sprint 5 lab block 5 (schema limits, probes L1 to L5 and M1 to M6, run on PVE 8.4.21 and
9.3.1), the API description of both versions, and the code at 1.2.0 (`dfabd93`): `output.py`,
`tools/_support.py` (`build_page`), `tools/_config_fields.py`, `validation.py`, `endpoints.py`, the output models.
User decisions applied: D-A marker only (no record-level `_truncated_fields`); D-B yes (an integer `dropped` on
list outputs).
Generic wording only: no attack text, no addresses, no finding detail. Records, not product docs.

## 1. Verdicts (short)

| # | Question | Verdict | Evidence |
|---|----------|---------|----------|
| 1 | `volid` | **Identifier. Never clipped.** The T-246 row "CLIP volid to 128" is void. Caps stay 256 (stored object) and 200 (backup), refuse over cap, row left out whole. | T-246 condition 2; shipped `VolidStr`, `BackupVolidStr`; no tool takes a `volid` as input, so the cap is a documented choice (section 3.3) |
| 2 | Task `id` | **Identifier, 128, never clipped, row left out whole.** The T-246 row "CLIP to 32" is void. | UPID grammar allows 128 in that field (`validation.py`); live: the longest id seen was 41 characters (a download task on PVE 8.4), so 32 would drop or cut real tasks; Sprint 5 ruling 2 |
| 3 | Pool | **Identifier, 64, never clipped.** Over the cap (or not a valid pool ID) the column is `null` and the row stays; the row is not dropped. The T-246 row "CLIP pool to 64" is void. | `_shown_pool` in `tools/cluster.py`; Sprint 5 ruling 4; live: Proxmox accepted pool IDs up to 300 characters (no schema limit), so a pool above 64 is valid upstream but cannot be named in `allowed_pools` (the `PoolId` input rule is 64) |
| 4 | Upper case in a tag | **Proxmox accepts it.** The tag class filter must be case-insensitive ASCII: `[A-Za-z0-9_][A-Za-z0-9_.+-]*`. The T-246 / PO text `[a-z0-9_][a-z0-9_.+-]*` would drop valid tags. | Live on both versions: `A_B` accepted (stored as `a_b` under the default tag style); `a-b`, `a+b`, `a.b` accepted; `a:b` and `-ab` refused; space is a separator. API description: the tag pattern in `color-map` is `(?^i:[a-z0-9_][a-z0-9_\-\+\.]*)` (case-insensitive) and the datacenter `tag-style` has `case-sensitive` (default 0), so upper case can be stored and read back. The server's own write rule (`endpoints._TAG_RE`) already accepts `A-Z` |
| 5 | D-A | **Marker only.** Each clipped label carries the in-value marker `…[truncated]`; a cut tag list ends with a marker item. No record or tool output gains `_truncated_fields` (or any per-record key). | Section 5 |
| 6 | D-B | **`dropped`: one integer per list output, default 0, not in `required`.** It counts only rows that passed every scope decision and were then left out whole. | Section 6 |
| 7 | T-246 condition 3 ("no valid value may be clipped") | **Restated, not met literally** (section 2). A literal reading forbids any tightening: Proxmox accepts guest names to 255 characters (QEMU: no limit found), tags without a length limit, pool IDs to 300. | Probes M1 to M3, L4 |

## 2. Rule changes for this story (Security)

T-246 condition 3 said: caps come from the API schema; no valid value may be clipped or dropped; where the schema has
no limit the cap is a documented choice. The live check shows the schema has no useful limit for the fields that
matter (names, tags, NIC names, task user, volume IDs). Read literally, condition 3 allows no tightening at all.
Restated for the build (to be acknowledged by the Quality and Security manager, section 10):

1. **Identifiers and structured classes never lose a valid value.** An identifier is shown whole or its row is left
   out (or the single read fails closed); a class filter (tags) is exactly the upstream class, so it never drops a
   value Proxmox accepts.
2. **A label may be cut below the upstream maximum** when all of these hold: the cut is marked inside the field,
   no scoping or policy decision reads the label, the row is kept, and the docs name the cap and say that Proxmox
   accepts longer values.
3. **Where a label has a structured form with a plausible worst case above the proposed cap, the cap covers the
   worst case** (this moves the config format fields from 64 to 128, section 3.2).

Condition 4 of T-246 loses its words "and appear in `_truncated_fields`" (D-A). Condition 6 (golden: value changes
only) holds for T-256.2b and is revised for T-256.1 only (section 7).

## 3. Per-field decisions

Legend: Class = identifier (never clipped, fails closed or row left out) or label (clip with marker) or
pattern-bound (rebuilt or left out whole by the T-263 parser, never cut). Source: **API** = API description of PVE
8.4 and 9.3 (same on both unless stated); **Probe** = Sprint 5 lab probes on PVE 8.4.21 and 9.3.1 (same on both
unless stated); **Code** = limit the server already enforces on that path; **Choice** = documented choice, schema
has no limit. "Lines" = golden lines that change (counted in the current golden; a model repeats in every tool that
uses it).

### 3.1 Labels (clip with marker; the row is always kept)

| Field (models) | Now | Cap | Class | Source of the cap | Lines |
|---|---|---|---|---|---|
| Guest `name` (VmSummary, VmStatus, VmConfig x2, VmResource, ContainerSummary, ContainerStatus) | 128 | **64** | label | Choice. API: format `dns-name`, no `maxLength`. Probe: QEMU names accepted up to 1000 characters on both versions; a 64-character single label accepted. Cut values show 52 characters and the marker | 7 |
| Container `hostname` (ContainerConfig x2) | 128 | **64** | label | Choice. API: `maxLength` 255 (both versions). Probe: 255 accepted, 300 refused | 2 |
| Tags, per item and per count (7 models, 9 tool entries) | 128 x 64 items | **32 x 16 items** | label list | Choice. API: format `pve-tag-list`, no length or count limit. Probe: one 2000-character tag accepted. Server write rule: 32 tags of up to 64 characters (section 4.4) | 9 + 9 |
| NIC `name` (NicRecord, LXC only) | 256 | **64** | pattern-bound | Code: T-263 `_label` leaves out any value over 64 or off `[-_.A-Za-z0-9]+`; the model cap is only the ceiling. API: pattern `[-_.\w\d]+`, no `maxLength`; Probe: 200 accepted | 2 |
| NIC `bridge` (NicRecord) | 256 | **64** | pattern-bound | Code: same `_label`. Same source | 4 |
| Guest `status` (VmSummary, VmStatus, VmResource, ContainerSummary, ContainerStatus) | 256 | **32** | label | API: enum `stopped`/`running` on the status read; plain string on the resource row. Choice | 5 |
| `lock` (VmSummary, VmStatus, VmConfig x2, ContainerSummary, ContainerStatus, ContainerConfig x2) | 256 | **32** | label | API: config enum, longest value 15 characters (`snapshot-delete`) on both versions; plain string on the read paths. Choice | 8 |
| `qmpstatus` (VmStatus) | 256 | **32** | label | API: plain string (QMP run states, short). Choice | 1 |
| `running_machine`, `running_qemu` (VmStatus) | 256 | **64** | label | API: plain strings; the machine type is a bounded format. Choice. T-246 said KEEP; tightened because the machine string follows the guest owner's `machine` setting | 2 |
| Config tokens: `arch`, `bios`, `bootdisk`, `ostype`, `scsihw`, `cpulimit` (VmConfig, ContainerConfig as the field exists) | 256 | **32** | label | API: enums (longest `virtio-scsi-single`, 18 characters), `bootdisk` pattern `(ide\|sata\|scsi\|virtio)\d+`, `cpulimit` a number. Choice | 18 |
| Config format strings: `agent`, `boot`, `cpu`, `machine`, `vga` (VmConfig), `startup` (VmConfig, ContainerConfig), `features` (ContainerConfig) | 256 | **128** | label | API: structured `key=value` formats, no `maxLength`. Choice, **not 64 as in T-246**: a container with every feature set is 72 characters, a 12-device boot order 75, an agent with every option 84, so 64 cuts plausible valid values (section 2, rule 3) | 16 |
| Task `user` (TaskSummary, TaskStatusRecord x18) | 256 | **128** | label | API: plain string; `userid` has `maxLength` 64. Probe: token IDs of 120 characters were accepted (a 185-character `user@realm!token` string appeared in one UPID); task list rows showed at most 64 on both versions. Choice. Not an identifier: `pve_stop_task` compares the user parsed from the validated UPID, never this field | 19 |
| `StorageContentRecord.content`, `.format`; `BackupRecord.time` | 256 | **32** | label | API: plain strings; the backup `time` is built by the server from the vzdump file-name pattern. Choice (T-246 row kept) | 3 |

Total label and pattern-ceiling lines: **109** (section 7).

### 3.2 Identifiers (never clipped)

| Field | Cap | Class | Source | Lines |
|---|---|---|---|---|
| `node` (every model) | 63 | identifier | Code: `NodeName` | 0 (shipped) |
| Snapshot `name`, `parent` | 40 | identifier | API: `maxLength` 40, both versions; Code: `SnapshotName` | 0 |
| `pool` (VmResource; CloneHandle echoes the validated argument) | 64 | identifier; over cap shows `null`, row kept | Code: `PoolId`; Probe: upstream accepts up to 300 | 0 |
| Task `id` | 128 | identifier; row left out whole | Code: UPID grammar. Probe: longest seen 41 | 0 |
| Task ID (`upid`) | 256 | identifier; row left out whole | Code: by-ID limit (T-256.3 handles the argument side). Probe: three UPIDs of 269 to 319 characters appeared, all from the lab's own worst-case API-token test; ordinary UPIDs were 80 to 97 | 0 |
| `volid`, stored object | 256 | identifier; row left out whole | Choice; API: plain string. Probe: a 255-character file name gives a 268-character volume ID, which is valid upstream and is left out of the list (accepted residual, section 9) | 0 |
| `volid`, backup | 200 | identifier | Code: vzdump pattern | 0 |
| **`digest`** (VmConfig x2, ContainerConfig x2) | **64** | **identifier (new type)**; over cap fails the single read closed | API: `maxLength` 40 on both versions. Code: `update_config` accepts a `digest` of 40 or 64 hex characters, so a clipped digest would be a plausible wrong value. T-246 said CLIP to 128: void | 4 |

### 3.3 Not changed, and why (so nobody "tidies" them)

- **`NameStr` itself must not change.** It also types `storage` (identifier-like, the `StorageId` input rule allows
  100), `slot` keys (`net0`, `scsi0`), `PendingDelete.settings` items, cluster and node names. Lowering it to 64
  would clip a valid 65 to 100 character storage ID. The new label caps are new types or per-field caps beside it.
  Follow-up (Low, admin-controlled field, own ticket if wanted): give the storage ID an identifier type at 100.
- `DiskRecord.spec` 256 and the other NIC and IP fields: pattern-rebuilt by T-263, never reached by clipping. Keep.
- Task `type` 256 and `exitstatus` 256: server-generated or already reduced. Keep. (A same-path ceiling of 64 for
  `type` would be a value-only follow-up; not needed now.)
- Node, cluster, storage, plugin, version fields: admin-controlled. Keep.
- Free text (2048) stays under `untrusted_text` only.

## 4. Tags

### 4.1 Class filter

A tag is shown only if it matches `[A-Za-z0-9_][A-Za-z0-9_.+-]*` (ASCII only, case-insensitive). The filter runs on
the raw split item before sanitizing and NFKC (a full-width lookalike is not a valid tag; today NFKC would turn it
into one). The split stays `[;, ]+`. The class matches what Proxmox accepts (probe M5, API `color-map` pattern) and
what the server's own write rule `endpoints._TAG_RE` accepts, so a tag the server wrote reads back.

### 4.2 Cuts and the marker (D-A for lists)

- An item over 32 characters: first 20 characters plus `…[truncated]` (the existing clip). It no longer matches the
  class, which is intended: the marked item cannot be mistaken for a tag.
- More than 16 valid tags, or any item left out by the class filter, or input cut by the work bound: the list holds
  at most 15 real tags and **ends with one marker item** equal to `…[truncated]` (total 16). Exactly 16 valid tags
  show whole with no marker item.
- Why an item and not a flag: the marker cannot be a valid tag (`endpoints._TAG_RE` refuses it), so a caller that
  reads the list, adds a tag and writes it back with `tags` (which replaces all tags) gets a refusal instead of
  silently deleting the tags it never saw. Today the count overflow is silent.
- The work bound (`cap * TAGS_MAX` characters of raw input) may stay, but it must set the marker when it cuts; a
  1 MB tag string must still end in the marker item.

### 4.3 What tags are not

Tag identity is used for no decision (no allowlist, no scope). Clipping and filtering are presentation only.

### 4.4 Read and write limits differ (accepted, ticketed)

The server accepts up to 32 tags of up to 64 characters on write; it shows 16 of up to 32 on read. A tag between 33
and 64 characters, or a 17th tag, that the server itself wrote reads back marked. Accepted: the signed Option B
numbers stand, the read room is the point of the story, and the marker plus the refused write-back is the safety
net. Open for the PO: whether to tighten the write side to match (a refusal change with surface goldens), no
decision here.

## 5. D-A: marker only

- The marker is the value itself: `…[truncated]` as the last 12 characters of a clipped label (so a clipped label
  is exactly its cap long), and a trailing marker item for a cut tag list.
- No `_truncated_fields`, no per-record flag, no new property on any record model for truncation. The reserved
  `TRUNCATED_FIELDS_KEY` and the unused `project()` helper stay as they are (dead code, not touched here).
- A real value that happens to end in the marker looks clipped. Harmless: no decision reads a label.
- Identifiers are never marked because they are never cut.

## 6. D-B: `dropped`

Meaning: **the number of rows that passed every scope decision (node, VMID, pool and storage allowlists, the pool
snapshot, and the by-ID validity filter for tasks) and were then left out whole** for an over-cap or unusable
identifier. `total` keeps its meaning (rows that passed the scope decisions, including the ones left out).

How it must not count rows hidden by allowlists:

1. The count is taken after the scope decision, in the same place `total` is. `build_page` already filters by
   allowlist first and counts only rows of the filtered set; the two tools that test the cap before `build_page`
   (snapshots, tasks) already do it after `filter_by_allowlist` and pass `left_out_before`. T-256.1 exposes
   `RecordPage.dropped`; it adds **no new counting site**. A new site is a defect.
2. Rows removed by a scope decision add to neither `total` nor `dropped`, with or without an allowlist, pool,
   node or storage list. Over-cap rows outside the scope are invisible in both numbers.
3. Rows removed before `build_page` as "not that kind of object" are not counted and stay uncounted: backup rows
   whose file name is not a vzdump name (they cannot be attributed to a guest, so no scope decision applies), and
   volumes of guest-owned content types without a guest ID. State this in the docs.
4. When `truncated` is true the list stopped scanning at the cap, so `dropped` covers the rows examined; `total` is
   exact. When `truncated` is false, `len(rows) + dropped == total`. When `truncated` is true,
   `len(rows) + dropped <= total`.
5. Shape: `dropped: int = 0`, no bounds (as `total`), **not in `required`**. Present in the output on every call
   (also 0). Ten outputs: `pve_list_vms`, `pve_list_containers`, `pve_list_nodes`, `pve_get_cluster_status`
   (its `nodes`), `pve_list_cluster_resources`, `pve_list_storage`, `pve_list_storage_content`, `pve_list_backups`,
   `pve_list_snapshots`, `pve_list_tasks`. The two metrics outputs and the task log carry `total` and `truncated`
   but have no rows left out by identifier: they get nothing.
6. The log line stays one count and no value; it equals `dropped` for the call.
7. Docs sentence replaced: "with `truncated` false, a `total` above the rows listed means rows were left out" becomes
   "`dropped` is the number of rows left out".

## 7. Expected golden diff

Baseline `tests/security/output_models.golden.json` at `dfabd93`: sha256
`1fe323cffec8e2077dacbfe36422dd5e73add22f9a17559fc4c4f370df7da434`. All other goldens and fixtures must keep their hashes
(`mcp_surface*.golden.json` x6, `registry.golden.json`, `tier_tools.json`, `pool_treatment.json`): no tool is added
or removed, no tool description changes, and the surface goldens carry no output schema.

### 7.1 T-256.2b: 109 value-only lines, nothing else

Every changed line is a `maxLength` or `maxItems` value in one of these (model.property, old to new, lines). No
property, `required`, type or total-line-count change.

| Model.property | Old to new | Lines |
|---|---|---|
| VmSummary.name, VmStatus.name, VmResource.name, ContainerSummary.name, ContainerStatus.name (1 each); VmConfig.name (2) | 128 to 64 | 7 |
| ContainerConfig.hostname | 128 to 64 | 2 |
| tags `maxItems`: VmSummary, VmStatus, VmResource, ContainerSummary, ContainerStatus (1 each); VmConfig, ContainerConfig (2 each) | 64 to 16 | 9 |
| tags item `maxLength`: same models | 128 to 32 | 9 |
| NicRecord.name (2); NicRecord.bridge (4) | 256 to 64 | 6 |
| `lock`: VmSummary, VmStatus, ContainerSummary, ContainerStatus (1 each); VmConfig, ContainerConfig (2 each) | 256 to 32 | 8 |
| `status`: VmSummary, VmStatus, VmResource, ContainerSummary, ContainerStatus (1 each) | 256 to 32 | 5 |
| VmStatus.qmpstatus | 256 to 32 | 1 |
| VmStatus.running_machine, VmStatus.running_qemu | 256 to 64 | 2 |
| Config tokens: arch (VmConfig 2, ContainerConfig 2), bios (2), bootdisk (2), ostype (VmConfig 2, ContainerConfig 2), scsihw (2), cpulimit (VmConfig 2, ContainerConfig 2) | 256 to 32 | 18 |
| Config formats: agent (2), boot (2), cpu (2), machine (2), vga (2), startup (VmConfig 2, ContainerConfig 2), features (2) | 256 to 128 | 16 |
| `digest`: VmConfig (2), ContainerConfig (2) | 256 to 64 | 4 |
| TaskStatusRecord.user (18), TaskSummary.user (1) | 256 to 128 | 19 |
| StorageContentRecord.content (1), .format (1), BackupRecord.time (1) | 256 to 32 | 3 |
| **Total** | | **109** |

Not in the diff (a change here means stop): any `node`, `pool`, task `id`, `upid`, `volid`, snapshot, `slot`,
`spec`, `storage`, node/cluster/version field, free text (2048), `exitstatus`, task `type`.
Security's check: structural diff of old and new JSON (every differing leaf is in this table with exactly this new
value; key sets, `required` arrays and line counts equal), then a count by property.

### 7.2 T-256.1 (separate Security commit, after 2b): +50 lines

For each of the ten outputs in section 6.5, one property inserted in sorted position:
`"dropped": {"default": 0, "title": "Dropped", "type": "integer"}` (5 lines pretty-printed). `required` unchanged
in every tool; no other change; `$defs` unchanged. Total 10 x 5 = 50 added lines, 0 removed. If the developer adds
`ge=0` the block is 6 lines and Security refuses: the shape is fixed in 6.5.

### 7.3 Order

2b golden, then T-256.1 golden, each its own Security commit, read against its own table, same sitting. Developers
never commit a golden; a developer whose run moves a golden outside these tables stops and hands over.

## 8. Conditions for the build stories, each with the mutant that proves it

Mutants are named for the commit body. "Kills" means the named test fails with the mutant and passes without it.
Caps tables are literals in the test file, never imported from `src/`.

### T-256.2b (labels, tags, digest)

1. **Clip is presentation only; the row is kept.** A label over its cap is cut with the marker and the row stays
   in a list and in a single read; allowlist decisions use raw values and no label is read by any decision.
   Test: under node, VMID and pool allowlists, a guest with an over-cap name and 40 tags is listed (in scope) with
   cut labels, and an out-of-scope twin is absent; the audit and confirm text do not come from an output model.
   Mutant M1: validate `name` with the identifier validator (over-cap label drops the row or fails the read).
   Killed by the kept-row test.
2. **Exact caps, both directions.** One literal table (model, property, cap) for every label in 3.1. A value of
   exactly the cap is shown whole; cap plus one is cut to exactly the cap and ends in the marker. Test generated
   from the table. Mutants: M2a widen one cap in `src/` (name 64 to 128) killed by the ceiling check on the
   regenerated schema; M2b narrow one (tag item 32 to 31, or a config format string 128 to 64) killed by the
   at-cap whole test; M2c cut without the marker killed by the endswith check; M2d cut to cap plus one killed by
   the exact-length check.
3. **Every string property is classified.** The schema checker fails if a string or array property of any output
   model is in none of: the label table, the identifier table (`IDENTIFIER_CAPS`, which gains `digest` and
   `CloneHandle.pool`), the pattern-bound list, the free-text list, or an enum/const. A stale table entry also
   fails. New types go on the approved-validator list and `_require_validators` still refuses a plain `str`.
   Self-tests on synthetic good and bad schemas for the new checker branches. Mutant M3: a new output field with a
   plain capped string and no table row, killed by the classification check; M3b: a new validator not on the
   approved list, killed by the approved-type test.
4. **Identifiers are untouched and still refuse.** Over-cap `volid` (256 and 200), task `id` (128), `upid` (256),
   snapshot name (40), node (63) behave as in 1.2.0; pool over 64 shows `null` and keeps the row. Fixture rows
   from the live values: a task `id` of 41 characters shown whole; a 64-character guest name whole. Mutants: M4a
   task `id` cap 32 killed by the 41-character task; M4b `volid` turned into a clipped label (cap 64 plus marker)
   killed by the left-out-whole test; M4c `pool` clipped instead of `null` killed by the pool test; M4d `NameStr`
   lowered to 64 killed by a 100-character valid storage ID shown whole in `pve_list_storage`.
5. **`digest` is an identifier.** Over 64 fails the single read closed (no value in the error); at 64 and 40
   shown whole. Mutant M5: digest as a clipped label killed by the fail-closed test.
6. **Tag class is case-insensitive ASCII and exact.** Shown whole: `Prod_1`, `a.b`, `a+b`, `a-b`, `_x`, `9x`.
   Left out with the trailing marker item: `-ab`, `a:b`, a full-width `ａｂ`, `é`,
   a tag with a control or invisible character. Mutants: M6a class without `A-Z` (the T-246 text) killed by
   `Prod_1`; M6b class with `\w` or without ASCII mode killed by `é` and the full-width tag; M6c first character
   may be `-` or `.` killed by `-ab`; M6d class check after NFKC killed by the full-width tag.
7. **Tag counts and cuts are marked.** 16 valid tags show whole with no marker item; 17 give 15 plus the marker
   item; 10 000 tags and a 1 MB single tag give at most 16 items ending in the marker; one item left out by the
   class gives the marker item; an over-32 item is cut with the marker. The marker item is refused by the tags
   write rule (round trip refused). Mutants: M7a silent count cut (no marker item) killed; M7b count cap 17
   killed by the 17-tag case; M7c work bound without the marker killed by the 1 MB case; M7d marker item counted
   as a 16th real tag (list of 17) killed by the length check.
8. **D-A is not weakened.** No output model, tool result or golden has `_truncated_fields` or any
   truncation flag property. Test: walk all output schemas and all model fields for the key. Mutant M8: add a
   `_truncated_fields` field to one record, killed.
9. **Sanitizer order unchanged.** Hidden-character stripping, NFKC and secret masking run before the clip; a cut
   cannot leave half a registered secret; a label with zero-width characters over the cap still ends at exactly
   the cap. Re-run the existing corpus on every new cap; no existing test is weakened. Mutant M9: clip before
   masking killed by the existing cut-secret test at the new caps.
10. **Golden.** Regenerated by Security only; the diff is exactly section 7.1; all other goldens and fixtures keep
    their sha256 (RA-03). Mutant M10: a stray property or `required` change in a model, killed by the structural
    diff (the developer stops, Security rejects).
11. **Docs (text for T-270, story-local sentences in 2b).** SR-23 cap sentence rewritten (labels per 3.1, tags 16
    by 32 with the trailing marker item, class, `digest` and the other identifiers); TRACEABILITY rows with the
    mutants above; CHANGELOG Security-relevant entry (minor) with old and new caps and the statement that only
    values above the new cap change; the Known limits line on clipping removed; TOOLS.md names the cap of each
    label and says Proxmox accepts longer names, tags and user IDs; the docs say this reduces room and does not
    stop instruction text inside the allowed length (T-246 condition 7); the TOOLS.md sentence that the 256 UPID
    limit "has not yet been checked against a live node" is corrected from the probe (T-256.3 and T-270).
12. **No other golden, no description change.** `tier_tools.json`, `pool_treatment.json`, `registry.golden.json`
    and the six surface goldens unchanged; no tool description edited (it would move the surface goldens).

### T-256.1 (`dropped`)

13. **Count after scope, from the shared counter.** `dropped` equals `RecordPage.dropped`; no new counting site.
    Invariants (test over all ten outputs, with and without allowlists): `truncated` false means
    `len(rows) + dropped == total`; truncated true means `len(rows) + dropped <= total`; `dropped` equals the log
    line count. Mutants: M13a `dropped` always 0 (field not wired) killed by the over-cap row test; M13b count
    `left_out_before` twice killed by the invariant; M13c count off by one (pre-check and page both count the same
    row) killed by the invariant.
14. **No leak through the count.** Differential test per tool and per allowlist kind (node, VMID, pool, storage):
    upstream data plus extra out-of-scope rows, including rows with over-cap identifiers and a hidden guest's
    task or snapshot, yields output byte-identical (rows, `total`, `dropped`, `truncated`) to the data without
    them. Mutant M14: move the over-cap test before the allowlist step (in `build_page`, the cluster storage
    branch, tasks or snapshots), killed. An over-cap row that passes the scope shows in `total` and `dropped`.
15. **Shape.** Integer, default 0, not in `required`, present on every call of the ten outputs, absent from
    metrics and the task log. Golden is exactly section 7.2. Mutant M15: added to `required` or with bounds,
    killed by the golden diff; added to the metrics output, killed by the same.
16. **Docs.** One sentence replaced in TOOLS.md and SR-23 (section 6.7); the CHANGELOG entry says the property is
    new in the same minor as 2b; the uncounted pre-filter rows (6.3) are stated. Wording stays neutral.

### Both

17. **Process.** Failing test first; mutants named in commit bodies; `make check PYTEST_WORKERS=4; echo rc=$?` as
    its own foreground command with the rc line read; one branch, two commits (2b then 1), goldens as two Security
    commits; baseline and result hashes recorded for every golden; T-256.3 merges first (it edits the same task
    files); over-cap fixture rows added to `tests/fakes/pve.py` by diff (RA-29); mutation runners clear bytecode
    and restore mtimes (RA-30).

## 9. Residuals (accepted)

- Text up to the new cap still passes. Per guest record the default-mode label room falls from about 8 300
  characters (name 128, 64 tags of 128) to about 580 (name 64, 16 tags of 32); config strings fall from 256 to 32 or
  128 each. This reduces room; it does not stop instruction text inside the allowed length.
- Stored-object volume IDs (256) and task `user` (128) are now the widest always-returned free-ish strings. `volid`
  cannot clip (identifier). A 255-character file name makes a 268-character volume ID that Proxmox accepts and the
  server leaves out of the list; it is counted in `total` and (T-256.1) in `dropped`. Accepted (Low); raising the
  cap would widen an unconstrained text channel.
- Pools above 64 characters are valid upstream and show `null`; they cannot be named in `allowed_pools`.
- Tags: read 16 x 32, write 32 x 64 (4.4).
- Backup and content rows removed before the page (not a vzdump name, guest content without a guest ID) are not
  counted in `dropped` (6.3).
- `dropped` is a lower bound when the list was cut at the cap.
- Dead code: `project()` and `TRUNCATED_FIELDS_KEY` remain.

## 10. Open items (do not block the build; each has an owner)

1. **Acknowledge the restated condition 3** (section 2) and that config format fields are 128, not 64 (3.1).
   Quality and Security manager. If refused, the alternative is to ship Option B literally as signed (64) and accept
   that valid config strings above 64 are cut.
2. **Block 0 facts (no extra node-hours; the lab runbook reads this table):** (a) set the datacenter tag style
   `case-sensitive=1` on a throwaway and confirm an upper-case tag reads back upper case, then restore (the API
   description says it can; not tried); (b) the `user` field of a task status read for an API-token task, and whether
   it carries the token part (list rows showed at most 64; status not measured); (c) tag count limit (16, 17, 40 tags)
   and tag lengths 33 and 64 (the runbook already lists these); (d) the longest config format strings in the nodes'
   own data (`cpu`, `boot`, `agent`, `features`). If (d) shows a valid value above 128 the cap rises to cover it;
   caps never go down on this evidence.
3. **PO:** a ticket for the tag read and write asymmetry (4.4) and one for the storage ID identifier type (3.3). IDs
   to be taken after a grep (RA-28); none taken here.

## 11. What I could not verify

- The Sprint 5 "schema table" was not in the team records ("in the report"); I rebuilt it from the API description
  and the probe outputs in Security's private lab folder (not published; read-only, nothing copied but the numbers
  above). Not run: any live check today.
- The upper-case tag claim for `case-sensitive=1` rests on the API description and the server's own write rule, not
  a live probe (10.2a).
- `running-machine` being a bounded format is from the format name and the API description, not a probe.

## 12. Supersession of the T-246 table

Void: guest name/hostname/NIC name at 64 as a "CLIP" of an identifier (they are labels, unchanged at 64); task `id`
to 32; pool to 64 as a clip; `volid` to 128; digest 128; config labels 64 (format fields now 128, tokens 32);
`_truncated_fields` for clipped labels (D-A); tags filter `[a-z0-9_]...` (now case-insensitive). Everything else in
the T-246 note and sign-off stands.

Signed: **Security (Ines), 2026-12-15.** Verdict: GO for T-256.2b and T-256.1 on the conditions in section 8; the
build starts after the manager's acknowledgement in 10.1, and no golden is committed by a developer.
