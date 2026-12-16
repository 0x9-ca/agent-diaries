# Sprint 7: Security Engineer's rulings before the build

2026-12-16, Security Engineer (`s7-sec`). Each ruling was checked against the code at a7c404b, not against the plan's
description of it. Generic wording; where a developer needs detail that does not belong here, it is in the team's local note
under the same story id.

Read: `AGENT_BRIEF.md`, `rulings.md` (R6 to R8, R13, R19), `technical-plan.md` and `manager-review.md` (T-273, T-274,
T-275.1, T-275.2), `src/proxmox_mcp/endpoints.py` (patterns, `Endpoint`, registry, `_check_registry`, `PreparedRequest`),
`src/proxmox_mcp/validation.py` (template grammar), `src/proxmox_mcp/tools/clone.py` (free-number read), `tools/tasks.py`
(`list_tasks`), `tools/storage.py` (`list_storage`), `tools/_support.py` (`build_page`), `errors.py`, `policy.py` (error
boundary and audit outcome), `output.py` (identifier types), `tests/security/test_registry_golden.py`,
`tests/unit/test_endpoints_dev.py` (E-3 tables), `docs/TOOLS.md` (identifier rules, clone step 6), `docs/PRODUCT_BACKLOG.md`
(roadmap), `docs/TEST_REPORT.md` (live length table).

## 1. T-274 (a): a required-key field on the registry entry (R8 confirmed)

**Ruling: R8 stands. Add the field; keep a load-time check as well.** A hard-coded check alone is refused.

Why the field: the property then shows in the registry golden, where every reviewer of a registry change already looks, and
the next endpoint that must never be sent without a scoping key uses the same mechanism instead of a second special case.
Why also the load check: the field alone could be dropped from the entry in the same commit as its golden line. With the load
check, dropping it needs a code change in `_check_registry` and a change in the Security-owned golden invariants as well.

What to build:
- `Endpoint.required: frozenset[str]`, default empty. It is a dataclass field, so the golden serializer picks it up
  (`test_registry_golden.py` `_serialize_registry`); 44 added lines, `["vmid"]` on `cluster_nextid`, `[]` elsewhere.
- `Endpoint.__post_init__` refuses, at construction:
  1. `required` that is not a `frozenset` (`TypeError`, as for `params`);
  2. `required` that is not a subset of `params`;
  3. `required` that shares a key with `pinned` (a pinned key is always sent by the server; requiring it of the caller is
     meaningless and would make `validate_params` demand a value it then overwrites);
  4. `required` that contains `delete`.
- `Endpoint.validate_params` raises `InputValidationError` naming the missing key, never a value, when a required key is
  absent. It belongs in `validate_params`, not in `prepare`, so the client's send-time re-validation enforces it too
  (`client.py` calls `validate_params` again before sending).
- `_check_registry` refuses the import unless **every** registry entry whose template is the free-number path has
  `required == {"vmid"}`. Key the check on the template, not only on the enum member, so a second entry on the same path
  cannot escape it.

Mutants that must die (one test each): the required check removed from `validate_params`; check 2 removed from
`__post_init__`; the load check removed from `_check_registry`; the load check keyed on the enum member only (a second
entry on the same template passes).

Golden: I regenerate `registry.golden.json` and add to `test_golden_file_invariants` (Security-owned): the free-number entry
is exactly that template, `GET`, `read`, `params == required == ["vmid"]`; and `required` is a subset of `params` for every
entry, checked independently of `endpoints.py`. The developer does not edit that file. Release: patch, golden listed under
"Security-relevant"; no visible behaviour (no call path sends the read bare today).

## 2. T-274 (b): the denylist backstop, class by class

Rule I applied. The pattern list forbids what this project never offers at any tier: channels into a host or guest, host
control and host or cluster configuration, credentials, fetches made by the host on a caller's behalf, host logs, and data
creation or destruction outside the offered tools (mostly as writes). It does not forbid plain reads of guest, node or
storage state that the registry could reasonably add at the read tier: each such addition already needs a Security-signed
golden change, and a pattern there would only make the next reviewed feature fight the backstop. No new pattern may match a
registered entry (the import already enforces this) or a path the roadmap plainly needs.

