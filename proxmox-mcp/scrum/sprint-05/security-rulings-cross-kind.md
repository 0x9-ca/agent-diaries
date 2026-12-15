# Sprint 5 Security ruling: clone onto a number held by a hidden guest of the other kind

Author: Security lead (s5-sec-live). Date: 2026-12-15. Status: ruling, binding on the release path unless the user overrides.
Inputs: the generic live diary (`diaries/live-lab/s5-live2.md`), the lab's private note (read only; its detail is not copied here),
the earlier ruling (`security-rulings-live.md`, BUG 2), and the code on `origin/sprint-5` at fa9ed27 (`tools/clone.py`, `pools.py`,
`tools/tasks.py`). Generic wording only: no addresses, IDs or flaw detail.

Verdict: **acceptable residual for 1.2.0, with a one-clause docs caveat, a Known limits line and a Sprint 6 ticket. No code change
before the release. GO for the release path.** Severity stays Low.

## 1. Ruling and reasons

**Finding.** A VM clone onto a number held by a container that the token cannot see (outside its pools, inside the VMID range) is
accepted by Proxmox (HTTP 200, a task starts) and the task fails. The product returns `ok: false`, `exitstatus: "error"`, not the
fixed `target_not_allowed` text. Every other hidden-number case seen live (container onto a hidden guest, VM onto a hidden VM) is
refused at once and mapped to `target_not_allowed`. Nothing is left behind.

**Is it an information leak that must be fixed first? No.**

1. *What the caller learns.* Only that the number is not free, and (by comparing with the same-kind case) the kind of the hidden
   guest. "Not free" is already learnable without this case: the same call onto a hidden guest of the same kind gives the fixed
   "not available" answer, which is deliberately identical to an allowlist refusal, and a free number simply succeeds. So the one
   new bit is the guest kind at a number the caller already knows is occupied. No name, pool, node, status or count is exposed.
2. *Nothing from Proxmox reaches the model.* `exitstatus` is reduced to the closed set `OK`, `WARNINGS`, `error` in `_clone`; the
   result holds only validated arguments. The task log line that names the guest is returned only through `pve_get_task_log` and
   only when the operator turned on `include_untrusted_text`; that line holds nothing but the number and node the caller supplied.
   That opt-in is the existing, documented free-text channel and is not widened by this case.
3. *The signal is weak.* `error` is also the word for every other failed clone task (disk, storage, lock timeout, race). With
   `wait` false (the default) the call returns a started task and no failure at all; the failure shows only on a later status read.
   The caller cannot tell "taken by a hidden container" from other failures without the opt-in log text.
4. *No new route to the same fact.* `clone_busy` is told only for guests the allowlists admit, so it is not a side channel for hidden
   guests. The product has no tool to create a guest at a chosen number other than the clone tools themselves.
5. *Cost of the late failure.* On PVE 8.4 a full disk copy runs before the failure; PVE 9.3 fails at once. The copy is bounded by the
   existing space rule (the storage must hold the source size plus 5 percent reserve), is on an operator-listed storage, needs a
   confirmed call, and the temporary disk is removed by Proxmox. It is a wasted-work and noise cost on a path that needs a confirmed,
   in-range, deliberate request; it is not data exposure, not a state change and not a bypass of any allowlist.
6. *Why not fix it now.* A fix by reading the failed task's log is the wrong shape: it parses Proxmox free text in a second place,
   adds a request, can only apply when the caller waits, and arrives after the task has started and (on 8.4) after the copy, so it
   would change the wording of a failure, not prevent it. A real fix is a pre-check, which needs a new endpoint (registry entry, tier,
   surface and registry goldens, all Security-owned) and a live check on both versions. That is a design change, not a late patch
   for a Low item. A late edit also risks the clean live evidence of the two current controls.
7. *Visible cross-kind number.* Not tested live. By code it is refused before any request: `_source_row` calls `snapshot.has_row(new)`,
   which looks at any row of any kind, then returns `target_not_allowed` (or `clone_busy` for an admitted locked guest). The
   docs sentence is therefore true for it. A unit test should pin this (section 4).

## 2. Fix specification (not required now; this is the Sprint 6 design)

