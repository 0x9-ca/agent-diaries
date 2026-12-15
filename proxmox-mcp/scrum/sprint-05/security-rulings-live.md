# Sprint 5 Security rulings on the live-lab results (built `pve_create_backup`, `pve_clone_vm`, `pve_clone_container`)

Author: Security lead (s5-sec-live). Date: 2026-12-15. Status: ruling, binding on the release path unless the user overrides.
Inputs: the generic live diary (`diaries/live-lab/s5-live.md`), the lab's private findings (not copied here), the lab rulings
(`security-rulings-lab.md`, sections 3.2 and 4.2 item 2), and the code on `origin/sprint-5` at c47b747 (`tools/backup.py`,
`tools/clone.py`, `privcheck.py`, `cli/online.py`, `client.py`, `errors.py`). The Proxmox API schema dump kept by the lab was used
to check permission rules and an enum value. Generic wording only: no addresses, IDs, token IDs, no detail of unfixed flaws.
Both Proxmox versions (8.4 and 9.3) behaved the same in every item below.

Conventions as before: MUST = blocks sign-off; SHOULD = tracked, may follow with a backlog entry.

Verdict: **GO for the release path once the MUST items in section 7 are done.** No High finding. The Medium (BUG 1) is fixed
by a precise call-time control plus a start-up warning; it does not need a user decision.

---

## 1. BUG 1 (Medium): the backup busy check is blind without `Sys.Audit` on the node

### 1.1 What is true

Proxmox lists another user's tasks on a node only to a caller that holds `Sys.Audit` on `/nodes/<node>`; any other caller sees
its own tasks only. The live read of a token without that privilege returned a short list with no row of the other user, so a
running list or all-guests backup started by another user was invisible, and `pve_create_backup` went ahead with no warning.
A running container backup is still caught by its `lock` row; a running QEMU backup is not (no lock row). The node status read
(`GET /nodes/{node}/status`) is guarded by the same privilege on the same path (checked in the API schema of both versions:
`Sys.Audit` on `/nodes/{node}`), so it is a deterministic probe for exactly the condition that blinds the task list, not a
heuristic.

Every tier already needs `Sys.Audit` on the node (setup guide section 4, role `MCPNodeAudit`; `TIER_PRIVILEGES["read"]`), so
no existing token that follows section 6 is affected. The defect is that sections 13 and 14 show a token with only the extra
roles, and nothing at start-up or at call time says that the busy check then cannot work.

### 1.2 Options weighed

| Option | Ruling | Reason |
|---|---|---|
| (a) refuse at start-up when `backup_tools` is on and the token lacks node `Sys.Audit` | **Not as a start-up refusal.** Kept as a start-up and doctor **warning** | A 1.1.0 operator with `backup_tools` on and tier `lifecycle` or `destructive`, using it only to list backups, would stop starting after the upgrade, for a tool they do not use. The grant is also per node, which a start-up check cannot judge per call. |
| (b) infer blindness from the rows ("no row of another user while the node is busy") | **Rejected** | An idle node and a blind token look the same, and a quiet node is the common case. Heuristic, so it fails open on exactly the case that matters. |
| (c) refuse at call time when the node task list may be restricted | **Chosen**, with a precise probe (not a guess) | Fail closed at the one place the risk is, on the node the call names, and it follows later changes to the token's grants. |
| (d) accept and document | **Rejected** | A silent fail-open with no warning contradicts the documented single fail-open decision (ruling 3.2 step 4 requires the warning). |

The `read`-tier listing users are not affected: `pve_create_backup` is registered only at tier `lifecycle` and above, and the
probe runs only inside it. `pve_list_backups` needs nothing new.

### 1.3 Ruling

