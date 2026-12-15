# Sprint 5 review

Written 2026-12-15 from the agent diaries, the three handoffs, the sprint records and `git log --first-parent origin/sprint-5` (tip fa9ed27, 88 commits ahead of `origin/main`). Facts only; anything not confirmed in those records is marked "not verified".

Goal met: mostly. Output scoping (identifier half), both new tools, the lab check, the Info items, the HA rows and the 1.2.0 docs are delivered and Security-reviewed. The clip half of T-256 is not built, and the release is not cut (see "1.2.0 release status").

| Story | Committed | Counted | Evidence |
|-------|-----------|---------|----------|
| T-256 output scoping, identifier half | 8 | 5 (PO judgement) | Security review PASS with required changes, all fixed; identifier fields refuse an over-cap value and drop the row whole; golden showed 74 `maxLength` value changes only, approved by Security (8a0637f). Not built: the clip half and the `_truncated_fields` decision (T-256.2), the `dropped` count (T-256.1), the optional UPID input limit (T-256.3). Condition 3 (caps from the API schema) was answered by the lab schema table (block 5 of the lab diary) |
| T-259 lab check of the "unverified" lines | 5 | 5 | Lab diary: backup (T-252) and clone (T-251) answers on PVE 8.4 and 9.3, HA, schema limits; Security rulings written (`security-rulings-lab.md`); full teardown, all regions swept. One item unexplained: a running-task read on PVE 9.3 returned no list once; not reproduced in over 700 reads in the later window |
| T-258 create-backup code | 5 | 5 | `pve_create_backup` behind `backup_tools`; Security PASS with required changes (docs only: F-1, F-3), done; five goldens approved, one commit each; mutants named in commit bodies (one survivor killed by a new test). Open: T-258.1 and T-258.2 (backlog), T-258.3 (PVE 9.3 re-check) |
| T-257 clone code | 8 | 8 | `pve_clone_vm` and `pve_clone_container`, destructive tier, switch `clone_tools`; Security PASS with required changes (two Medium, one Low, docs), all fixed, re-review PASS no required change; five goldens approved; `make check` rc=0 (14610 passed, 66 skipped) per the review |
| T-263 disk and NIC fields by pattern | 3 | 3 | `_config_fields.py`; Security PASS with required changes, re-review PASS; no golden moved (pattern kept in the parser). Follow-ups T-263.1 and T-263.2 to the backlog |
| T-260 Info I-1 | 2 | 2 | Removed tool is no longer registered; Security PASS |
| T-261 Info I-2 | 2 | 2 | Decision: yes, one denied record with tool and tier "unknown", no name, no args; Security PASS (one Low docs line, one Info on audit growth) |
| T-262 Info I-3 | 1 | 1 | Comment on the `add_tool` guard plus note; I-4 recorded as accepted risk in `CONFIGURATION.md` |
| T-264 HA live rows | 2 | 2 | `hamigrate` confirmed on PVE 8.4 and 9.3; `harelocate` and `hashutdown` not produced on either version (not in the sources read, a web label only), kept hidden; `TOOLS.md` rows updated per the Security ruling |
| T-265 docs and 1.2.0 release notes | 3 | 3 | CHANGELOG `1.2.0` section in the `RELEASING.md` form, README switch table, setup sections 13 and 14, TEST_REPORT sections; commands run where a Proxmox host was not needed. Not verified by running: the `pveum` role and acl commands in the writer's own checks (they were run in the live window, see below) |

Committed pts: 39 | Counted complete: 36 (T-256 counted 5 of 8: the story as written needs the clip half, which stays open). If the user accepts the identifier half as the whole of T-256, the count is 39. Reserve (6 pts) was used, unpointed, for the items listed under "Unplanned". Stretch T-253 to T-255: not started.

## Unplanned (reserve)
- Flaky test fix (`s5-flake`, d84511b): the masking fuzz test could match the header name; assertion now reads only text after the fixed prefix; same pattern fixed in the PVE token test; mutant fails both. A second test with the same risk was listed and later raised as T-266.
- Live-check fixes (`s5-live-fixes`, six commits, Security PASS, no Low or higher): `backup_check_blind` probe (node status read; a 403 refuses a backup, warns for clone), clone taken-number mapping (status 500 plus phrase plus own number), the `ms-cert` key in the QEMU disk pattern, the `BACKUP_NODE_AUDIT_MISSING` privilege warning. 19 mutants, all killed.
- Second lab window (wave-3 live check of the built tools on freshly built PVE 8.4.21 and 9.3.1 nodes with nested virtualisation): setup docs ran unchanged, backup, clone, token flows checked, three findings fed the fixes above, full teardown.
- Third lab window (2026-12-15, after the live fixes): re-check on fresh PVE 8.4.21 and 9.3.1 single nodes of the busy-check probe (403 without, 200 with `Sys.Audit`), the taken-number wording for VM and container clones, and a smoke run. All passed; one Low finding (a VM clone onto a number held by a hidden container fails as a task) was ruled an accepted residual and is backlog T-267. Full teardown, all regions swept. Diary: `diaries/live-lab/s5-live2.md`.
- Docs wave 2 (`s5-docs2`): setup sections 13 and 14 (grants are in addition to the tier roles, node ACL line), guest-agent wording, Known limits, TEST_REPORT wave-3 section.

