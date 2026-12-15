# Sprint 3 planning

Date: 2026-12-14 | PO: manager (mgr-dev) | SM: scrum | Work branch: `sprint-3` (from `release-1.0.0`)
Source: the PO's backlog, the manager's scope and order, `refinement.md`. Commitment and order
are the PO's; the waves are the SM's proposal. Status: **approved by the PO 2026-12-14; re-planned after V-8 and T-165 (below); option A chosen**: G-1 folded into T-170; T-242 accepted; T-240 added as the
last item and first to descope (1 point, total 33 plus the 9-point reserve); G0-2 done on
`release-1.0.0` (distribution `proxmox-mcp-0x9`), no reserve cost. G-2, D2, D4, D5 go to the Senior
Manager. Work branch `sprint-3`; developers must not push.

**Sprint goal (PO decision, option A):** a new user of the public repository can report a problem or a
vulnerability and be routed correctly; a release follows a written, checked process; a private CA
needs no hand edit; and the privilege model for backups is reviewed, specified and tested, so that
Sprint 4 can add listing, creating and cloning on top of it. (Listing backups itself moves to Sprint 4.)

## Committed stories (in the PO's order)

| Rank | Story | Pts | Owner (role) | QA | Security gate | Ready? |
|------|-------|-----|--------------|----|---------------|--------|
| 1 | T-236 Community health files | 3 | docs | link and content scan | review of text | after D4 |
| 2 | T-237 Security policy flow | 2 | docs + sec | mock advisory | Security owns the text | yes |
| 3 | T-238 Release hygiene | 3 | docs + dev | dry run on `dist/` | sign the text | yes; verification part needs the tag |
| 4 | T-228 Private CA in `token import` | 2 | dev | mutants in the story | yes, before merge (trust path) | yes |
| 5 | T-239 Hygiene bundle (T-230, T-231, T-232) | 4 | dev | mutants in the story | batch review | yes |
| 6 | T-241 `--help` lists the subcommands | 1 | dev | test in the story | batch review | yes |
| 6a | T-243 Refusals before the secret is read | 3 | dev (dev-A, after T-228) | stdin-unread test per refusal | yes, before merge | yes |
| 6b | T-165 Security pre-review of M7 (clone, backup, restore; Security side, docs only) | 5 | sec | - | is a review | yes; user said D3 yes |
| 7 | T-233 Test harness debt | 3 | qa | QA Lead audit | none | yes |
| 8 | T-166 Explain F-2 (re-scoped: docs and a test asserting the limit) | 3 | dev + qa | lab | V-8 answered | yes |
| 9a | T-170a Backup policy first: `backup_tools` file-only switch (default off), privcheck tables, SR-35 and SR-37 text, `allowed_storages` mandatory when on, tests | 3 | dev (dev-B, after T-166) + sec | mutants per table row | yes, before merge | yes; T-165 passed |
| 9b | T-170b `pve_list_backups` tool (registry, goldens, volume-id pattern, owner VMID checks, untrusted notes) | 5 | dev | forged-volid corpus | yes, before merge; goldens | **moved to Sprint 4** |
| 9c | T-170c Docs (what the privilege pair allows), QA corpus, live check on PVE 8 and 9 with a real backup and the three path-split roles | 4 | qa + docs + lab-ops | live | review | after T-170b; **moved to Sprint 4** |
| 10 | T-242 Security review and gate | 3 | sec | - | is the gate | yes |

Committed points: **41** (33 active, 8 on hold) | Reserve for Quality and Security findings: **9** | Total: 50, or 42 while T-170 is on hold |
Velocity: 44, 46 (average 45). The 32 are about 71 % of the average, so a sprint that gains
unplanned fix work, as Sprints 1 and 2 both did, still fits.

Not in the sprint: T-240 (1 point, the README "if something goes wrong"
section and weekly triage; the brief did not list it, see decision 4), clone, backup creation,
restore, guest-agent reads.

## Re-plan after V-8 (2026-12-14)

V-8 says listing backups needs `Datastore.AllocateSpace` and `VM.Backup`, which no tier role holds
and SR-35 forbids granting. T-166 becomes a docs and test change (explain F-2; the strict xfail is
replaced by a test asserting the limit). **T-170 is on hold, not dropped:** it needs the PO and
Security to accept a new privileged role, and the manager has taken that to the Senior Manager and
the user. Nothing builds on T-170 until then.

| | Points |
|---|---|
| Active committed (T-236, T-237, T-238, T-228, T-239, T-241, T-233, T-166, T-242, T-240, T-243, T-165) | 33 |
| On hold (T-170) | 8 |
| Reserve for Quality and Security findings | 9 |
| Active plus reserve | 42 of an average velocity of 45 |

