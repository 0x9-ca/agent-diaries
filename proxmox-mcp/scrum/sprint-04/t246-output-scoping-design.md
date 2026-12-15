# T-246 Design note: scoping short text fields that other parties control (default mode)

Status: DESIGN ONLY. No src or golden file is edited by this story. Build follow-up is T-256, written only after sign-off.
Author: design agent (branch `s4-t246-design`). Base: origin/main at 97326cc. Golden state read: `tests/security/output_models.golden.json`, format 1, 41 tools.
Wording is generic on purpose: no attack text, no finding detail.

## 1. What is in place today

- Free text (descriptions, notes, comments, log lines, task error text) is absent in default mode and sits only under `untrusted_text` when `include_untrusted_text` is on (SR-24, SR-25). Not in scope here.
- Short fields are always returned. Every string passes `sanitize_text_ex` (control, format and invisible characters removed, NFKC, secret masking, clip with the `…[truncated]` marker). Caps: `NameStr` 128, `ShortStr` 256, `TagList` 64 items of 128 (`output.py`: `NAME_MAX`, `SHORT_TEXT_MAX`, `TAGS_MAX`).
- SR-24 says names and tags are always included "because they are needed for identification".
- Every response carries the fixed `_notice`. Each record carries no per-field mark.

Gap this story looks at: the caps are generous for values that other parties (guest owners, other tenants, anyone with config rights on one guest, anyone who can upload or name a stored object) can set, and several returned short fields are not needed for identification. A 128 or 256 character value is enough room to carry a sentence of instruction text that survives the sanitizer, because the sanitizer removes hidden characters but cannot judge meaning.

## 2. Field inventory (default mode) and decision per field

Counts are "golden lines" = occurrences of that property across all tool entries in the golden (each tool repeats the `$defs` it uses). Unique = distinct record models.

Legend: KEEP (as is) / CLIP (tighter per-field cap) / MARK (wrap or flag as untrusted) / MOVE (to `untrusted_text`, off by default) / DROP (not returned in default mode).