Preferred: **pre-check, not log mapping.**
- Before the clone `POST`, ask Proxmox whether the number is free, cluster wide and for every kind, using a read that is open to any
  authenticated user and does not depend on pools. The candidate is `GET /cluster/nextid` with the `vmid` parameter (Proxmox
  answers with an error when the number is taken). The behaviour and the privilege must be **verified live on PVE 8.4 and 9.3**
  before the story is accepted; this ruling does not assume them.
- Fail closed: a taken answer (or any answer that is not a clean "free") gives the fixed "not available" refusal with no Proxmox text;
  a failed read is `upstream_error` with the existing outcome rules, not a go-ahead. The ruling 2.2 recognition rule for the
  synchronous refusal stays as the second control.
- Needs: one registry entry limited to that method, path and the one parameter, with `registry.golden.json` and the surface goldens
  regenerated by Security; unit tests with the live reasons as fixtures (hidden CT for VM clone, hidden VM, free number, read failure,
  token without the privilege); mutants: skip the check, treat an error as free, send the clone before the check.
- Rejected shapes: reading `pve_get_task_log` text to map a failed task; matching "already exists" on a task result; any broader text
  match. If a task-result mapping is ever added, it must apply only to `exitstatus` error, match the same phrase plus the caller's own
  whole number, and still raise no Proxmox text.

## 3. Wording (accepted residual)

**`docs/TOOLS.md`, clone section (the "Both numbers are scoped" bullet).** Replace "whatever it is" with:

> whatever it is, except that a VM clone onto a number held by a container outside your pools is accepted by Proxmox and the task
> then fails (`ok: false`, `exitstatus: error`, nothing left behind)

and end the following sentence with "(for that one case see above)", so it reads: "This includes a number that a guest outside your
pools holds: the server asks Proxmox and gives the same answer (for that one case see above)."

**`CHANGELOG.md` 1.2.0, Known limits, new bullet:**

> - A VM clone onto a number held by a container that the token cannot see (outside its pools) is not refused at once: Proxmox starts
>   the task and the task fails (`ok: false`, `exitstatus: error`, no further detail), and on PVE 8.4 only after the disk copy; Proxmox
>   removes the temporary disk and nothing is left behind. Every other clone onto a number held by a hidden guest is refused at
>   once with `target_not_allowed`. Planned: a pre-check that covers both kinds.

**Sprint 6 backlog row (`PRODUCT_BACKLOG.md`/Sprint 6 list; ID to be assigned by the PO):**

> Clone: refuse a taken number of either kind before the request. A VM clone onto a number held by a hidden container is accepted
> and the task fails late (after the disk copy on PVE 8.4). Add a cluster-wide, kind-independent free-number pre-check (endpoint
> and privilege to be verified live on PVE 8.4 and 9.3), mapped to the fixed `target_not_allowed` text; new registry entry and golden
> regeneration (Security); live re-check of the visible and hidden cross-kind cases. Severity Low; Security sign-off on the endpoint.

## 4. Tests and goldens for the release

SHOULD (cheap, test-only; may follow with the release PR if time is short, not a blocker):
1. VM clone, new number visible and held by a container: `target_not_allowed`, zero `POST`; same for a container clone onto a VM, and
   a locked admitted guest still `clone_busy`. (Pins the code reading in 1.7.)
2. VM clone, `POST` returns a task, waited task ends `error`: result `ok: false`, `exitstatus: "error"`, no Proxmox text and no
   `untrusted_text` in the result, the new number in the handle is the validated argument. (Pins the current honest-failure shape so a
   later change is deliberate.)

Golden effects: **none**, no code, tool, description, endpoint or output field changes. The `pve_clone_vm` description is not edited.

## 5. Release path

**GO** (version bump, PR, tag). The finding is Low, fails honest and closed (no state left, no Proxmox text, no allowlist bypass),
needs no code, and the docs and CHANGELOG edits above make every statement true. Conditions: the two docs edits in section 3 are in
the release PR (MUST, accuracy of the notes); the two tests in section 4 are SHOULD; the Sprint 6 row is recorded.

## 6. Decisions for the user

None blocking. Recommendation, for information: accept the residual as ruled; the only alternative (a pre-check now) adds an endpoint
and golden changes to a release that otherwise needs none, for a Low item, and is better done and live-checked in Sprint 6.
