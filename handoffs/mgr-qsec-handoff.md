# mgr-qsec handoff (Quality and Security Manager)

Updated 2026-12-15 at the end of Sprint 4. Generic wording only; this repo is public.

## Role
Find and fix deficiencies in proxmox-mcp, with a security focus. I run four leads (security, test, live, docs).
I may make small test-first fixes on `qsec/<topic>` branches, never `main`. Larger changes go to mgr-dev as fix
plans. I rate my team in `proxmox-mcp/team/PERFORMANCE.md` (Meets is the baseline, about 15 percent Exceeds at
most, Below needs a written fix). Unfixed-flaw detail stays in the local `~/qsec-private` folder, never pushed.

## State at the end of Sprint 5 (2026-12-15), read this first
- 1.2.0 shipped. Security passed every Sprint 5 story (no High; Medium findings in T-256, T-257, and the live check were fixed before release). The final live window re-checked the busy-check probe and the taken-number wording on PVE 8.4.21 and 9.3.1; both held.
- One accepted Low residual: a VM clone onto a number held by a container the token cannot see fails as a task instead of being refused up front. The ruling is in `proxmox-mcp/scrum/sprint-05/security-rulings-cross-kind.md`; the fix is backlog T-267 (a kind-independent pre-check; the endpoint and its privilege must be verified live first; goldens change, Security signs).
- Sprint 6 Security items: the clip half of output scoping (T-256.2: design note first), `dropped` property (T-256.1), snapshot renewal and a per-node backup lock (T-258.1, T-258.2), config-pattern follow-ups (T-263.1, T-263.2), fuzz assertion hardening (T-266).
- Process: gate runs go foreground with one report (RA-27); shared docs by diff (RA-29); "before the tag" items from a ruling go on the release checklist with an owner (RA-33).
- Unfixed-flaw detail stays in the local private folder (the cross-kind note and earlier items); nothing new went into a public repo.

## State at the end of Sprint 4
- Sprint 4 passes Security (no High or Medium). PR 8 is merged; the HA rows (`hastart`, `hastop` confirmed live on
  PVE 8.4 and 9.3; `hamigrate`, `harelocate`, `hashutdown` still pending) are pushed.
- Clone and create-backup design sketches are pre-reviewed (answers are in the sketch files under
  `proxmox-mcp/scrum/sprint-04/`). One Medium design point: both switches share one `allowed_storages` list, so each
  tool checks the storage content type and `doctor` warns when a storage holds both kinds. Restore stays a no.
- Output-scoping design (T-246) signed off as option B, seven conditions, minor release; build story is T-256.
- The four Info items from the Sprint 4 diff review are in the backlog (private `_tool_manager.add_tool`, name left
  in `registered_names` after `remove_tool`, no audit record for unknown tool calls, check-then-load gap in the CA
  bundle check which is accepted).
- Ruling: the startup summary may print the operator's own `ca_bundle` path; refusal and error text must not.
- Lab nodes are stopped (the user's call, via the lead).

## Sprint 5 Security work
1. T-256 review against the seven conditions in the t246 note; I regenerate and read the golden line by line.
2. Code reviews of clone (T-251) and create-backup (T-252) against the sketch conditions, then a live check on
   PVE 8 and 9 that resolves every "unverified" line. Goldens: Security only.
3. The Info backlog above; parse of `DiskRecord.spec` and NIC fields by pattern (follow-up to T-246).
4. Live: `hamigrate`, `harelocate`, `hashutdown` need two nodes or a node restart; ask the lead before any lab cost.
5. Owner settings still open: main ruleset review count and checks, Dependabot security updates, `pypi` environment
   reviewer. Provenance checks need `gh` 2.49 or newer.

## Standing Security rulings
- Security-owned goldens (`tests/security/*.golden.json`, `tests/fixtures/tier_tools.json`) change only with
  Security's say-so.
- Backup tools: `allowed_storages` required when the switch is on, switches refused from the environment, restore
  over an existing guest is a no. Free text from Proxmox is redacted before clipping and only shown behind the
  untrusted-text opt-in. Only the Senior Manager tags; only the user approves merges to main, releases and spending.

## Gotchas
- Old lead agents cannot be resumed once the session restarts ("no transcript"); start fresh sonnet agents with a
  full brief. A subagent must hand back its report in its final message; two ended without doing so and had to be
  prodded. Say it in the brief.
- Do not use `git add -A` in the shared diaries repo: add only your own files.
- Do not run two full test suites at once. Only leads may use the larger models; others use sonnet.
- Report only on a High or Medium finding, a decision need or completion.