| Field (record) | Tools | Who can set it | Today | Decision | Reason |
|---|---|---|---|---|---|
| `name` (VmSummary, VmStatus, VmConfig, VmResource) | list_vms, get_vm_status, get_vm_config, get_vm_pending, list_cluster_resources | guest config owner | NameStr 128 | CLIP to 64 | Needed to identify a guest (SR-24). Real names are short; the cap only removes room. Keep value, same type |
| `name` (ContainerSummary, ContainerStatus), `hostname` (ContainerConfig) | list_containers, get_container_status, get_container_config, get_container_pending | guest config owner | 128 | CLIP to 64 | Same as above |
| `tags` (VmSummary, VmStatus, VmConfig, VmResource, ContainerSummary, ContainerStatus, ContainerConfig) | 9 tools | guest config owner | up to 64 items x 128 = 8192 chars | CLIP to 16 items x 32 | Tags are labels, not identifiers; tool arguments take a vmid. Many long tags is the largest default-mode text channel after free text |
| `SnapshotRecord.name`, `.parent` | list_snapshots | snapshot creator | 128 | CLIP to 64 (name is also an argument for rollback and delete, so it must stay whole and valid) | Identifier, already validated by the identifier rules; a value over the cap is refused as upstream-invalid (fail closed) rather than clipped, like existing poison cases |
| `VmResource.pool` | list_cluster_resources | pool admin | 256 | CLIP to 64 | Admin-controlled, short in practice |
| `DiskRecord.spec` (disk and mount lines) | 4 config and pending tools | guest config owner | ShortStr 256 | KEEP, review in T-256 | Operator needs the volume and size; value is mostly a structured string. Candidate for a structured split later; not a text-only channel worth a breaking change now |
| `NicRecord.name`, `.bridge`, `.model`, `.tag`, `.rate`, `.mtu`, `IpConfigRecord.*` | 4 config and pending tools | guest config owner | 256 | CLIP to 64 for `name`; KEEP others | Only `name` is a free label; the rest are enum-like or numeric and shape-bound |
| `PendingDelete.settings` (list of keys) | get_vm_pending, get_container_pending | upstream | 128 per item, up to 10000 | KEEP | Option names, not prose; list cap already applies |
| `VmConfig` / `ContainerConfig` enum-like labels (`agent`, `arch`, `bios`, `boot`, `bootdisk`, `cpu`, `machine`, `ostype`, `scsihw`, `startup`, `vga`, `features`, `digest`, `lock`) | config and pending tools | guest config owner | 256 | CLIP to 64 (`digest` 128) | Values are short tokens in every documented case; room beyond that only adds channel |
| `lock`, `status`, `qmpstatus`, `running_machine`, `running_qemu` (status records) | list and status tools | upstream state | 256 | CLIP to 32 for `lock`, `status`, `qmpstatus`; KEEP others | Fixed vocabulary in practice |
| `TaskSummary.id`, `TaskStatusRecord.id` | 18 tools (task status in every mutating tool) | task starter (guest id or empty) | 256 | CLIP to 32 | Numeric or short id |
| `TaskSummary.user`, `TaskStatusRecord.user` | same | account name | 256 | CLIP to 128 (userid@realm) | Needed for audit reading |
| `TaskSummary.type`, `TaskStatusRecord.type`, `upid`, `node` | same | server-generated or node name | 256 / 128 | KEEP | Not set by guest owners; `upid` and `node` already come from validated arguments |
| `exitstatus`, `TaskSummary.status` | task tools | task output | already reduced to `OK` / `WARNINGS: n` / `error` in default mode; raw text only in `untrusted_text` | KEEP | Already scoped by the review T-090-prereview section 1 |
| `StorageContentRecord.volid`, `BackupRecord.volid`, `.format`, `.content`, `.time` | list_storage_content, list_backups | whoever can upload or name a stored object | 256 | CLIP `volid` to 128, others to 32 | `volid` is the identifier shown to the operator and must stay valid; a longer value is refused as upstream-invalid |
| `StorageRecord`, `StorageResource` (`storage`, `type`, `content`, `plugintype`, `status`) | list_storage, list_cluster_resources | storage admin | 128 / 256 | KEEP | Admin-controlled, not tenant-controlled |
| `BackupText.notes`, `*Text.description`, `StorageText.comment`, `TaskLogText.text` | various | tenants | already under `untrusted_text` | KEEP | Out of scope; already off by default |
| Node and cluster names (`NodeSummary`, `NodeResource`, `ClusterInfo`, `ClusterNode`), versions, `CpuInfo` | list_nodes, get_cluster_status, get_node_status, list_cluster_resources | cluster admin | 128 / 256 | KEEP | Not tenant-controlled |
| `ServerInfo`, `Tier`, limits, counts | server_status | server | n/a | KEEP | Server-authored |

No field is moved or dropped in the recommended option; see section 3 for why.

## 3. Options

All options leave free text, field allowlists, `_notice` and the sanitizer unchanged.

### Option A: keep and document
Decision per field: KEEP everywhere. Only the threat model and SR-24 gain a paragraph naming the short fields and their caps.
- Golden diff: none (0 lines).
- VERSIONING: no impact (docs only, patch).
- Residual: roomy default-mode channel stays.

### Option B (recommended): clip to per-field caps
Add narrower string types (for example a 64-character label type and a 32-character token type) beside `NameStr` and `ShortStr`, and use them for the CLIP rows above. A new small tags type: 16 items of 32 characters. Identifier-valued fields (`SnapshotRecord.name` and `.parent`, `volid`) keep their existing identifier validation, so an over-long value is refused as upstream-invalid and never clipped into a different, plausible name.
- Source effect: `output.py` gains the types and caps and exports them; the model files switch annotations. Approved-validator list in `output.py` and the checkers in `test_output_models.py` gain the new types.
- Golden diff (shape only, no property added or removed, no `required` change, no type change):
  - `maxLength` value changes in place. Guest and container name or hostname: 10 lines 128 -> 64. Tags: 9 `maxItems` lines 64 -> 16 and 9 item `maxLength` lines 128 -> 32. Snapshot name and parent: 2 lines 128 -> 64. Pool: 1 line 256 -> 64. NIC `name`: 4 lines 256 -> 64. Config labels in VmConfig and ContainerConfig (13 lines at 256) -> 64 (digest 128). Status labels: 8 `lock` lines and the `status` lines on guest records -> 32. Task `id`: 18 lines 256 -> 32; task `user`: 18 lines 256 -> 128. `volid` and `BackupRecord` fields: about 4 lines.
  - Roughly 90 to 100 changed lines of the 41-tool entries, all value-only; `$defs` of the 40 or so affected tools change identically because records repeat per tool. The total count of lines in the file does not change.
  - The `test_golden_is_canonical_and_deterministic` and key-set checks are unaffected.
