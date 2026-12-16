# Sprint 7 technical plan (PM)

Date: 2026-12-16. Author: Marcus (Project Manager). Basis: the code on `origin/main` at a7c404b (read, not run), `docs/PRODUCT_BACKLOG.md`, the Sprint 6 gate record (`docs/security/reviews/sprint-06-gate.md`, sections 6 and 7), `docs/RELEASING.md`, `docs/VERSIONING.md`, `docs/TEST_REPORT.md`, this folder's `AGENT_BRIEF.md`, `README.md` and the PO's `refinement.md` (read after my own pass, to share IDs), `../sprint-06/technical-plan.md` (format). Nothing was changed in the product repository and no test was run. File references are `path:line` on a7c404b. Wording about unfixed findings is generic on purpose; where a developer needs more, section 3 says so.

IDs: I use the PO's splits (`T-275.1`, `T-275.2`, `T-282.1`, `T-282.2`) and `T-283`. I add **T-284** (docs close-out, section 1 row 6); grep of the product repository at `origin/main` and of `~/agent-diaries` finds no `T-284` (RA-28).

Rules for every story (from the brief, repeated so a newcomer needs nothing else): own worktree, branch `s7-<branch>` from `sprint-7`; failing test first; the commit body names the mutant and the test that killed it; mutants run with `pytest <files> -n0 --no-cov -x`, bytecode cleared, file restored with a later mtime (RA-30); one full gate per branch at the end, `flock ~/.cache/proxmox-mcp-gate.lock make check PYTEST_WORKERS=4; echo rc=$?` as its own foreground command; goldens only by the Security Engineer, one commit each; RA-32 before changing what is refused (grep the old behaviour, name both flows); RA-35 for any search of random text. **Developers write no `CHANGELOG.md` line**: they put the entry text in the commit body and T-284 writes the notes once (the Sprint 6 T-270 lesson, RA-29).

## 1. Where I differ from the PO or the records (read first)

