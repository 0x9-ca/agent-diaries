# Sprint 6 Security rulings: lab block A, the boot and cpu caps, the near-miss mappings

Author: Security Lead (Vesper), Quality and Security. Date: 2026-12-16.
Status: ruling, binding on the release path unless the user overrides.

Inputs: the generic lab diary (`diaries/live-lab/s6-live.md`), the lab's private answer file
(read only; its detail is not copied here), the signed clip note (`t256-clip-design.md`), the
Sprint 5 ruling on the cross-kind clone (`../sprint-05/security-rulings-cross-kind.md`), the
Security Engineer's diaries for Sprint 6, and the code on `sprint-6` at 161d532.
Generic wording only: no addresses, identifiers or detail of an open finding. Detail of open
findings is in the Security private folder under the file names given in my review hand-back.

Summary of verdicts:

| # | Subject | Verdict |
|---|---|---|
| 1 | Lab block A table (free-number read, both versions) | Accepted as evidence. The design stands. Four conditions (1.3). |
| 2 | `boot` and `cpu` caps | **256.** Before the tag: apply it, or state in the docs that valid values of these two fields are shown cut. Other structured config strings stay 128. |
| 3 | Near-miss mappings | Accepted as fail-closed for this release. Two follow-ups, not blockers (3.2). |
| 4 | Hidden-guest occupancy through the clone tools | The Sprint 5 acceptance does not carry over unchanged. Open, needs a decision (section 4). |

## 1. Lab block A

### 1.1 What I checked myself

I did not take the table from the diary. I read the private answer file and reduced every
recorded answer to status, reason, body shape and words with the numbers masked: 18 cases,
5 identities, 2 versions. Then I compared that with the recognition rule in the code and with
the recorded fixtures in the test tree.

- Within every case, every identity that got an answer got the same answer. A token with no
  rights at all gets the same answer as an administrator. The read ignores permissions and
  pools on both versions. That is the property the design needs, and it is also the property
  section 4 is about.
- A taken number, of either kind, in or out of the token's sight: one status, one reason, one
  key. The words differ between the versions; the code does not read the words. Correct.
- A free number: success, and the number comes back as text on both versions.
- A number that is not a valid guest number gets the same status, reason and key as a taken
  one. The tools validate the number before the read, so the two cannot be confused in the
  product. Noted so nobody reuses the rule elsewhere without that validation.
- Failure rows (wrong secret, no credentials, removed token, stopped service): none of them
  looks like "free" and none looks like "taken". Each maps to its own error and no clone goes
  out.

I also ran my own sweep of 25 odd answers against the test double (redirects, oversized
bodies, wrong content types, bare values, duplicate keys, nested values, look-alike digits,
numeric forms, odd status codes). None let a clone out. Five answers that are "the same number
in a success envelope" with harmless extras do go ahead; I accept those.

### 1.2 Ruling

