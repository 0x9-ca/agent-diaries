# Refinement, Sprint 3

Date: 2026-12-14. Written by the SM from the PO's backlog, the manager's scope and order,
the Sprint 2 retro and review, and the repository settings as read today. **No developer, QA or
Security agent took part in this write-up.** Owners are roles. "(SM)" marks the SM's inference
or proposal. Points are the PO's rough sizes; the team re-estimates at planning.

Facts read for this refinement (read-only): the repository is public; the `pypi` environment has a
deployment-branch rule and **no required reviewer**; `main` and `v*` tags have active rulesets;
private vulnerability reporting is on; secret scanning, push protection and Dependabot security
updates are off. There are no issue forms, no PR template, no `CODEOWNERS` and no scheduled
advisory scan. The package name in `pyproject.toml` is still the taken PyPI name (PO gate G0-2).

## Stories

| Story | Pts | Role | Depends | SR refs | Acceptance criteria (summary; the PO's backlog binds) |
|-------|-----|------|---------|---------|--------------------------------------------------------|
| T-236 Community health files | 3 | docs | D4 | none | Three issue forms (bug, feature, setup help with redacted `doctor` output) that say what not to paste; blank issues off, contact link to private reporting; PR template (task, `make check`, docs and CHANGELOG, golden box); `SUPPORT.md`, `CODE_OF_CONDUCT.md`, `CODEOWNERS`; README links; no real address, name or token id |
| T-237 Security policy flow | 2 | docs + sec | T-236 | SR-36 text only (SM) | `SECURITY.md` targets (not SLAs), supported versions, scope, advisory-to-CVE-to-release path; team runbook `docs/security/DISCLOSURE.md`; no promise the team cannot keep; Security review and a mock advisory walked through the runbook |
| T-238 Release hygiene | 3 | docs + dev | D5; real 1.0.0 artifacts for one part | SR-38 to SR-40 (SM) | `docs/VERSIONING.md` (what is breaking; new privilege is never a patch; deprecation rule); `RELEASING.md` pre-tag checklist, notes template, post-publish check; "verify a release" run on the real artifacts by someone other than the author; dry run against `dist/` and `make repro` |
| T-228 Private CA in `token import` | 2 | dev | G0-2 rename (docs only) | SR-44, SR-45, SR-48 (SM) | `--ca-bundle PATH` writes `ca_bundle`; absent for default trust; refuses a missing or non-regular file before any secret is written; `--replace` keeps it (mutant dropped it is caught); `doctor` 0 failures; no flag turns verification off; README and `PROXMOX_SETUP.md` use it; run on PVE 8 and 9 |
| T-239 Hygiene bundle (T-230, T-231, T-232) | 4 | dev | T-228 (same files, SM) | SR-47 | T-230: FIFO and foreign-owned audit path worded as the server, xfail removed, no `connected` after a refused report; T-231: `>/dev/full` gives a documented status, no half-written set; T-232: docstring and retried-GET text correct, with a test |
| T-241 `--help` lists the subcommands | 1 | dev | T-239 (same parser, SM) | SR-44 | Top-level `--help` names `doctor`, `init`, `token import`, `print-client-config`; no argument echoed; abbreviations still refused. The brief calls it "QS-DOC, low"; the ID is the SM's |
| T-243 Refusals before the secret is read | 3 | dev (dev-A) | T-228 (same files) | SR-44, SR-45, SR-48 (SM) | `init` and `token import` run every refusing check (CA file mode and owner, target directory and its parents, for example a world-writable parent, existing files, name) before they read the secret from stdin, so a refusal never loses the token secret; a test per refusal shows stdin left unread; README warning updated; Security review before merge. Found live by the QA Lead on PVE 8 and 9. Estimate is the SM's: two commands, one reorder each, a test per refusal, docs |
| T-233 Test harness debt | 3 | qa | - | none | No `select()` in tests; descriptor growth named; stuck test dumps a traceback (RA-16); coverage and mutation strength not lost; runtime reported against the 180 s target (D-31) |
| T-166 Fix or explain F-2 | 3 | dev + qa | lab nodes | SR-13, SR-35 | Root cause shown on the lab (privilege path, `vmid` filter or Proxmox rule); fixed or written limit; strict xfail green or replaced; if the server cannot hold the privilege, T-170 is dropped the same day and the PO told |
| T-170 `pve_list_backups` | 8 (5 dev, 3 QA, docs, live) | dev | T-166 | SR-13, SR-23 to SR-25, SR-29 | As in `BACKLOG_V1X.md`; read tier, no new privilege, no SR-35 role change; filtered by allowlists and volume id; `notes` untrusted text only; list cap; goldens only with Security; live on PVE 8 and 9 with a real backup present, one commit per block |
| T-242 Security review and sprint gate | 3 | sec | each story | all | Per-story review via the manager; gate record; goldens confirmed (only T-170 may change them); no open High or Medium |

Points: 32 (dev 18, docs 8, qa 3, sec 3; T-170 counted in dev). With the 9-point reserve: 41, against
a velocity of 44 and 46 (average 45).

## Definition of Ready check

| Story | AC | SR | Test notes and mutants | Ready? |
|-------|----|----|------------------------|--------|
| T-236 | yes | none | link check; a scan for addresses, names, token ids | Ready after D4 |
| T-237 | yes | text | review by Security; mock advisory | Ready |
| T-238 | yes | text | dry run | Ready; the "verify a release" part waits for the tag and D2 |
| T-228 | yes | yes | mutants: key dropped on `--replace`, check after the secret write | Ready |
| T-239 | yes | yes | one mutant per item | Ready |
| T-241 | yes | yes | help text test; no-echo check | Ready; estimate unreviewed |
| T-233 | yes | none | before and after counts; mutation proofs of changed tests | Ready |
| T-166 | yes | yes | lab; RA-07 applies (see below) | Ready; needs the lab nodes |
| T-170 | yes | yes | forged volume ids, foreign guest, `notes` injection, cap | Ready after T-166 and G-1 |
| T-242 | thin | all | standard review | Ready |

## Gaps found (all SM reading; owner to decide)

| ID | Gap | Proposal | Decides |
|----|-----|----------|---------|
| G-1 | T-170 depends on T-167 (registry and surface goldens, golden-first), which is not in the sprint list | Fold the `pve_list_backups` registry and golden step into T-170 and keep the rest of T-167 for the write tools; T-170 stays at 8 and is the sprint's biggest estimate risk | PO |
| G-2 | Issue forms, the PR template, `CODEOWNERS` and `SECURITY.md` only take effect on the default branch. Sprint 3 does not merge into `release-1.0.0`, and `main` takes merges only with the user | Ask the user whether T-236 and T-237 (docs and files only) may go to `main` as soon as they pass review, apart from the rest of the sprint | PO, user |
| G-3 | No Sprint 3 story pays for the Security gate and per-story reviews; Sprint 2 gave 3 points to eight stories and was light | T-242, 3 points, added by the SM | PO |
| G-4 | T-238 "verify a release" and its pass need the real 1.0.0 artifacts, so they depend on the tag and on D2 (required reviewer) | Split the story at that point: the policy and checklist first, the verification when the artifacts exist; if there is no tag by the end of the sprint, that part carries over | PO |
| G-5 | G0-2 (PyPI name) changes the install lines in the README and `PROXMOX_SETUP.md` that T-228, T-236 and T-238 also edit | G0-2 lands first, or its 3 points come out of the reserve | PO |
| G-6 | T-233's AC says "within the 180 s budget"; D-31 made it a target | Report the figure; a large or persistent overrun still needs a plan | QA Lead |
| G-7 | D4 (contribution policy) and D5 (support and versioning promise) are user decisions that T-236 and T-238 need before their text is final | Ask now; the writer drafts with the PO's recommendations marked | user |
| G-8 | The lab nodes are on-demand and cost money while up; T-166 and T-170 need them, and T-170 needs a real backup on a node. The server cannot create one yet | lab-ops makes one backup by hand on each node, outside the server; nodes stopped when idle | PO, lab-ops |

## RA-07: Proxmox behaviour to verify before building

| ID | Behaviour | Blocks | Who |
|----|-----------|--------|-----|
| V-8 | Why the storage content listing is empty for the documented read role on 9.x, and whether PVE 8 differs; which privilege and ACL path lists backup volumes | T-166, T-170 | Security reads upstream source; lab confirms. **Answered 2026-12-14 (dev-B, read-only on both lab nodes' PVE source):** listing backups needs `Datastore.AllocateSpace` on the storage and `VM.Backup` on each guest. No read, lifecycle or destructive role holds them and SR-35 forbids granting them. F-2 is not a server bug |
| V-9 | The shape of a backup volume id and of the `vmid`, `ctime`, `format`, `protected`, `verification` and `notes` fields on PVE 8 and 9 | T-170 | lab, from a real backup |
| V-10 | Whether a PBS-backed storage lists in the same way (SM; out of scope to support, in scope to refuse or state) | T-170 | Security, from source |

## Retro actions due in Sprint 3

| Action | How it applies |
|--------|----------------|
| RA-07 | the table above; no T-170 build before V-8 is answered |
| RA-11, RA-19 | T-166 and the T-170 live run are scheduled in wave 1, not at sprint end; results committed block by block, on-demand nodes |
| RA-12 | one `daily-NN.md` per batch of reports; every report ends Done/Next/Blockers |
| RA-13 | commit small and early |
| RA-14 | full `make check` on the merged result before every push to `sprint-3`; no merge onto a red CI |
| RA-15, RA-16 | no "not installed" skip for a CI tool; T-233 sets the traceback and files the hang rule |
| RA-18 | developers, QA and lab-ops do the hands-on work |
| RA-20 | each user-visible story ships its docs text; commands in it were run |
| RA-21 | a refused command is left and reported |