| # | Record says | Code or file says (evidence) | Consequence |
|---|---|---|---|
| 1 | T-272: "today only the envelope is tested" | `tests/unit/test_unknown_tool_dev.py:139-158` makes the audit write fail and asserts that no `proxmox_mcp.policy` log record (message and every extra, `repr(vars(record))`) holds the planted name. `Policy.refuse_unknown_tool` (`src/proxmox_mcp/policy.py:1372-1402`) never receives the name, so no mutant inside it can log it | T-272 is done on main except one thin point: the formatted stderr line itself (the JSON formatter output) is not captured. **0 points, close with this evidence**, or 1 point for a `capfd` check through the real formatter. PO decides |
| 2 | T-281: "the description says so" | The container text is **1017 characters** (`tests/security/mcp_surface_clone_destructive.golden.json`, `pve_clone_container`); the gate is 1024 (`tests/security/test_mcp_surface.py:524`). Appending a clause breaks the gate | Rewrite the shared clause in `_COMMON` (`src/proxmox_mcp/tools/clone.py:518-529`) at equal or shorter length, e.g. "pool is required with a pool list and refused without one" in place of "pool is required when pools are restricted" (+15 characters: 1032, too long; shorten another clause by 8 or more). The test names the exact length after the change |
| 3 | T-275.2 / QT-S6-07: constant-zero fields "removed or justified" | If either field is an output field (`dropped` is the obvious kind: `src/proxmox_mcp/tools/_support.py:147`, ten list models), removing it is a **major** change (VERSIONING, "Removing ... output field") | Only "justified" (comment and a pinning test) is open for a minor or patch release. Removal waits for a major |
| 4 | README: "T-280 may be mostly done" | Half true. HD-16's run is in `docs/TEST_REPORT.md:656-658`. But `docs/RELEASING.md`, "Verification record: 1.0.0", still says `gh attestation verify` "was not run"; AC-03 (the download check pins less than its text claims) is untouched | T-280 stays 1 point: the stale record line, the AC-03 command, one run on 1.3.0 after publish |
| 5 | Gate record section 6 item 4 and the RELEASING open item: AC-04 is confirmed by "the Security Lead and the Senior Manager" | README: the four Quality and Security leads are **not started** in Sprint 7 | Nobody named in the record can give the second confirmation. The Senior Manager must name who stands in (the team's Security Engineer is the obvious choice) or start the Security Lead for this one item. Track A blocks on it |
| 6 | Sprint 6 precedent: one docs writer | No close-out story in the refinement; T-273, T-275.1, T-275.2, T-281, T-282.x, T-279 all touch `CHANGELOG.md`, and four touch `docs/TOOLS.md` | **T-284 (2 points, new)**: one writer after the code merges writes the Sprint 7 `## Unreleased` section (on top of 1.3.0), the golden list under "Security-relevant", and checks each TOOLS/SR sentence a story wrote |
| 7 | Track A "0 points" | The release commit must also change two tests that pin today's state: `tests/unit/test_docs_versioning_output_rule.py:26-30` asserts the first heading is `## Unreleased`; `tests/unit/test_docs_releasing_open_items.py:37-43` asserts exactly three open items. And `README.md:9,86,93` say 1.2.0 | Track A is real work: 1 point (PO counts it or not). Exact steps in section 6 |
| 8 | T-254: 2 points | `check_terminal` is 15 lines (`src/proxmox_mcp/cli/ask.py:75-90`); one probe test exists (`tests/unit/test_cli_init_pty_dev.py:155-175`) | 1 point |

## 2. Per story

Format per story: what the code is now, the change, the failing test and the mutant that must die, points, golden, behaviour and release class (VERSIONING), model.

### T-274 Registry enforces the new entry's property; denylist fuzz (3)
- Now: the entry `EndpointId.CLUSTER_NEXTID` (`src/proxmox_mcp/endpoints.py:557-563`) allows the one key `vmid`; nothing in `Endpoint` (`:355-466`) or `_check_registry` (`:783-806`) makes a key mandatory, so a bare read can only be stopped by its caller (`src/proxmox_mcp/tools/clone.py:380-403`). The comment at `:557-560` also still calls the privilege "a placeholder until the live table records it"; the table recorded it (`TEST_REPORT.md`, Sprint 6 Block A: no privilege beyond a valid token). That is QS6-LIVE-8's registry half: fix it here, same file.
- Change (a): a new `Endpoint` field `required: frozenset[str]` (default empty), checked in `__post_init__` (`required <= params`, not pinned) and in `validate_params` (a missing required key raises `InputValidationError`, key named, no value). `_check_registry` refuses the nextid template unless `required == {"vmid"}` ("refused at load"). Change (b): new file `tests/fuzz/test_fuzz_denylist.py` (keeps clear of T-277's fuzz edits) that draws unregistered paths of the sensitive classes and asserts `forbidden_matches` is non-empty for each; it runs in `make check` through `make test` (the default Hypothesis profile; `make fuzz` is the long run). If it finds a class the patterns miss, the pattern is added to `_ANY_METHOD_PATTERNS` (`:99-139`) in the same branch.
- Tests and mutants: `tests/unit/test_endpoints_nextid.py` gains "a prepare without `vmid` is refused" (mutant: the required check removed from `validate_params`) and "a registry copy whose nextid entry lacks `required` fails `_check_registry`" (mutant: the load check removed); the fuzz kills "one backstop pattern deleted" (pick one per class). Fuzz under 10 s; fixed derandomized seed or say why a chance match cannot happen (RA-35).
- Golden: `tests/security/registry.golden.json` gains `"required": []` on 43 entries and `["vmid"]` on `cluster_nextid` (44 lines, all additions; the serializer picks up new dataclass fields, `tests/security/test_registry_golden.py:70-80`). `test_golden_file_invariants` (`:124`) should assert the nextid entry's `required`: that test file is Security-owned, so the developer hands the diff over. If Security prefers no new field, (a) becomes a hard-coded check in `_check_registry` plus `validate_params` and no golden moves; Security decides before the developer starts.
- Behaviour: none visible (no call path sends the read bare today). Release: patch; the golden change is listed under "Security-relevant". Model: **Sonnet** (the registry is central, but every call path is covered by existing tests that fail loudly).

### T-273 Output shaping follow-ups (3)
- Now: `_shape_tags` (`src/proxmox_mcp/output.py:438-464`) with the work bound `work = (cap + 2) * TAGS_MAX` (`:447`); the identifier types (`:704-721`) are bound by length only (`_identifier_validator`, `:655-660`).
- Change (a) S6L-4/HD-07: in every cut case of `_shape_tags`, a shown tag is a whole item of the original string, or the list ends in the marker and the item itself carries the cut. (b) S6L-10: bind the one identifier-like field to its known form (validator plus `Field(pattern=...)` so the schema shows it); off-form is handled as identifiers are today (a single read refuses as `upstream_invalid_data`, a list leaves the row out and counts it in `dropped`). (c) QT-S6-06: a test pins the work bound at its exact value: input of length `work` versus `work + 1` with a separator placed so that only the exact bound gives the expected list.
- Tests and mutants: a table test over every cut case (over-count, off-class item, over-length item, input cut by the bound) asserting `each shown tag in original_items or tag ends with marker` and that a cut list ends in the marker (mutant: show a partial item unmarked); the bound test (mutants: `cap + 3`, `TAGS_MAX + 1`, `>=` for `>`); a form test for the field (mutant: the pattern dropped). Existing tests to grep first (RA-32): `tests/security/test_label_clip.py`, `tests/security/test_output_models.py`, `tests/tools/test_dropped.py`. Both flows: single-record read (refusal) and list read (row left out, `dropped` counts it).
- Golden: `tests/security/output_models.golden.json`, only added `pattern` keys on the bound field (one per model that carries it, repeated per tool); (a) and (c) move nothing. Behaviour: yes, values shown change. Release: **minor** ("filtering the values shown"), "Security-relevant" entry naming the field and the rule. Model: **Opus**: three consecutive findings came out of this function family; the cut, the secret-tail masking (`sanitize_text_ex`, `:297-330`) and the bound interact.
- Blocked in part: (b) needs the field named (section 3).

### T-276 Clone pre-check tests (2)
- Now: `_says_taken` (`src/proxmox_mcp/tools/clone.py:360-369`) is status `== 400` and key `"vmid" in upstream_errors`; fixtures in `tests/fixtures/nextid_live.py` hold the status, reason, `vmid` texts and message, not whole bodies; the leak list `PROXMOX_WORDS` (`tests/tools/test_clone_nextid.py:69`) lacks the 9.3 wording ("guest ID", "in use"; one test adds them inline at `:383`, the list itself does not).
- Change: (a) kill the surviving mutant on the one unpinned axis of the taken match (QT-S6-05); (b) fixtures hold the full recorded answers and a replay test sends each through the fake, the client and the pre-check, failing if one body is shortened (QS6-LIVE-3); (c) add the 9.3 wording to `PROXMOX_WORDS` and to any other leak list that the refusal and audit tests read (`:217`, `tests/tools/test_clone_answers_alike.py`) (QS6-LIVE-4).
- Tests only; the mutants are in `_says_taken` and in the fake route (`tests/fakes/pve.py`, the nextid route). No golden. No release entry beyond "Tests and records". Model: **Sonnet**. Blocked in part: (a) and (b), section 3.

### T-277 Test hardening (3)
- (a) S6L-9: the hostile corpus (`tests/security/test_untrusted_output.py`, scenarios from `:140`) covers again the output field it lost and the regression class that passes today. (b) QT-S6-08: the older fuzz property that searches drawn text the way T-266 fixed (`git show 4f5d74a`) is rewritten to compare whole values; candidates are the `in` / `not in` searches of drawn values in `tests/fuzz/test_fuzz.py` (for example `:733-743` and the planted-value checks in `_assert_config_error_is_safe`, `:760` onward); plus the RA-35 grep over `tests/` written into the commit. (c) AC-02: the renewed guest check of `pve_create_backup` (`src/proxmox_mcp/tools/backup.py:254-262`) is tested today only with no allowlist and with `allowed_pools` (`tests/tools/test_backup_create.py:333-420`); add the VMID-allowlist set-up and `wait=True` (mutant: `env.guests.renew()` at `:258` removed; must fail in each new test).
- Tests only; three runs of the changed fuzz file, rc read. No golden. Model: **Sonnet**. Blocked in part: (a) and (b) need the field, the class and the property named (section 3); (c) is not blocked, but "the most common set-up" is my reading (VMID allowlist), confirm.

### T-275.1 Free-number answer of the wrong type (2)
- Now: `_number_is_free` (`clone.py:380-403`) raises `NewNumberTaken` (`target_not_allowed`, the allowlist text) for any 200 that is not the number as text (`_is_the_number`, `:372-377`). Stale text: `NewNumberTaken`'s docstring (`src/proxmox_mcp/errors.py:348-356`) still describes the pre-T-267 path (a POST refused with HTTP 500); `_number_is_free`'s docstring says "There is no retry" while the client retries a GET up to `GET_RETRIES = 2` on a non-TLS connect error (`src/proxmox_mcp/client.py:92-93,175,540`) (QT-S6-12).
- Change: a 200 whose `data` is not a `str` is `upstream_invalid_data` (the existing class, `errors.py:646`) with no Proxmox text; a `str` that is not exactly the number stays `NewNumberTaken`. Both still send no POST. Docstrings corrected against `TEST_REPORT.md`.
- RA-32: `test_an_answer_that_is_not_exactly_the_number_is_not_free` (`tests/tools/test_clone_nextid.py:428-440`) asserts `target_not_allowed` for all of `NOT_CLEAN` (`:307-310`); split the list into wrong-type and wrong-text. Flows: VM and container tools (`@BOTH`), with and without `include_untrusted_text`. Mutants: the type branch treats an integer as free (POST goes out); the type branch maps to `target_not_allowed`.
- Golden: none (runtime text). Behaviour: an error code changes for an answer Proxmox does not give today. Release: **patch** ("a wrong error text"). Security signs the text. Model: **Sonnet**. Blocked in part: which types count as "wrong type" (section 3); my split above is a proposal.

### T-281 Clone description says `pool` is refused without a pool list (1)
- Change in `_COMMON` (`clone.py:518-529`) within the 1024 limit (row 2 of section 1). Test: a surface test asserts the sentence for both tools and their lengths (mutant: the sentence removed).
- Golden: `tests/security/mcp_surface_clone_destructive.golden.json`, two `description` lines; no other surface file holds the clone tools. Release: patch, golden listed. Model: **Sonnet** (same branch as T-276; Haiku would do if alone).

### T-283 Reference check for "SR-NN item N" (2)
- New `scripts/check_sr_items.py` (name grepped free: `ls scripts/`), called from the `traceability` target (`Makefile:31-32`) beside `scripts/check_traceability.py`, which is the parsing precedent. Must pass on main; a planted bad pointer in a temporary copy fails. Mutants: resolve against the wrong section; skip the comma form. No golden; no release entry. Model: **Sonnet**.

### T-282 / D8 Settings from the environment while `clone_tools` is on
- Now: `load_settings` (`src/proxmox_mcp/config.py:887-920`) refuses only `PROXMOX_MCP_ALLOWED_STORAGES` while `backup_tools` or `clone_tools` is true in the file (`:905-910`). `clone_tools` itself is file-only (`_FILE_ONLY_KEYS`, `:147-157`), so it is always known before the environment is merged. No test combines the clone switch with these three variables (grep of `tests/` for the three names: hits in `test_config.py`, `test_pools_config.py`, `test_server_dev.py`, `test_cli_doctor_parity_dev.py`, `test_fuzz_scope.py`, `test_pool_names_private.py`, none with `clone_tools`). `print-client-config` writes none of them (`src/proxmox_mcp/cli/client_config.py:8-12`).
- **T-282.2, refuse (2 points):** generalise the loop at `:905`:
  ```python
  _CLONE_FILE_BOUNDS = ("allowed_storages", "allowed_vmids", "allowed_pools", "confirm_destructive")
  if values.get("clone_tools") is True:
      for key in _CLONE_FILE_BOUNDS:
          if key in from_env:
              raise _fail(f"{ENV_PREFIX}{key.upper()} is not accepted from the environment while "
                          f"clone_tools is true; set {key} in the config file.")
  ```
  (keep the existing `backup_tools` check for `allowed_storages` as is.) Tests in `tests/unit/test_clone_config.py` beside `:87-91`: each of the three refused with the switch on, whatever the value (including one equal to the file's and the stricter `require`); each accepted with the switch off. Mutants: one key left out; the check keyed on `backup_tools`; the check after `values.update(from_env)`. Docs: `config.py` docstring (`:53-66`), `docs/CONFIGURATION.md` (`clone_tools` row, `:526`), `docs/TOOLS.md:1262`, `docs/security/THREAT_MODEL.md` T-CLONE-1 residual (`:125`), SR-41, and an upgrade step. **Breaks:** every set-up with `clone_tools = true` in the file and any of the three variables set (typically `PROXMOX_MCP_CONFIRM_DESTRUCTIVE=client` in an MCP client's server block): the server and `doctor` exit with the config error until the value is moved into the file. **Release class: major** under VERSIONING (the documentation says today that these can come from the environment, so this is not "refusing what the documentation already refused"), unless the owner grants a named exception as for 1.2.0's backup volumes.
- **T-282.1, warn (2 points):** in `load_settings`, record which of the three came from the environment while the switch is on (a pydantic private attribute on `Settings`, never a field, because `Settings` forbids unknown keys; the developer checks a private attribute can be set on the frozen model, else a module-level tuple returned beside it); `security_warnings()` (`:668-720`) adds one line per key naming the key, never the value. `doctor` prints the same warnings, so `tests/unit/test_cli_doctor_parity_dev.py` needs a case. Tests: each key warns, none from the file, none with the switch off. Mutants: warn on a file value; one key missing. Breaks nothing. **Release: patch** (stderr warning lines are not in VERSIONING's interface list).
- Cheaper still: (i) documentation only (status quo, 0 points); (ii) only `confirm_destructive = client` from the environment refused, the one bound the owner's acceptance rests on (SCV-2) — still a break for exactly those users, same release question, 1 point; (iii) a `doctor` finding only, no start-up change (1 point, patch). My recommendation agrees with the PO: T-282.1 now, T-282.2 in the next major after the warning has shipped (the VERSIONING deprecation path). **The owner decides.** Model for either: **Sonnet**.

### T-275.2 Hygiene and the list-handler order (2)
- AC-07: `list_tasks` checks each row's `id` against its UPID (`_check_id_matches_upid`, `src/proxmox_mcp/tools/tasks.py:139-150`) for every row before `filter_by_allowlist` (`:205-217`). Change: run it on the rows that passed the scope decision, as the other list handlers do. RA-32: grep `tests/tools/test_tasks_row_id_cap.py`, `tests/tools/test_tasks*.py`, `tests/security/test_identifier_scoping.py` for the old order; flows: no allowlist (unchanged: the row is in scope) and an allowlist that hides the row (the read now succeeds). Check the HD-04 four-case sentence (`docs/TOOLS.md`, SR-23) and its pinning test still hold. Mutant: the check moved back before the filter.
- QT-S6-07 / S6L-I2: the dead guard and the two constant-zero fields: justify with a comment and a pinning test (section 1 row 3), or remove the guard if it is not an output field. Release: patch (a list that failed now answers). Security signs the order change. Model: **Sonnet**. Blocked in part: the locations (section 3).

### T-279 Cut-length sentence (1)
- The sentence is in `docs/TOOLS.md:126-133`, SR-23 (`docs/security/SECURITY_REQUIREMENTS.md:281`) and `CHANGELOG.md:24-27`; the code is `sanitize_text_ex` (`src/proxmox_mcp/output.py:297-330`). Visible gap: the sentence keys on "a value over its cap" (raw), but the clip applies to the cleaned text, so a raw value over the cap that cleans down under it is shown whole and unmarked. A test in `tests/security/test_label_clip.py` (next to `:550-575`, which already pins the "shorter than the cap" case) pins each sentence clause. Whether this is AC-06's point is in section 3. Docs only, patch. Model: **Sonnet** (needs to read the code).

### T-280 Release verification, remaining scope (1)
- `docs/RELEASING.md`: correct "Verification record: 1.0.0" (the attestation check ran on 2026-12-15 with gh 2.107, `TEST_REPORT.md:656-658`); make the "Verify a release" commands pin what the text claims (AC-03). Run once on 1.3.0 after publish; agents have no network, so the Senior Manager runs it with the user-local gh. After the 1.3.0 merge (it shares `RELEASING.md` with Track A). Model: **Sonnet** writer. Blocked in part: AC-03 (section 3).

### T-284 Docs close-out (2, new)
- After every code branch merges: a new `## Unreleased` section above `## 1.3.0` in `CHANGELOG.md` from the commit bodies, every moved golden listed under "Security-relevant", the T-282 upgrade step if any, and a read of each TOOLS/SR sentence a story wrote against its code. Model: **Sonnet**.

### Older rows

| Row | Code now | Plan | Pts | Golden | Release | Model |
|---|---|---|---|---|---|---|
| T-253 check-only mode | `token import` writes in `write_files` (`src/proxmox_mcp/cli/token_import.py:591-612`), which first calls `make_default_parent` (creates the folder); `init` the same (`src/proxmox_mcp/cli/init.py:414-470`) | A `--check` option that runs `require_targets_free`, the intake and `_plan`, then stops before `write_files`. Design points for Security: the secret is still read (and a pipe is used up; the `_lost`/`_CONSUMED_BUNDLE` texts at `token_import.py:701-703` must say so); the default folder must not be created. Test: a tmp tree snapshot (paths, modes, mtimes) is identical before and after, for every refusal and for success; exit codes equal a real run. Mutants: `write_files` called; `make_default_parent` called | 3 | none | **minor** (new CLI option) | **Opus** (secrets path) |
| T-254 terminal check | `check_terminal` (`cli/ask.py:75-90`); the only direct test is the probe test (`tests/unit/test_cli_init_pty_dev.py:155-175`) | Point `intake.TTY_PATH` at an openable non-terminal (`/dev/null`) and assert `RefusedError`; mutant: the `tcgetattr` call removed. Also kill "call at `init.py:432` removed" if no test does | 1 | none | none | **Haiku** |
| T-268 doctor zone line | `_clone_network_kind` (`src/proxmox_mcp/privcheck.py:516-524`); findings built in `check_privileges` (`:651-715`) | Drop `CLONE_NETWORK_ZONE` findings when a `CLONE_NETWORK_PATH` finding exists. Test in `tests/unit/test_clone_privcheck.py` (near `:216-250`) with a grant at `/` that propagates to a zone. Mutant: the filter removed | 1 | none | patch | **Haiku** |
| T-271 process wording | `CloneHandle` docstring (`clone.py:97-105`, "The ruling's flat result"); also `(T-152 R-2)` in the metrics point docstring (`src/proxmox_mcp/tools/qemu_read.py:464`) | Plain wording in both docstrings | 1 | `output_models.golden.json`: four `description` lines (two copies each). After T-273's pass on the same file | patch | **Haiku** |
| T-272 | see section 1 row 1 | close, or `capfd` check | 0 (1) | none | none | **Haiku** |
| T-258.2 backup lock | `create_backup` (`src/proxmox_mcp/tools/backup.py:216-279`) | A per-node `asyncio.Lock` held from the busy check (`:248`) to `start_task` (`:263`); a second call on the same node gets `backup_busy` at once (no waiting). Same-process only | 2 | none | patch | Sonnet. I agree with the PO: decline (Info, Proxmox's node lock is the control) |
| T-263.1 | (a) model `pattern` on network fields; (c) record-level list of cut fields | (a) weaker than the parser (row text); (c) is the D-A option the owner rejected | (a) 2, (c) 8 | (a) output golden | (a) patch | not this sprint |
| T-263.2 | `_volume` (`src/proxmox_mcp/tools/_config_fields.py:82-93`) has no form for a host CD-ROM or a bind-mount host path | Showing a host path to the model is a disclosure question for Security first; the CD-ROM half alone is 1 point | 2 | none | minor (shown values) | not this sprint |

## 3. Where a developer is blocked without private detail

The Senior Manager supplies a generic statement (a field name, a function, an axis; no reproduction) for these. Everything else in this plan can start from the public record.

| Story | What is missing | Without it |
|---|---|---|
| T-273 (b) S6L-10 | Which output field, and its known form | Cannot start (b); (a) and (c) can |
| T-276 (a) QT-S6-05 | Which axis of the taken match the surviving mutant changes | The developer can enumerate mutants of `_says_taken` and pin all; slower, may still miss the recorded one |
| T-276 (b) QS6-LIVE-3 | What "the full recorded answer" holds (status line, which headers, body bytes) | The raw outputs are not in the repository (`TEST_REPORT.md`, Sprint 6 window); only the docstring of `nextid_live.py` describes the body |
| T-277 (a) S6L-9 | Which output field left the corpus and which regression class passes | Cannot start (a) |
| T-277 (b) QT-S6-08 | Which fuzz property | Candidates listed above; a hunt |
| T-275.1 S6L-7 | Which answer types the finding means by "not the number" | My split (non-`str` versus wrong text) is a guess |
| T-275.2 QT-S6-07 | Where the dead guard and the two constant-zero fields are | Cannot start that half |
| T-279 AC-06 | What in the sentence is inexact | The gap in T-279 above is my reading |
| T-280 AC-03 | What the download check pins less than it claims | The PO's reading (the reader checks repository, workflow and tag by eye) is plausible |
| T-274 (b) S6L-I1 | Which unregistered sensitive path classes the backstop misses | The fuzz can be built from the pattern list; the missed classes would not be in it |

## 4. Points (1/2/3/5/8)

| ID | PO | PM | Note |
|---|---|---|---|
| Track A (1.3.0) | 0 | 1 | release commit and two test edits; PO decides whether it counts |
| T-280 | 1 | 1 | |
| T-274 | 3 | 3 | |
| T-273 | 3 | 3 | (b) blocked until named |
| T-276 | 2 | 2 | |
| T-277 | 3 | 3 | |
| T-275.1 | 2 | 2 | |
| T-281 | 1 | 1 | rewrite, not append |
| T-283 | 2 | 2 | |
| T-282.1 | 2 | 2 | or T-282.2 at 2 after D8 |
| T-275.2 | 2 | 2 | justify, do not remove an output field |
| T-279 | 1 | 1 | |
| T-272 | 1 | 0 | done on main; 1 if the `capfd` check is wanted |
| T-284 (new) | n/a | 2 | docs close-out |
| **Committed** | **23** | **25** (24 without Track A) | |
| Stretch: T-253 3, T-271 1, T-254 2/1, T-268 1 | 7 | 6 | |

Against counted 21, 36, 24 (Sprints 4 to 6) this is inside the range, with Security as the limit (four golden passes: T-281, T-274, T-273, T-271 if taken).

## 5. Conflict map, branches, waves, merge order

Shared files: `tools/clone.py` (T-275.1, T-281, T-271), `tests/tools/test_clone_nextid.py` (T-276, T-275.1), `endpoints.py` (T-274 only, with the QS6-LIVE-8 comment), `output.py` (T-273; maybe T-275.2), `tools/_support.py` (T-275.2 if `dropped` is involved), `tools/tasks.py` (T-275.2), `config.py` (T-282 only), `tests/tools/test_backup_create.py` (T-277 (c); T-258.2 if taken), `tests/fuzz/` (T-277 edits `test_fuzz.py`; T-274 adds its own file), `output_models.golden.json` (T-273 then T-271), `docs/RELEASING.md` (Track A then T-280), `docs/TOOLS.md` and SR text (T-273, T-275.2, T-279, T-281 none, T-282), `CHANGELOG.md` (Track A, then T-284 only).

| Branch | Stories (in order) | Dev model | Golden pass |
|---|---|---|---|
| `s7-release-1.3.0` (from `origin/main`, not `sprint-7`) | Track A | Sonnet (integrator) | none |
| `s7-clone` | T-276, T-275.1, T-281, then T-271 if stretch | Sonnet | surface (T-281); output (T-271, after T-273) |
| `s7-registry` | T-274 | Sonnet | registry |
| `s7-output` | T-273 | Opus | output |
| `s7-tests` | T-277, T-272 close | Sonnet | none |
| `s7-refcheck` then `s7-config` | T-283, then T-282.x after D8 | Sonnet | none |
| `s7-hygiene` | T-275.2 (after `s7-output` merges) | Sonnet | none expected |
| `s7-docs` | T-279, T-280 (after 1.3.0), T-284 last | Sonnet | none |
| stretch `s7-cli`, `s7-small` | T-253; T-254 + T-268 | Opus; Haiku | none |

Machine: 8 cores, 11 GB, one full gate at a time (about 4 minutes; the last took 223 s), so at most 4 developers plus the Security Engineer. Nine branches and Track A are about ten gates, roughly 40 minutes of serial gate time in total; the lock (`flock`) makes them queue, and mutation runs (`-n0`, single files) fit between.

| Wave | Agents (max 5) | Work | Exit |
|---|---|---|---|
| 0 (now) | Integrator (Track A); Security Engineer; D1 `s7-clone`; D2 `s7-registry` | Track A to a PR-ready branch; Security rules on T-274's field and starts the golden queue with T-281 | Track A handed to the owner; queue order fixed |
| 1 | Security Engineer; D1; D2; D3 `s7-output` (Opus); D4 `s7-tests` | D3 starts (a) and (c) before the S6L-10 statement arrives | T-276, T-275.1, T-281, T-274 reviewed |
| 2 | Security Engineer; D3; D4 → `s7-refcheck` then `s7-config`; D5 `s7-hygiene`; writer `s7-docs` (T-279) | T-282.x once D8 is answered; T-280 after the 1.3.0 publish | all committed code merged |
| 3 | writer (T-284); QA (duplicate audit, slowest tests); integrator; stretch devs if reserve is unused | close-out | review, retro, velocity |

Merge order into `sprint-7` (integrator; `make check` rc=0 read in its own command before each push): 1 `s7-tests`; 2 `s7-clone` with the surface golden commit; 3 `s7-registry` with the registry golden commit; 4 `s7-refcheck`; 5 `s7-output` with the output golden commit; 6 `s7-hygiene` (rebased on 5); 7 `s7-config`; 8 stretch; 9 `s7-docs` (T-284 last). Golden queue for the Security Engineer: T-281, T-274, T-273, T-271. After each, sha256 of the golden checked against the value Security signed (RA-03).

## 6. Track A: main to a taggable 1.3.0

Main a7c404b differs from the gate's final tip `f147186` in docs and one docs test only (`git diff --stat f147186 a7c404b`: 8 files, none under `src/`), so the gate's code verdict carries over.

Steps (integrator, own worktree):
1. `git worktree add <path> -b s7-release-1.3.0 origin/main`
2. `pyproject.toml:3` `version = "1.3.0"`; `uv lock` (moves `uv.lock:1221`); `uv lock --check; echo rc=$?`.
3. `CHANGELOG.md`: line 3 `## Unreleased` becomes `## 1.3.0 (YYYY-MM-DD)` (date from the Senior Manager); lines 5-8 (the "development branch ... not set" paragraph) become the one or two sentences the template asks for; the "Security-relevant" opening must not keep "the release number and date are not set". Headings otherwise stay (1.2.0 also carried an extra heading).
4. `README.md:9,86,93`: 1.2.0 to 1.3.0. Optional: the status line of `docs/security/ATTACK_SURFACE.md:3`.
5. `tests/unit/test_docs_versioning_output_rule.py:26-30`: replace the "Unreleased" test by one that the first heading is `## X.Y.Z (YYYY-MM-DD)` and X.Y.Z equals `[project].version`.
6. `docs/RELEASING.md` open items: tick "The version and date" with the number; tick the AC-04 line only after both confirmations (section 1 row 5). The final-gate line **cannot be ticked in the commit it describes**: either tick it in the first commit on `main` after the tag with the rc lines, or reword it to point at the gate record of the tagged commit. `tests/unit/test_docs_releasing_open_items.py:37-43` changes from three open items to what is left (one or two).
7. On the final commit: `flock ~/.cache/proxmox-mcp-gate.lock make check PYTEST_WORKERS=4; echo rc=$?`, then `make repro; echo rc=$?`, `make build; echo rc=$?`, `make sbom; echo rc=$?`, `make audit-canary; echo rc=$?`, each read.
8. Hand-off: branch and sha to the Senior Manager. The PR, merge, CI on `main`, tag `v1.3.0` and publish are the owner's. After publish: the post-publish check and T-280's run (Senior Manager, gh 2.49 or newer).

Conflict with Sprint 7: none in code (no story changes `src/` that Track A touches). Two files are shared: `CHANGELOG.md` (handled: no story writes it before T-284) and `docs/RELEASING.md` (T-280 waits for the merge). If `sprint-7` is cut from a7c404b before 1.3.0 is on `main`, the integrator merges `main` into `sprint-7` once (a docs-only diff) before `s7-docs` starts; no rebase. If D8 is answered "refuse now", T-282.2 must **not** go into 1.3.0 (major).

Release of Sprint 7 itself: 1.4.0 if T-273 or T-253 lands (minor), 1.3.1 otherwise; T-282.2 forces a major or an owner exception.

## 7. Risks

1. Security is the pipe: four golden passes, two refusal-text sign-offs (T-275.1, T-275.2), one config decision. Order fixed above; T-271 and T-275.2 slip first.
2. Private-detail blocks (section 3) on six stories. Ask once, at planning, for all of them together.
3. AC-04 confirmation has no named second confirmer this sprint (section 1 row 5); Track A waits on it.
4. T-281's 7-character headroom: a naive append fails the surface gate.
5. T-275.2 drifting into removing an output field (major).
6. No Quality and Security leads: RA-34 second reader on every test commit; QA's audit is the only independent read.

Hand-off: technical-plan.md written; next step for the Manager and the SM is planning.md (RA-39).