Outcome for the classes in the local note (counts here, class names there):
- **Covered (4 classes):** the pattern list must forbid them. Three for every method, one for writes only (its read is a
  registered entry and stays allowed). Reasons: host log data (same class as the node logs already forbidden); host settings
  (same class as the DNS, hosts and time paths already forbidden for every method); creation, copy, protection change or
  deletion of stored volumes outside the offered tools; migration internals (same class as the migration tunnels).
- **Left out (10 classes, plus the near names):** each is a read the project could reasonably offer, or a power action of a
  class already registered, or is already refused by another control (the template grammar, the placeholder pattern, the
  write-only patterns, or a Security-owned golden invariant). One of them is left out against my own first instinct:
  the cluster storage definitions. The E-3 decision kept their read open, tests pin that, and the token already holds the
  audit privilege there; whether any answer field is a credential on 8.4 or 9.x is **not established from the repository**,
  and the class is reopened if the lab shows one.
- **Missed by the note (3), added to the list:** a node-level subtree whose cluster-level twin is already forbidden; a
  host-side fetch class added in PVE 9.x (endpoint names to be confirmed against the 9.x API schema before the pattern is
  written: they are not in this repository); and a spelling gap in two existing write-only patterns, which match only the
  placeholder spelling of the node segment and the two literal guest kinds, not a literal node name or the guest-type
  placeholder. Widen those two patterns to any single node segment and to the placeholder as well; the exact-template
  exemptions (clone, backup create, QEMU pause) stay exact.

What the fuzz must do (`tests/fuzz/test_fuzz_denylist.py`):
- Draw from a class table: for each covered class, every spelling of the node segment (placeholder and a literal name), of
  the guest kind (both literals and the placeholder), with and without a trailing sub-path, and every method the class is
  forbidden for. Assert `forbidden_matches(template, method)` is non-empty. Prefer exhaustive enumeration of that small
  product; if Hypothesis draws the literal parts, derandomize it (RA-35 then needs no argument).
- A **must-stay-allowed table**, asserted empty for `GET`: every left-out read class, the node and storage usage reads that
  roadmap rank 5 needs, and the registered reads nearest each new pattern (the guest config read beside the node settings
  pattern, the storage content list beside the volume-writes pattern, the metrics reads beside any graph pattern). A pattern
  written too wide then fails here, not in review.
- One mutant per class: delete that class's pattern; the fuzz must fail. Under 10 s, inside `make test`.

## 3. T-275.2: both list handlers check identifiers only on rows that passed the scope decision

**Ruling: yes, for both handlers, one rule.** The identifier check runs on every row that passed the scope decision, before
the item cap, and an in-scope row that fails it still fails the whole call with `upstream_invalid_data`. A row outside
scope is never checked, counted or logged.

- "Scope decision" for the task list: `filter_by_allowlist` and then the guest-ID rule (a task the by-ID tools would refuse
  is not listed). For the storage list: the `allowed_storages` filter. With no allowlist every row is in scope, so the
  behaviour without allowlists is unchanged.
- "Before the item cap": rows past the cap are in scope and reachable by paging, so a malformed one still fails the call; the
  outcome of a call then does not depend on `max_list_items` for in-scope data.
- The check keeps raising. It must not become a drop: on the storage list the constant-zero `dropped` is constant **because**
  the check raises (R6: comment and pinning test), and on the task list `dropped` keeps its documented meaning (over-cap
  identifier rows only). The over-cap rows of the task list stay exempt from the check, as today.

What a caller learns. Today, one malformed row the caller may not see fails the caller's whole call: the caller learns that a
hidden row exists and is malformed, can locate it by paging, and loses the list while it is there. After the change, a
hidden row changes nothing in the answer, the error, `total` or `dropped`. A malformed row inside the caller's scope still
fails the call and is still logged as a security event, so detection is kept for every row the server would use. The loss
is the security-event line for malformed rows outside scope; the other list handlers (`build_page`) already accept that.

`total` and `dropped`: no change in meaning. A call that failed only because of a hidden row now succeeds, with `total` and
`dropped` equal to those of the same call with that row absent.