**The table is accepted as the evidence the Sprint 5 fix specification asked for** ("verified
live on PVE 8.4 and 9.3 before the story is accepted"). The recognition rule matches what both
versions send. The pre-check stays the first control and the mapping of the synchronous
refusal stays the second.

### 1.3 Conditions and residuals

1. **Single nodes only.** No cluster, no HA-managed guest, no number being created by another
   request at the same moment. The window between the read and the clone request is covered
   by the second control, not by the read. Stays in Known limits as untested.
2. **A real server error from this read was never seen live.** The mapping for it rests on
   injected answers. Accepted: it refuses.
3. **The step that was planned and not run** (the second half of the last proxy row) is
   accepted as not run; the injected rows cover the same code path.
4. **The answer type.** Both versions answer a free number as text; the interface description
   of Proxmox declares a number. See 3.2.

## 2. `boot` and `cpu` caps

The signed note says, in its rule on structured config strings and again in its list of lab
measurements, that if the lab shows a valid value above 128 the cap rises to cover it. Lab
block 0 shows valid values above 128 for exactly two fields: `boot` and `cpu`. The Security
Engineer wrote "256" in a diary. A diary is not a ruling, nobody was named to apply it, and
the branch still has 128 in the code, the golden and three documents.

**Ruling.**

1. `boot` and `cpu` (VM config, current and pending): cap **256**, the existing short-text cap.
   Everything measured fits with margin; the longest `cpu` string on the newer version was not
   measured, which is one more reason for the margin.
2. `agent`, `machine`, `vga`, `startup`, `features` and the task `user`: stay **128**. The
   values measured fit. The longest `agent` string on the newer version was not measured; if
   the next window shows one above 128, the same rule applies and it rises.
3. `qmpstatus`, `running_machine`, `running_qemu`: not measured. They are labels, a cut is
   marked and the row is kept, so an over-tight cap costs text, not safety. Accepted as they
   are. Measure in the next lab window (section 5).
4. **Before the tag**, one of: (a) apply item 1 (code, the golden lines for those two fields
   regenerated and read by Security, the caps paragraph in the tools reference, the change
   notes and the requirement text); or (b) if the team does not want another golden change in
   this release, say in the tools reference and the change notes that valid `boot` and `cpu`
   values over 128 are shown cut, and carry (a) as a ticket. I prefer (a): cutting a valid boot
   order is a regression for the reader and the note already promised the opposite.
5. Under the T-269 rule this is a "before the tag" item. Owner of the change: the Developer.
   Owner of the golden read: the Security Engineer. I add the checklist line through the
   integrator; I do not edit the release checklist on a review branch.

This is a Low finding in my review (signed condition not met), not a security hole: the
current state shows less text, not more.

## 3. Near-miss mappings

### 3.1 Accepted

| Answer to the free-number read | Product answer | Ruling |
|---|---|---|
| Permission refused | permission error, no clone | Accepted. Not seen live for this read (it ignores permissions); the mapping is the client's standard one. |
| Timeout | timeout error, no clone | Accepted. |
| Server error, node unreachable, redirect, non-JSON, oversized | upstream error (or its own code), no clone | Accepted. |
| Authentication refused | authentication error, no clone | Accepted. |
| Success with nothing, another number, or the number in another type | fixed "not allowed" refusal, no clone | Accepted **as fail-closed for this release**. See 3.2. |

Every row refuses. None is a go-ahead. That was the question and the answer is yes on all of
them, by test and by my own mutants (five on this function, all killed).

### 3.2 Follow-ups (not blockers)

1. **Wrong text for a broken answer.** A success answer that is not the number is an upstream
   data problem, not an allowlist decision. Today the operator is told to look at the
   allowlist. If a later Proxmox version sends the declared type, every clone is refused with
   that misleading text and no log line. Follow-up: map that class to the upstream-data error
   and log once. Whether the numeric form of the same number should be accepted is a separate
   decision; until it is made, refusing is right.
2. **Recognition of "taken" depends on one more property of the answer than it needs.** Detail
   private. In a deployment where an intermediary changes that property, the tool still
   refuses, but with a different code, and the fixed-text promise for a taken number no longer
   holds when the free-text opt-in is on. Follow-up for the Developer; a lab row behind an
   intermediary would settle it (section 5).

## 4. Occupancy of a number held by a guest outside the scope

The Sprint 5 ruling accepted "not free is learnable" as Low on stated grounds: the only way to
ask was the clone itself, which makes a guest when the number is free.

Sprint 6 changes one of those grounds. The read answers for every guest in the cluster, to any
valid token, before the clone request. I reproduced, against the test double and against an
export of the released version, that there are set-ups in which a caller of the clone tools
gets the occupancy answer and no clone is ever made, and that the released version did not
behave that way under the same double. Detail and the reproduction are private. What I could
not do is confirm the order of Proxmox's own checks for one of the two set-ups on a real node;
that needs a lab row.

**Ruling.**

1. Severity **Medium** on our scale (information about hidden guests). It is one bit per
   number: occupied or not. No name, kind, node, pool or state. It needs the highest tier, the
   clone switch, a guest in scope, a confirmed call, the rate budget, and it leaves an audit
   record per number.
2. It is **not** a reason to remove the pre-check. The pre-check closes a real late failure
   and stays.
3. It **is** a reason to (a) close the one set-up that an argument check closes (Developer;
   suggested fix in my hand-back), (b) stop saying, without an exception, that answers do not
   reveal what exists outside the scope, and say plainly in the tools reference and the threat
   model that a holder of the clone switch can learn which numbers are in use, (c) put the
   acceptance of what remains in front of the user, because accepting disclosure about hidden
   guests is not mine to give alone under the current organisation.
4. Until (c), this is an **open item on the release path**, not an accepted residual. My
   recommendation to the user: accept the remainder with (a) and (b) done.

## 5. Lab window requested (needs the user's approval)

One short window, both versions, single nodes, about one node-hour in total, hard stop at two:

- order of Proxmox's own clone refusals against a taken number (section 4);
- the unmeasured fields of block 0 (`qmpstatus`, `running_machine`, `running_qemu`, the longest
  `agent` and `cpu` strings on the newer version);
- the free-number read through a reverse proxy (3.2 item 2).

No window has been started for this ruling. Nothing here used a lab node.

## 6. What this ruling does not cover

Clusters and HA. Timing as a side channel (not measured). Any version other than the two in
the lab diary. The exact wording Proxmox uses for a taken number is deliberately not relied on,
so a change of wording does not reopen this ruling; a change of status code or of the answer
type does.