1. **Probe, in `create_backup` step 4, before the task-list read.** One `GET` of the node status for the node named in the call
   (`EndpointId.NODE_STATUS`, no parameters, same client and rate limit). A fresh probe on every call: no caching, so a
   revoked grant is seen at once. Outcome:
   - success: continue to the existing task-list read, unchanged;
   - HTTP 403 (`PermissionDenied`): **refuse**, new error `BackupCheckBlind`, nothing sent that changes anything, mutation slot released;
   - any other failure (timeout, 5xx, malformed body): the busy check is treated as unreadable: no refusal, and the result carries
     the existing warning `busy_check_unavailable`. Only a successful probe lets the code answer "no backup running" (the
     existing "False" answer). This keeps the one deliberate fail-open in 3.2 step 4 and adds no second one.
2. **New error** `BackupCheckBlind(PolicyDenied)`, code `backup_check_blind`, fixed message (no Proxmox text, no node name):
   "This token cannot see other users' tasks on this node, so a running backup cannot be ruled out. Grant the token Sys.Audit on
   the node (see the setup guide) or start the backup in the Proxmox web interface."
3. **Clone: the same probe, but warning only.** In `_clone` step 4 a 403 from the probe, or any failed probe, gives the existing
   warning `busy_check_unavailable` (inserted first, as now) and the call goes ahead. Reason: the clone busy check is advisory
   (Proxmox's lock rows and its atomic duplicate refusal are the controls; lab 4.2), so a refusal would add friction for no
   safety gain, but silence would be the same defect as the backup one. No new clone code, no golden effect.
4. **Shared helper** in `tools/_support.py`: `node_audit_visible(env, node) -> bool` (True on success, False on 403, and a third
   state for "unknown" or an `Optional[bool]`). Both tools use it, so one test set covers one rule.
5. **Start-up and doctor.** New `FindingKind.BACKUP_NODE_AUDIT_MISSING`, severity WARN (same table as `OPTIONAL_MISSING`),
   raised in `check_privileges` only when `backup_tools` is on **and** the tier allows `lifecycle`: the token holds `Sys.Audit`
   on no path that matches `_NODE_PATH_RE`. Fixed text, no path, no ID: "backup_tools is on at tier lifecycle or above and the
   token holds no Sys.Audit on a node. pve_create_backup will refuse, because it cannot see other users' running backups. Grant
   the role MCPNodeAudit on /nodes/<node>." The server still starts. In `cli/online.py` add `pve_create_backup` to the
   `PRIVILEGE_TOOLS["Sys.Audit"]` list so D-19 names it (the existing switch filter keeps it out when `backup_tools` is off).
   No new doctor id: D-18 (start-up lines) and D-19 (tier gap) carry it.
6. **Fail closed stays elsewhere.** The ruling 3.2 SHOULD (tighten the unreadable-list case to a refusal if the PVE 9 empty read
   proves stable) is **closed as "keep the warning"**: more than 700 reads in the lab could not reproduce an empty body, and the
   new probe removes the one reproducible blind case. Do not change `_running_backup`'s read-error handling.

### 1.4 Code change points

- `src/proxmox_mcp/errors.py`: `BackupCheckBlind`, `__all__`, and the error table in `tests/unit/test_errors.py`.
- `src/proxmox_mcp/tools/_support.py`: the probe helper.
- `src/proxmox_mcp/tools/backup.py`: probe in step 4; docstring paragraph 4 amended (the blind case refuses).
- `src/proxmox_mcp/tools/clone.py`: probe in `_clone` step 4, warning only.
- `src/proxmox_mcp/privcheck.py`: the new kind, severity, text, the check in `check_privileges`; module docstring table row.
- `src/proxmox_mcp/cli/online.py`: `PRIVILEGE_TOOLS["Sys.Audit"]` gains `pve_create_backup` (and the doctor test that pins the text).

No new endpoint (`NODE_STATUS` exists, tier read), no new privilege for any tier, no new Proxmox request shape other than one
extra `GET` per backup or clone call.

### 1.5 Golden effects (Security owns the goldens)

- `registry.golden.json`: no change (no tool, tier, endpoint or switch added).
- `output_models.golden.json`: **no change** (no new warning value; `busy_check_unavailable` exists in all three places).
- `mcp_surface_*.golden.json`: **no change if the tool description text is left as it is.** Do not edit the `pve_create_backup`
  description for this fix; the refusal message carries the instruction. If a developer edits any description, the matching
  surface goldens change and come to Security for regeneration and sign-off.
- Error codes are not in a golden; `tests/unit/test_errors.py` pins them and must list `backup_check_blind`.

### 1.6 Tests required (the live observation is the fixture)

Fixture, from the live run: a node where the token that makes the call has no `Sys.Audit`. For that token the status read
answers 403 and the task list returns only the caller's own rows; a running `vzdump` list job (empty task ID, another user) that
exists on the node is **absent** from that list. A second token with `Sys.Audit` sees the same job.

1. Blind token, idle-looking list (own rows only, other user's running list job hidden): `create_backup` refuses with
   `backup_check_blind`; the fake saw the node status `GET` and **zero** `POST` to the backup path; the mutation slot is
   released (a second call, after the fake is switched to sighted, proceeds).
2. Sighted token, other user's running list job visible: still `backup_busy` (existing test), and now with one status `GET`.
3. Probe fails with a timeout or 500, list read fine and empty: the call goes ahead **with** `busy_check_unavailable`.
4. Probe fails and list read fails: as 3 (existing unreadable case, now also through the probe).
5. Probe 403 on node A does not refuse a call for node B where the probe succeeds (the probe is per node and per call).
6. Mutants that must fail the tests: remove the probe; treat 403 as success; treat a probe failure as "visible" without the
   warning; run the probe after the `POST`; cache the probe result across calls; use a different node for the probe.
7. Clone: blind token: the call proceeds and `warnings == ["busy_check_unavailable", ...]`; sighted token with a running clone
   of the source: `clone_busy`; probe failure: warning. Mutant: drop the warning on a 403.
8. `check_privileges`: `backup_tools` on, tier `lifecycle`, no node `Sys.Audit`: one WARN `backup_node_audit_missing`, report not
   refusing; with `Sys.Audit` on a node path: none; tier `read`: none; `backup_tools` off: none; `Sys.Audit` on `/`: still the
   existing refusal. Doctor: D-19 text names `pve_create_backup` when the switch is on and not when it is off.
9. Live re-run by the lab (SHOULD, before the tag; MUST for the two facts): on both versions, confirm the status read answers 403
   for the blind token and 200 for the sighted token, that `create_backup` refuses for the blind token, and that it goes ahead
   (or answers `backup_busy` during a list job) for the sighted token.

### 1.7 Docs and CHANGELOG wording

- `docs/PROXMOX_SETUP.md` sections 13 and 14: add after the role commands: "These grants come **in addition to** the roles of the
  token's tier, including `MCPNodeAudit` on `/nodes/<node>` ([section 6](#6-set-the-acls)). Without `Sys.Audit` on the node
  Proxmox shows the token only its own tasks, so the server cannot see a backup that another user is running: `pve_create_backup`
  then refuses with `backup_check_blind`, the clone tools carry the warning `busy_check_unavailable`, and `doctor` warns (D-18,
  D-19)." In the section 13 example, add the line `pveum acl modify /nodes/<node> --tokens 'mcp@pve!backup' --roles MCPNodeAudit`
  (section 14: the same for the clone token), so that following the section literally gives a complete token.
- `docs/TOOLS.md`, `pve_create_backup`: Privilege line becomes "...the same pair `pve_list_backups` needs, and `Sys.Audit` on the
  node (every tier already needs it). No other new privilege." Check 4 gains: "If the token cannot see other users' tasks on the
  node (no `Sys.Audit` there), the call is refused (`backup_check_blind`) before any request that changes anything." Add the
  code to the error list. `pve_clone_*`: the `busy_check_unavailable` line adds "also when the token lacks `Sys.Audit` on the node".
- `CHANGELOG.md`, 1.2.0: under the new errors add `backup_check_blind`; under Known limits replace the busy-check bullet with:
  "The backup-busy check needs `Sys.Audit` on the node, which every tier already needs. Without it `pve_create_backup` is refused
  (`backup_check_blind`) and the clone tools carry `busy_check_unavailable`. The check is best effort across several server
  instances and scheduled jobs; the Proxmox backup lock remains the real control. If the task list cannot be read the call goes
  ahead with `busy_check_unavailable`." Under "Fixed during live testing" (or the nearest heading) one line, generic: "the backup
  busy check could not see other users' backups for a token without `Sys.Audit` on the node; now refused."

---

## 2. BUG 2 (Low): clone to a number that exists but is hidden from the token

### 2.1 What is true

The guest list the pre-check reads hides a guest outside the token's pools, so the new-number check passes, the `POST` goes out
and Proxmox refuses it synchronously with an HTTP 500 whose status-line text says the number exists. The product turns that into
`upstream_error` with "Outcome unknown: Proxmox may have applied the change...". Nothing changed (verified), so the message is
wrong and misleading, and the docs promise one answer ("an existing guest under the new number is refused with the same answer,
whatever it is"), which is not true for this case.

### 2.2 Ruling: **implement now, in 1.2.0** (SHOULD becomes "do in this release"; docs-only fallback in 2.5)

It is a small, local change; it removes a false "may have applied" claim from an operator-facing error and makes the docs true.
The rule is deliberately narrow so that no Proxmox free text is trusted beyond a match against a value the server already knows.

**Recognising the refusal.** In `_clone`, wrap only the `api.start_task(...)` call. Map when **all** hold:

1. the error is `UpstreamError` and its HTTP status is exactly 500 (not 595, not any other status);
2. the Proxmox reason text (the sanitized `upstream_errors` entry under the client's `_REASON_KEY`, already capped; never the raw
   response) contains the literal lowercase phrase `already exists`; and
3. the same text contains the **caller's `new_vmid`** as a whole number (digits not adjacent to other digits, e.g. a regex
   `(?<![0-9])<new_vmid>(?![0-9])` built from the validated integer, never from the text).

No other wording is read. A refusal that mentions another number, no number, or another condition is not mapped and stays the
existing `upstream_error` with outcome unknown. Two keys (phrase and own number) mean an unrelated 500 cannot be mistaken for
"taken" by accident, and the worst false positive is a harmless refusal that says "not available" for a number that, per Proxmox,
had a conflict anyway.

**What is returned.** A new `NewNumberTaken(TargetNotAllowed)` in `errors.py`: same code (`target_not_allowed`), same fixed message
as every other "not available" refusal, no `untrusted_text` (even with `include_untrusted_text` on), no VMID in the message, and
`mark_outcome_unknown` overridden to do nothing (as `CloneUnverified` does), so the call scope's `maybe_applied` cannot swap in the
"outcome unknown" text and set the flag. Raise it `from None` so no Proxmox text survives in the chain. The audit record keeps
tool, both numbers, storage and the outcome class; it must not store the reason text.

**No hidden-guest leak.** The answer text is identical to the answer for a visible guest, an allowlist refusal and a locked guest
the lists do not admit. The only thing it tells the model is "this number is not usable", which is what the tool already says
about every unusable number. Proxmox's wording (which can name the guest kind and number) never reaches the model or the log.
Residual: a free number succeeds while a taken one is refused, and a taken one costs one extra request; both are inherent to
Proxmox being the authority and are not a new disclosure.

### 2.3 Tests required

Fixture from the live run: the exact reason text Proxmox gave for a clone onto a taken, hidden number, for a VM and for a
container, on both versions (the lab records the two forms verbatim; the new number in the fixture is a generic one in range).

1. Both fixtures, hidden guest outside the pool, number in range: result is `target_not_allowed` with the fixed text, no
   `outcome_unknown`, no `untrusted_text` with the opt-in on, no Proxmox words and no number in the text, exactly one `POST`.
2. Same for a hidden guest holding a lock (the lab's "locked guest outside the pool" case).
3. Not mapped (stay `upstream_error`, outcome unknown): status 400, 595 and 502 with the phrase; status 500 with the phrase but
   a different number; phrase with a number that only contains the new number as a substring of a longer digit run (for example
   the new number followed or preceded by a digit); status 500 without the phrase; empty reason.
4. The audit line for the mapped case holds neither the phrase nor any Proxmox text.
5. Mutants: drop the status check; drop the number check; drop the phrase check; match the raw body instead of the sanitized
   reason; leave `mark_outcome_unknown` active.

### 2.4 Docs

`docs/TOOLS.md` keeps its sentence (it becomes true); add: "This includes a number that a guest outside your pools holds: the
server asks Proxmox and gives the same answer." CHANGELOG: one line in the clone entry. No new error code, so no golden change
and no error-table change.

### 2.5 Fallback

If the lab cannot record both exact reason forms on both versions, or the match proves brittle (a version words it without the
number), do **not** loosen the match. Ship docs-only: change the TOOLS.md sentence to "A guest the token cannot see under that
number gives `upstream_error` with the outcome-unknown text although nothing was changed; check the number in the Proxmox web
interface", add it to Known limits, and backlog the mapping. That is acceptable for the release (Low, no change made).

---

## 3. Info 3: D-18 prints both REFUSED and the zone WARNING for `SDN.Use` at `/sdn`, `/sdn/zones`, `/`

**Acceptable; no change required.** The verdict is right and fail-closed (the server refuses, doctor exits 8), and the refusal
line is the one that decides. The zone-level warning line is a true, secondary fact: `/access/permissions` expands a grant that
propagates from a higher path onto every path below it, so the same grant also shows as a grant on the zone path. Two lines are
noise, not a contradiction, and there is no weakening: the refuse line is printed first and cannot be hidden by the warning.
Optional polish (Sprint 6 backlog, no security value): print the zone warning only when no refused `SDN.Use` finding exists.
The docs may add one clause to section 14: "a grant above the bridge is refused; doctor may also show the zone warning for it."

## 4. Info 4: the disk pattern leaves out the EFI `ms-cert` option

**Add it, as a closed keyword set, in this release if the code story is open anyway; otherwise backlog (no release impact).** It
is informational, not secret, and a fixed enum. The API schema of both versions defines it as an enum of exactly: `2011`, `2023`,
`2023w`, `2023k` (default `2011`; `2023` and `2023w` are deprecated but valid). Rule: `"ms-cert": r"2011|2023|2023w|2023k"` in
`_QEMU_DISK` (full match, as the other keys), with a test beside `efitype` (each value shown, `2023K`, `2024`, `2023k;x`, empty
and a repeated key refused or left out as the module already does), and the key added to the list in `docs/TOOLS.md` (disk
lines). The pin test in `tests/unit/test_config_fields.py` against the output models must still pass; I expect no golden change
(the option is not named in a golden); if one does change, Security regenerates it. A value outside the set stays left out.

## 5. The `[unrecognised]` ISO name that contains a space

**Documented limitation is acceptable; no code change.** It fails safe (the value is hidden, not shown and not cut), the volume
rule is deliberately strict, and a file name with a space is rare. Docs: in the TOOLS.md "Disk lines" bullet add "a volume name
with a space" to the list of cases that give `[unrecognised]` (next to the host CD-ROM device and the host-path bind mount). No
CHANGELOG entry needed beyond Known limits if that list exists.

## 6. The wording changes from the live report

All approved as docs-only, with these conditions (generic wording; no addresses, IDs or flaw detail):

1. **CHANGELOG "Tested on".** Replace "have not been run against a live Proxmox yet" with: "The built `pve_create_backup`,
   `pve_clone_vm` and `pve_clone_container`, and the setup guide commands (sections 3 to 6, 13 and 14), were run against live
   single nodes of PVE 8.4 and PVE 9.3, with a real guest agent, and the findings were fixed before release (docs/TEST_REPORT.md).
   Clusters, HA-managed guests and Proxmox Backup Server storage were not tested with the built tools." Keep the "Known limits"
   bullet about clusters and HA.
2. **Sections 13 and 14 of the setup guide.** The grants are in addition to the tier roles and `MCPNodeAudit`; see 1.7.
3. **Guest agent lines ("not observed").** Update, do not remove, the conditional: "With a running guest agent, a snapshot-mode
   backup freezes and thaws the guest's file systems (verified on both versions). On PVE 9 Proxmox may also ask the agent to
   adjust the guest clock under the guest's own settings; this was not seen in the lab with a running agent on PVE 9.3." Apply in
   TOOLS.md (around the existing clock sentence), PROXMOX_SETUP section 13 and the CHANGELOG limits. Do not state that no clock
   adjustment happens.
4. **One sentence in the clone tool text.** Acceptable if it uses fixed generic wording and adds no Proxmox text. If it is in the
   tool **description** (the text a model sees), then `mcp_surface_clone_destructive.golden.json` (and any surface golden that
   embeds it) changes: send the diff to Security for regeneration and sign-off before merge. If it is only in `docs/TOOLS.md`, no
   golden effect.

---

## 7. Release path

**GO**, conditional on the MUST items below. Priority order:

| # | Item | Kind | MUST / SHOULD |
|---|---|---|---|
| 1 | BUG 1 control: shared probe, `BackupCheckBlind` and the backup refusal, clone warning, tests 1 to 8 (section 1.6) | **Code story** | **MUST** |
| 2 | BUG 1 start-up and doctor: `BACKUP_NODE_AUDIT_MISSING` warning and D-19 tool list (1.3 item 5), its tests | **Code story** (same story as 1) | **MUST** |
| 3 | BUG 1 docs: setup guide sections 13 and 14 (text and ACL line), TOOLS.md, CHANGELOG errors and Known limits (1.7) | Docs | **MUST** |
| 4 | Live re-check on both versions of the two facts in 1.6 item 9 (probe 403 versus 200; the refusal) | Lab (no code) | **MUST** (before the tag) |
| 5 | CHANGELOG "Tested on" rewrite, guest agent wording, `[unrecognised]` space sentence, the clone tool text sentence (section 6, 5) | Docs only | **MUST** (accuracy of release notes); a description edit needs a golden regeneration by Security |
| 6 | BUG 2 mapping, tests, docs line (section 2) | Code story | SHOULD, do now; fallback 2.5 if the lab cannot give both reason forms |
| 7 | `ms-cert` in the disk pattern (section 4) | Code, 3 lines | SHOULD, optional |
| 8 | D-18 duplicate-line polish (section 3) | Code | Backlog (Sprint 6), no release impact |

Order of merge: 1 and 2 together, then 3 and 5, then 6, then 7. Security re-signs the goldens (no change expected from 1 to 4;
a change from 5 only if a tool description is edited; from 7 only if a golden names the option) and re-runs the mutants listed
in 1.6 and 2.3 before the release PR.

## 8. Items for the user

None blocking. Recommendation, for information only: no user decision is needed because the new refusal applies to a privilege
every tier already requires and documents (`Sys.Audit` on the node); it changes no tier, scope or privilege table. If the user
prefers a harder start-up refusal for lifecycle tokens that lack node `Sys.Audit`, that is a one-line change to the severity of
`BACKUP_NODE_AUDIT_MISSING` and is **not** recommended (it would stop an upgraded read-and-list setup from starting).