Tests: a hidden malformed row, the whole output compared with the same call with the row removed; an in-scope malformed row,
call fails, exactly one warning record, no upstream value in it; the same in-scope row placed past the cap, call still fails;
no allowlist, as today. Mutants: check moved back before the filter; check moved after the cap; check turned into a drop
(storage `dropped` would move). Before changing anything, grep the tests for the old order (RA-32) and update the four-case
identifier sentence in `docs/TOOLS.md` (and SR-23 where it repeats it): the task-row comparison applies to rows that passed
the allowlists. Release: patch (a list that failed now answers). I sign the order change on the branch read.

## 4. T-275.1: any success answer that is not exactly the number (R7 and R19 confirmed)

**Ruling: R7 and R19 stand, integer included.** A free-number read that returns success with anything other than the
number as its plain decimal text is `upstream_invalid_data`, and no clone request is sent. Only the recorded live shape
(the number as text) lets the clone go out; anything else means the answer did not come from Proxmox as recorded, and a
destructive call must not go ahead on it. An integer could be "the number" from a changed Proxmox, and refusing it costs
availability, not safety: the clone fails closed with a clear code and the operator sees a security event.

**Signed text** (exactly the class default; no new message, no per-site override):

| key | value |
|---|---|
| `category` | `upstream_error` |
| `code` | `upstream_invalid_data` |
| `message` | `Proxmox returned data that failed validation.` |
| `http_status` | absent |
| `outcome_unknown` | absent (no write was attempted; the error boundary sets it only after a write) |
| `untrusted_text` | absent, with and without the operator opt-in; nothing of the answer is kept |

Unchanged: the taken shape (status 400 and an error on `vmid`) keeps `target_not_allowed` with its fixed text; a failed read
keeps its own error. Add no log call: the policy layer already writes one warning line for a security-event error, and the
test asserts exactly one, holding no upstream value.

Cases the table test must hold, each with no clone request sent: an integer equal to the number; `true`; another number as
text; the number with a leading zero, a sign, surrounding space or a trailing newline; the number in non-ASCII digits; a
float; `null`; an object; a list. Mutants: an integer counted as free (the request goes out); the branch mapped back to
`target_not_allowed`; the type check loosened to a text comparison after conversion.

**Audit outcome: moving these from the denied kind to the error kind is right.** The denied kind records a decision about
the caller (policy, allowlist, tier, confirmation). A malformed upstream answer is not a decision about the caller; recording
it as a denial would hide an upstream fault among routine refusals. The policy boundary already maps any non-policy error to
the error kind, so this follows from raising the right class. The commit body says so, and a test pins the record's outcome.

What a caller can learn: no new bit. On a real node a free number gives the number and a taken one gives the 400 shape, so a
malformed success answer does not depend on whether a guest holds the number. The documented one bit per number (SR-41
item 3) is unchanged.

Docs: clone step 6 in `docs/TOOLS.md` says today that any other answer gives the allowlist text; change that clause, and the
two stale docstrings the Manager names, in the same branch.

## 5. T-273 (b): can the proposed form refuse a value a real node sends?

**From the repository: no recorded value would be refused, but the form should change.**

- Established here: the live schema table in `docs/TEST_REPORT.md` records the field at 40 characters, and the live
  config-change run records a real value accepted back as 40 hex characters. The fake produces 40 lowercase hex characters.
- **Not established from the repository:** the letter case of live values (only the length is recorded), whether every
  9.x release still produces 40 characters, and whether any other read of a registered endpoint returns the field with
  another form. I know of no Proxmox release that sends anything but 40 lowercase hex characters here, but that is not
  evidence in this repository.
- The proposed form differs from the input rule the registry already applies to the same key (exactly 40 or exactly 64 hex
  digits, either case). Ruling: **the output form is that same language**: 40 or 64 hex digits, either case, matched whole.
  Then everything shown can be sent back, and nothing the server would accept back is refused on read. Accepting upper case
  costs nothing (hex cannot carry text) and removes the one way the form could refuse a real value: a whole single-object
  read failing on letter case. Lengths 41 to 63 are refused, as the input rule refuses them.
- Two traps: match on the **raw** value, before any cleaning (cleaning normalises some non-ASCII digits and letters into
  ASCII, which would then pass); and match the whole string (`fullmatch` or `\Z`; a plain `$` accepts a trailing newline).
  The schema `pattern` is for display in the golden; the refusal is the before-validator's.