T-243 (3) was added by the PO from the freed points. Headroom is now 8 points; it is **not used** further: no new scope without the PO's say. If the privileged role
is accepted, T-170 returns (8) and the plan is back to 42. The sprint goal's last clause (list
backups) is suspended with it; the rest of the goal stands. The Security pre-review T-165 stays out
(D3 is open). The descope order loses its T-170 line; T-240 and T-241 remain the first to go.

### User decisions, 2026-12-14 (all yes)

D4 contribution policy and D5 support and versioning, as recommended. **D3 yes:** an optional, more
privileged role for listing and creating backups and for cloning, only after the Security
pre-review T-165; restore stays a later, separate decision. T-165 (5 points, Security side, docs
only) is now in Sprint 3. T-170 stays **on hold until the pre-review passes**, then runs under that
role. Clone and create-backup are next sprint.

**Capacity warning (SM):** if T-170 returns, the total is 33 + 8 + 9 reserve = **50, over the 45
average**, and the reserve is untouched. Headroom is now 3 points. If T-170 returns late, the PO
should choose between moving it to Sprint 4 and descoping T-240, T-241, then T-239. The PO decides
when the pre-review reports. The sprint goal's "list backups" clause stays suspended until then.

### Queued by the Quality and Security Manager (not committed, not estimated)

QS-SEC-11, QS-SEC-12, QS-LIVE-2 and QS-LIVE-1 are queued as fix stories after the docs stories. They
get IDs and points when their text arrives; they come out of the 8 points of headroom and the
reserve, and the PO places them. Their plans are local-only, so records here stay generic.

### Re-plan of T-170 after the T-165 pre-review (2026-12-14)

T-165 passed with eight conditions: a file-only `backup_tools` switch (default off); privcheck tables
and SR-35 and SR-37 text first, with tests; `allowed_storages` mandatory when on; no new endpoint
(storage content pinned to backups); a strict volume-id pattern, owner VMID through `allowed_vmids`
and the pool check, `notes` untrusted; docs say what the privilege pair allows; a live check on PVE 8
and 9 with a real backup; Security reviews the implementation. Three optional path-split roles
(MCPBackupStorage, MCPGuestBackup, MCPGuestClone). Clone is `destructive` tier, create-backup is
`lifecycle`; both are next sprint.