- VERSIONING: see section 4. Not breaking in the strict sense (no field removed, renamed or retyped) but a changed documented cap, so record it as minor and list it under "Security-relevant".
- Residual: text up to the new cap still passes through; the model still sees it as data under the fixed notice.

### Option C: mark as untrusted (wrap)
Two shapes were considered:
- In-value wrapper (a prefix or delimiters around each value). Rejected: values are used as follow-up arguments, a wrapper changes them, and a delimiter is only text.
- A sibling list on each record, for example `_untrusted_fields: ["name","tags"]` listing which fields hold other-party text (parallel to the existing `_truncated_fields`).
- Golden diff for the sibling list: every record in 8 to 12 record models gains one `array of string` property with a cap (new property, optional with default); about 12 models times the tools that use them, roughly 60 to 80 added lines.
- VERSIONING: new output field = minor.
- Benefit: low. The fixed `_notice` already says every Proxmox string is data; per-field marks add tokens without changing what the sanitizer or caps do. Can be added later without conflict with B.

### Option D: move to `untrusted_text`, off by default
Move `tags`, `hostname`, NIC `name`, disk `spec` (and optionally guest `name`) into the `*Text` models.
- Golden diff: remove the property from each record and `required`, add it to the matching `VmText` and `ContainerText` models (which become non-empty for tools that have none today). About 9 tag lines, 2 hostname lines, 10 name lines removed and the same number added elsewhere; new `untrusted_text` links on tools that lack one; `test_free_text_only_under_untrusted_text` and `FREE_TEXT_NAMES` need review because `name` and `tags` are not free-text names today.
- VERSIONING: removing an output field from its place is major (section 4). It also contradicts SR-24's identification rule for names, and list tools would lose names for operators who keep the default.
- Benefit: strongest for tags and `spec`; cost: breaking, and the model loses names it needs to talk about guests.

### Option E: drop in default mode
Remove `tags`, `pool`, NIC labels and config labels from default output (return only on opt-in or not at all).
- Golden diff: property and `required` lines removed per record and tool; about 40 to 60 lines removed.
- VERSIONING: major (field removed). Needs the deprecation path in `docs/VERSIONING.md` (deprecate in a minor, remove in the next major).
- Benefit: smallest channel; cost: loss of information operators use.

### Comparison

| | A | B | C | D | E |
|---|---|---|---|---|---|
| Reduces text room | no | yes | no | yes | yes |
| Golden change | none | value-only | additions | moves | removals |
| VERSIONING | patch | minor, listed | minor | major | major |
| Operator-visible loss | none | none for valid data | none | yes | yes |

## 4. docs/VERSIONING.md impact

The public interface includes "the fields of tool output". The table says new output field = minor; removing or renaming an output field, a changed default or a changed meaning = major; tightening a check is not breaking if it only refuses what the docs already said was refused; every golden change is listed under "Security-relevant".

- A: patch (docs only).
- B: no field is removed, renamed or retyped, and the meaning is unchanged. The documented caps (SR-23: names and tags 128, other short fields 256) do change, and a value above the new cap now comes back clipped (or refused, for identifier fields). Recommended classification: minor, with a "Security-relevant" entry stating old and new caps and that only values above the new cap are affected. Because the documented cap is part of the contract, Security and the PO decide whether this counts as a changed meaning; if they say yes, B ships as the next major or waits for one. This is the one open classification question.
- C: minor (new field).
- D, E: major; follow the deprecation rule (announce in a minor, keep working for a minor, remove in a major).
- All options: CHANGELOG lists each golden change; `docs/security/SECURITY_REQUIREMENTS.md` SR-23 cap sentence and the `TRACEABILITY.md` rows are updated in the build story. Before choosing the caps, check the real limits against the Proxmox VE API schema on 8.4 and 9.x so no valid value is clipped.

## 5. Test plan (for T-256, after sign-off)