## Moved to the backlog
- T-256.1 dropped-count property (golden property addition; revises a sign-off condition).
- T-256.2 clip half and the `_truncated_fields` decision (no model has that key today).
- T-256.3 optional: refuse a client UPID over 256 characters at input; take the status id from the validated UPID.
- T-263.1 model-level `pattern` keyword (low priority, needs a Security ruling); T-263.2 host CD-ROM drive and bind-mount lines that show as `[unrecognised]`.
- T-258.1 renew the guest snapshot just before the backup request (Security F-2); T-258.2 per-node backup lock (F-4); T-258.3 PVE 9.3 re-check (task list read, guest agent freeze and clock step).
- T-257 review SHOULD items F-5 (tighten the `SDN.Use` hint match) and F-6 (at most one guest-list read in the abuse case): F-5 and F-6 were fixed in the follow-up per the developer diary; whether any Info item (F-7, F-8, F-9) has a backlog row: not verified.
- T-266 harden random-value assertions in the scope fuzz test (renumbered from a duplicate T-264).
- Info items from the live-fix review (audit line for the taken-number case, `cause_type` reading, storage-volume wording match, `Sys.Audit` at `/` warning) and from the Info review (audit file growth per unknown-tool call; one Low docs line): disposition in the backlog not verified.

## 1.2.0 release status
Not tagged. Remaining before the tag, per the records: (1) the last lab re-check of the two probe facts on both versions (403 versus 200 on the node status read, and the refusal), which the Security ruling marks MUST before the tag; (2) version bump and date; (3) `make check` and `make repro` rc=0 on the release head, Security pass, CI green; (4) the PR for the user to merge. Under the user's decision 4, release waits for all committed stories: the open T-256 clip half needs a user decision (ship 1.2.0 with the identifier half, or hold). Only the Senior Manager tags.

## Checks
- `make check PYTEST_WORKERS=4; echo rc=$?`: rc=0 recorded for each integration merge (int-1 to int-5, 13002 to 13679 tests) and for the live-fix review head (14708 passed, 66 skipped). The integrator diary for the last merge (`s5-int6`) does not record an rc: not verified. `gh run list` for the review (RA-14): not verified.
- Goldens: changed only by Security sign-off, one commit each, sha256 checked by the integrator after each merge; the live-fix and docs merges moved none.

## Security gate
PASS on every story after required changes; no High finding. Two Medium findings in T-257 (stale source snapshot after the question when `allowed_pools` is unset; clone tools missing from the pool QA matrix), both fixed and re-reviewed. Finding detail stays in the Security team's folder.

## Manager performance data
Facts only, for the Senior Manager's ratings (not ratings; they go in `proxmox-mcp/team/PERFORMANCE.md`).
- Developers: every story branch arrived with named mutants in the commit body; survivors were found and killed by the developers themselves (T-258 one, T-257 three, T-263 one, T-256 one). Required changes from review were all closed with one commit each. Flagged for Security: invented role name (`MCPCloneStorage`, ruled: reuse `MCPBackupStorage`); T-263 could not find the schema table and used the brief's patterns; two older tests changed in T-260 to T-262 and flagged. One repeated slip: `git checkout <file>` to undo a mutation discarded uncommitted edits (T-256).
- Integrator: six integration rounds, plain pushes, no force-push, no push on rc other than 0 in the diaries read; goldens verified by sha256. One trailer formatting redo (three commits recreated). One shared document merged by applying the review diff, after a whole-file checkout would have removed a paragraph.
- QA Lead and test work: not separately recorded in the s5 diaries read; the mutation checks sit in the developers' and Security's diaries. Stale bytecode in a mutation runner cost a rerun (developer diary).
- Security team (lead, reviewers): reviews of T-256, T-258, T-257, T-263, Info items and live fixes, each with a gate run, golden approval and rulings; 19 mutants on the live fixes; 3.0 and 15.7 million string comparisons of the denylist exemptions. Two Medium findings caught in T-257 that the developer's own run could not see. One report noted a gate run moved to the background by the shell and waited for to its end.
- Live and lab agents: three windows held (HA and second node; wave-3 live check; final re-check), each with node types named first, full teardown and a sweep of all regions; findings from the second window led directly to the live fixes, and the third closed Security's before-the-tag item. One lab incident recorded: rebooting one node of a two-node cluster reset the other.
- Technical writers: docs checked by running (the `chmod` and refusal behaviour, the checker on a fake permission answer); listed what could not be run.
- PO and SM: planning and records written; Sprint 3 completion still not recorded.
- Manager: reviewers' repeated re-delivered reports and one agent ending after a background `make check` (per the manager's note; the diaries read do not record the count); backlog ID duplicate T-264 and rank collisions reached `sprint-5` before the integrator fixed them.