The conditions make T-170 larger: 3 + 5 + 4 = **12 points** (was 8; the SM's estimate, not the
team's). Capacity:

| Option | Committed now | With reserve (9) | Against 45 |
|--------|---------------|------------------|------------|
| A (recommended): T-170a only in Sprint 3; T-170b and T-170c to Sprint 4 | 33 + 3 = 36 | 45 | at the average, no headroom |
| B: all of T-170 | 33 + 12 = 45 | 54 | 9 over; needs T-240, T-241, T-239 and T-233 (11) descoped |
| C: T-170a, and T-170b and c as a stretch that starts only when T-170a is merged and the reserve is not being used | 36 | 45 | stretch goes in only by PO decision |

SM recommendation: A or C. T-170a has value on its own (the privilege model for Sprint 4's clone and
create-backup rests on it), keeps Security's text first, and Sprints 1 and 2 both spent their slack on
unplanned fixes. Under A the goal's "list backups" clause moves to Sprint 4. Dev capacity: dev-A is on
the T-228, T-243, T-239, T-241 chain (10 points); dev-B takes T-166 then T-170a; T-170b would need
dev-B again or a third developer. The PO decides.

**Decision (PO, option A):** only T-170a stays in Sprint 3, after the T-166 merge, with dev-B. T-170b and
T-170c move to Sprint 4 with clone and create-backup. Sprint 3 commits **36 points** (T-170a 3 in, T-170b
and c out), 45 with the reserve. Developers start on the manager's signal, once `release-1.0.0b` is
final. Descope order: T-240, T-241, T-239 (T-232 and T-231 first), T-233 keep-the-essentials.

## Waves

WIP limit 5 agents; aim for 2 to 3 developers. A developer story counts as closed only after its
Security review. One developer takes the CLI chain (T-228, T-239, T-241) so the parser and
`doctor` files do not collide; a second takes T-166 then T-170.

| Wave | Stories | Agents | Start condition |
|------|---------|--------|-----------------|
| 0 | T-236, then T-237 (writer); T-228 (dev A); T-166 (dev B, with lab-ops); T-233 (QA) | writer, 2 dev, qa, sec | PO approves this plan; D4 for T-236; nodes up and V-8 started by Security |
| 1 | T-239 then T-241 (dev A); T-170 starts when T-166 answers (dev B); T-238 policy part (writer) | writer, 2 dev, qa, sec | T-228 merged; T-166 reported; D5 for T-238 |
| 2 | T-170 QA, docs and live run (both nodes); T-238 verification when the artifacts exist; T-233 close | qa, writer, lab-ops, sec | T-170 merged on `sprint-3`; a real backup on each node |
| 3 | T-242 gate; rest of the reserve | sec | stories merged or descoped |

Critical path (SM): T-166, T-170 dev, T-170 QA and live, T-242 (3 + 5 + 3 + 3 = 14 points). The
docs chain (T-236, T-237, T-238) is the largest block of effort for one writer (8 points) and can
run beside it.

Golden order: only T-170 may change a golden (registry, surface, output model), with Security,
and the sha256 is checked after the merge (RA-03). Every other story changes CLI, docs or tests.

## Descope order (proposed; T-240 first, per the PO)

T-240, T-241, then T-239 (T-232 and T-231 first, T-230 last), then T-233 (keep the stuck-test traceback
and the `select()` removal, drop the rest), then T-238's verification part (carries over). If T-166
shows F-2 cannot be fixed inside the privilege model, **T-170 is dropped the same day** (8 points
come off), the PO is told, and the freed points stay in the reserve. Never descoped: T-236, T-237,
T-238 policy part, T-228, T-242.

## Risks

- **Nothing reaches users until a merge to `main`** (G-2): issue forms, the PR template,
  `CODEOWNERS` and `SECURITY.md` apply only on the default branch.
- T-170 is the largest estimate (8) and rests on an unanswered fact (V-8). If the answer is "no" the
  sprint loses its only feature and is mostly process work; that is acceptable, but it should be
  said to the user now.
- The 1.0.0 tag and the `pypi` reviewer (D2) are outside the sprint. T-238's verification cannot
  finish without them.
- Lab nodes cost money and can be lost; results are written per block (RA-19).
- Security review capacity: one stream for ten stories; T-242 has 3 points (SM: light, as in
  Sprint 2). Batch the small reviews.
- Usage-limit pauses (IMP-003): commit small and early (RA-13).
- Estimates are the PO's, not the team's; T-241 and T-170 have not been looked at by a developer.

Open impediments carried in: IMP-003. IMP-004 is now a target (D-31), not a gate.

## Decisions needed

**PO (manager):**
1. Approve the story set, order, waves and descope order above.
2. G-1: fold the list-backups registry and golden step into T-170 (recommended).
3. G-3: accept T-242 (3 points) as part of the 32.
4. T-240: add it (1 point, total 33) or leave it out. Recommended: add it, since it closes the loop
   between T-236 and the backlog.
5. G-5: G0-2 (PyPI name) first, or 3 points from the reserve.
6. G-8: lab nodes kept up for T-166 and T-170, with lab-ops creating one backup by hand per node.
7. Rule on T-233 and D-31 (G-6): a figure over 180 s is reported, not a gate.

**User:**
1. D4 (contribution policy) and D5 (support and versioning promise), before T-236 and T-238 text is
   final; the PO's recommendations are in the backlog.
2. G-2: may the docs-only community files and `SECURITY.md` reach `main` ahead of the rest of the
   sprint, so users see them now?
3. D2 (required reviewer on `pypi`, secret scanning with push protection, Dependabot alerts) and D1
   before the tag; T-238's verification waits for the result.
4. D3 and D3b stay open; this sprint does not depend on them. T-165 and everything after it wait.

## Retro actions taken into this sprint

See the table in `refinement.md`.

## Sprint 3 status log

2026-12-14 to 15 (from the manager's report; the SM has not checked the branches):

| Item | State |
|------|-------|
| T-165 pre-review, T-170a | on `sprint-3` |
| T-228, T-243, T-239, T-241 (dev-A chain) | pending merge; a review fix in progress |
| QS-SEC-11, QS-SEC-12, QS-LIVE-1, QS-LIVE-2 and a canary fix (dev-C) | pending merge |
| T-233 | developer running |
| T-238 verification run | running |
| Two QA-side branches (black-box live check, test audit) | already in `main` |
| T-236, T-237, T-240, T-166, T-242 | no status reported yet |

The four QS items have no IDs or points in these records yet; they draw on the reserve.

## Inputs for Sprint 4

- T-170b and T-170c (list backups tool, docs, live check), clone and create-backup, on the optional
  roles from the T-165 pre-review.
- Security's pre-work note for T-170b is local only. Its detail stays out of these records. It asks
  for a short design sketch before any coding, and says that changes to Security-owned goldens and
  to an old tool's description need Security's say-so.