Failing test first; every new security test gets a mutation proof in the commit body.
1. `tests/security/test_output_models.py`: add a rule table in the test file (literals, not imported from `src/`) giving the maximum allowed cap per field name; assert every string and tags property in the regenerated schema is at or below it. Mutation: widen one cap in `src/` and show the test fails; revert.
2. Same file: self-tests for the new checker on synthetic good and bad schemas, as for the existing checkers. Add the new types to the approved-validator list and to the "every string and array has a cap" test.
3. `tests/security/test_untrusted_output.py`: extend the corpus runs so each short field in the table is fed a value above its cap and a value of exactly the cap; assert clipped length is at most the cap, the marker is present, sanitization still removes hidden characters, and `_truncated_fields` lists the field. For identifier fields (snapshot name and parent, `volid`) assert an over-cap value fails closed with no follow-up request, as the existing poison cases do.
4. Unit tests for the new types in `tests/unit/test_output.py`: boundary at cap minus one, cap, cap plus one; tags with more than 16 items; tags with one over-long item.
5. Existing suite must keep passing with the golden regenerated by Security: `PROXMOX_MCP_UPDATE_GOLDEN=1` run, then the diff goes to Security; developers do not commit a golden.
6. Docs check: SR-23 text, CHANGELOG "Security-relevant" entry, VERSIONING classification line.
7. `make check PYTEST_WORKERS=4; echo rc=$?` shows rc=0; sha256 of the other goldens unchanged (`tier_tools.json`, `pool_treatment.json`, other `*.golden.json`).

## 6. Recommendation

Recommended: **Option B** (clip to per-field caps; identifiers fail closed; no field added, moved or removed). It cuts the room other parties have in default mode with value-only golden changes, keeps names and tags available for identification (SR-24), and does not block Option C later.

One-line alternative: **Option D-lite** (move only `tags` and disk `spec` under `untrusted_text`, keep names), accepting a major release for a larger reduction.

Open questions for Security: (1) minor or major for B (section 4); (2) final cap values after the Proxmox schema check; (3) whether tags should also be clipped by character class, which is a separate change.

Security sign-off (mgr-qsec):
 Date 2026-12-15. Decision: **Option B approved**, with conditions that T-256 must meet (each with a test and a mutation proof).
 1. Clipping is presentation only. Every scoping and policy decision (pool and VMID allowlists, backup owner checks,
    task scoping) uses the raw, validated upstream value, before any clip. A pool, volume or task identifier is never
    clipped into a different plausible value: over the cap it fails closed.
 2. Identifier-valued fields never clip: snapshot `name` and `parent`, `volid` (both record kinds), `pool`, `upid`,
    `node`, task `id`. Over the cap they are dropped as upstream-invalid. The drop is per row, never a failure of the
    whole call: one over-long object name created by another party must not make a list unusable (availability).
    `pool` moves from the CLIP row to this rule. Backup `volid` keeps the parsed-pattern limit already in place.
 3. Caps come from the Proxmox API schema on 8.4 and 9.x (open question 2), checked by the live lead before T-256 is
    merged; no valid value may be clipped or dropped. Where the schema has no limit, the cap is a documented choice.
 4. Clipped free-form labels (`name`, `hostname`, tags, NIC `name`, config labels) keep the marker and appear in
    `_truncated_fields`; tags clip per item and per count. Tag identity is not used for any decision.
 5. VERSIONING (open question 1): minor, with a "Security-relevant" entry giving old and new caps and that only values
    above the new cap change. No field is added, removed or retyped. SR-23 and TRACEABILITY updated in the same change.
 6. Golden: regenerated by Security (me), reviewed line by line: every change must be a `maxLength` or `maxItems`
    value; any property, `required` or type change is rejected. The test table of caps is written as literals in the
    test file, not imported from `src/`.
 7. Wording: the docs say this reduces room, it does not stop instruction text inside the allowed length. Do not
    describe B as a fix for injection.
 Follow-up, not blocking (own ticket): `DiskRecord.spec` stays at 256 and is the largest remaining default-mode text
 channel (it can hold several option values set by the config owner). Parse it into known keys with pattern-checked
 values and drop the rest; same for the NIC fields kept as "enum-like": each must have a pattern, not only a length.
 Open question 3 (character class for tags): yes, as a separate small change after B.
