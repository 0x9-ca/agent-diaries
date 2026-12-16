# Sprint 7 planning

Date: 2026-12-16 | Scrum Master: Bree | Work branch: `sprint-7` (cut from `origin/main` a7c404b by the integrator) | Status: approved by the Senior Manager's rulings; no agent has started.
Sources, in the order that wins on a conflict: [rulings](rulings.md), [manager-review](manager-review.md), [technical-plan](technical-plan.md) (sizes, build order), [refinement](refinement.md) (acceptance). Standing rules for every agent: [AGENT_BRIEF](AGENT_BRIEF.md). Generic wording only; finding detail stays in the local note.

**Goal:** cut 1.3.0 from the reviewed Sprint 6 content, then close that review's Low and Info follow-ups (registry, output shaping, clone pre-check tests, test holes, release verification) so the next release carries no known gap in the guard itself.

## Committed (25 points)
Points are the PM's sizes, adjusted by rulings R2 (T-272 closed at 0), R3 (T-284 at 2) and R4 (Track A at 1). Acceptance: see the refinement, section "Acceptance", for each ID.

| ID | Story | Pts | Branch | Owner (agent) | Golden |
|----|-------|-----|--------|---------------|--------|
| Track A | 1.3.0: version, date, notes, two tests, final gate (A1 to A3) | 1 | `s7-release-1.3.0` | `s7-int` | none |
| T-281 | Clone descriptions say `pool` is refused without a pool list (reword, do not append) | 1 | `s7-clone` | `s7-dev-clone` | surface |
| T-276 | Clone pre-check tests | 2 | `s7-clone` | `s7-dev-clone` | none |
| T-275.1 | Any 200 that is not the number is an upstream-data error (R7, R19); stale comments | 2 | `s7-clone` | `s7-dev-clone` | none expected |
| T-274 | Registry required key at load; denylist fuzz | 3 | `s7-registry` | `s7-dev-registry` | registry |
| T-273 | Output shaping: whole tags or marker, field form, bound pinned | 3 | `s7-output` | `s7-dev-output` | output |
| T-275.2 | Hygiene: guard (in `s7-output`), list-handler order and constant-zero fields (in `s7-hygiene`) | 2 | both | `s7-dev-output`, `s7-dev-hygiene` | none expected |
| T-277 | Test hardening: (b), (c) in `s7-tests`; (a) corpus in `s7-corpus` after M4 | 3 | `s7-tests`, `s7-corpus` | `s7-dev-tests`, `s7-dev-hygiene` | none |
| T-283 | Check that every "SR-NN item N" resolves (RA-38) | 2 | `s7-refcheck` | `s7-dev-tests` | none |
| T-282.1 | Start-up warning for the three environment-settable clone bounds (owner decision O2) | 2 | `s7-config` | `s7-dev-config` | none |
| T-279 | Cut-length sentence made exact | 1 | `s7-docs` | `s7-writer` | none |
| T-280 | Release verification, remaining scope (after 1.3.0 is on `main`) | 1 | `s7-docs` | `s7-writer` | none |
| T-284 | Docs close-out: Sprint 7 `## Unreleased` notes, goldens listed | 2 | `s7-docs` | `s7-writer` | none |
| T-272 | Closed at 0 points (R2): the test exists | 0 | none | none | none |
| **Sum** | 1+1+2+2+3+3+2+3+2+2+1+1+2 | **25** | | | |

Reserve for findings: 4 (PO). Ceiling 29 against the three-sprint average of 27 (counted 21, 36, 24); the commit sits 2 under the average on purpose because Security is one narrow pipe.
Stretch, only from unused reserve and in this order: T-271 (1, rides on the output golden pass, `s7-dev-output`), T-254 (1, Haiku), T-268 (1, Haiku). T-253 (3) is not started unless Security's queue is empty after M4 (R18). Declined or left out: T-278, T-282.2, T-258.2, T-263.1, T-263.2.

## Branches, merge batches, waves
All branches are `s7-<name>` from `sprint-7` except Track A (from `origin/main`). Developers commit; only the integrator pushes, one gate per batch, rc read in its own command. A branch that moves a golden does not run its own full gate (the golden test must fail, only those); the gate runs once on the tip after the Security Engineer's golden commit ([manager-review](manager-review.md) section 4).

| Batch | Branches | Gate notes |
|-------|----------|------------|
| Track A | `s7-release-1.3.0` | Not a batch: handed to the Senior Manager; the owner merges, tags, publishes (O1) |
| M1 | `s7-refcheck` + `s7-tests` | T-283 first so later docs commits are checked |
| M2 | `s7-clone` | surface golden (T-281) committed by Security |
| M3 | `s7-registry` + `s7-hygiene` | registry golden (T-274) |
| M4 | `s7-output` | output golden (T-273) |
| M5 | `s7-corpus` + `s7-docs` (T-279) | `s7-corpus` is cut only after M4 |
| M6 | `s7-config` | T-282.1 |
| M7 | `s7-docs` (T-280, T-284) | T-280 after 1.3.0 is on `main`; T-284 last |

| Wave | Running (at most five at once; the integrator takes a free slot) | Exit |
|------|---------|------|
| 0 | `s7-int` (Track A), `s7-sec`, `s7-dev-clone`, `s7-dev-registry`, `s7-dev-output` | Security's four rulings; T-281 golden; `sprint-7` cut; Track A handed over |
| 1 | `s7-sec`, `s7-dev-output`, plus up to three of `s7-dev-tests`, `s7-dev-hygiene`, `s7-qa`, `s7-int` | M1, M2, M3 merged |
| 2 | `s7-sec`, `s7-dev-output`, `s7-dev-hygiene`, `s7-writer`, `s7-dev-config` | M4, M5, M6 merged; all code merged |
| 3 | `s7-writer`, `s7-qa`, `s7-int`, `s7-sec`, the closing reader | M7; closing read; review, retro, velocity |

Golden queue (Security Engineer, one commit each, sha256 checked against the signed value, RA-03): 1 T-281, 2 T-274, 3 T-273, 4 T-271 if taken. Before the developers start, Security answers four questions: T-274 field (R8), the fuzz class list, the list-order decision for both list handlers, and the T-275.1 integer case and text (R19).

## Agents and models (R17; effort medium, high where marked)
| Agent | Role | Model | Notes |
|-------|------|-------|-------|
| `s7-sec` | Security Engineer | Opus, high | rulings, golden queue, reads every code branch (RA-34, R13), signs T-275.1 and T-275.2 text, records AC-04 in the gate record (R9) |
| `s7-dev-output` | T-273, guard, T-271 | Opus, high | longest pole; mid-branch read after commits (a) and (c) |
| `s7-dev-clone`, `s7-dev-registry`, `s7-dev-tests`, `s7-dev-hygiene`, `s7-dev-config` | developers | Sonnet | named stories above |
| `s7-int` | integrator | Sonnet | Track A, then M1 to M7; not resident |
| `s7-qa` | QA reader | Sonnet | second reader of test-only branches, duplicate-test audit, slowest-tests list |
| `s7-writer` | docs | Sonnet | T-279, T-280, T-284 |
| `s7-small` | stretch T-254, T-268 | Haiku | after M4 only |
| closing reader | one fresh-context read of the whole `sprint-7` diff against a7c404b (R16) | Fable, high | before the review; not concurrent with other work |
The Senior Manager starts the agents and puts the Manager's section 3 facts in each prompt (R15). The Manager checks each hand-back and releases batches. The four Quality and Security leads are not started (user direction).

## Descope order (if capacity or Security's queue runs short)
Proposed by me from the PO's and Manager's slip lists; the Senior Manager confirms. 1 stretch items; 2 T-275.2 (2); 3 T-282.1 (2, but the owner was told a warning follows, so tell the owner if it goes); 4 T-273 (3): it is built small and separate so it can slip, and then Sprint 7 work ships as 1.3.1, not 1.4.0. Never descoped: Track A, T-280, T-284, T-283.

## Owner and Senior Manager decisions already made (2026-12-16)
- O1: release 1.3.0 now from Sprint 6 content; the owner merges the PR; the Senior Manager pushes the tag once CI on `main` is green. Sprint 7 work ships later (1.4.0 if T-273 lands).
- O2 (D8): warn at start-up (T-282.1); refusing waits for a major. AC-04 is settled by this (R9).
- R1 RA-37 rule and Sprint 6 = 24 of 24; R11 network run for T-280 allowed once, own published files only; R12 Sprint 3 closed at 32 of 36; R13 every code story read by the Security Engineer; R14 the Manager's eight changes accepted; R18 T-253 not started.
- Standing: no tags, releases or PRs by agents; no lab window; restore stays a no; goldens only by Security.

## Risks
1. Security is the narrow pipe: three golden moves, two text sign-offs, a read of every code branch. Slips in the order above.
2. T-273 is the longest pole and the only story that changes shown output; re-size if its developer reports a second open question after commit (a).
3. T-275.1 and T-275.2 (ii) each change what is refused or audited: RA-32 (grep old behaviour, name both flows) before the change, Security signs.
4. One independent reader for code is thinner than Sprint 6's five (59 findings); the closing read (R16) and the owner question before the release after 1.3.0 (R13) are the answer.
5. Usage-limit pauses (IMP-003, IMP-011): the one-line state at each hand-off (RA-39).
6. Gate time 223 s at 4 workers against the soft 180 s budget (D-31); T-274's fuzz and T-283's check must each stay under 10 s. One gate at a time under the lock.
7. Open dependencies: Security's four rulings; the 1.3.0 date from the Senior Manager.

## Retro actions RA-34 to RA-39 this sprint
| RA | How it is met | Check at the review |
|----|---------------|---------------------|
| 34 | Second reader other than the author on every branch (Security for code, QA for test-only); merged in its batch the same day; a finding is closed only when the original reproduction fails on the tip | Each hand-back names the reader; no Medium open at the gate because a fix sat on a branch |
| 35 | T-277 (b) rewrites the older fuzz property and writes the RA-35 grep into its commit; T-274's fuzz is seeded or says why a chance match cannot happen | Grep of the test tree finds no unexplained random id searched in text |
| 36 | A gate in this plan changes only by a dated line under "Changes after approval" below, before the merge it affects | The review lists each gate here and its change line |
| 37 | Ruled (R1); applied at the close; the velocity row names the rule and the literal figure | Velocity row 07 |
| 38 | T-283 is the check; every pointer to a numbered item is searched before it is copied | `make check` runs the script; zero findings on `main` |
| 39 | Every hand-off diary line holds branch, last sha, next step; a pause goes into [IMPEDIMENTS](../IMPEDIMENTS.md) the same day | The next agent after a pause starts from the line |

## Changes after approval
- 2026-12-16, Senior Manager: plan approved. T-282.1 leaves the descope list: the owner chose it (O2), so only the owner can drop it. Descope order is stretch, T-275.2, T-273.
- 2026-12-16, Senior Manager: the mid-branch Security read of `s7-output` (after T-273 (a) and (c)) no longer holds back part (b). Part (b) changes a different function and follows her signed form, so the read runs in parallel; a finding on (a) or (c) becomes a fix commit. The read before merge batch M4 is unchanged.
- 2026-12-16, Senior Manager: the PVE 9.x path names for T-274 were confirmed against Proxmox's public API description, so all classes ruled by Security are built.
- 2026-12-16, Senior Manager: test-only branches (`s7-tests`, `s7-refcheck`, `s7-corpus`) run no full gate of their own. The integrator's gate on the merged batch covers them. Reason: with several gates queued behind the lock, the last one would exceed the 10-minute command limit. Code branches keep their own gate; nothing merges without a gate on the merged tree.
- 2026-12-16, Senior Manager: stretch T-254 and T-268 (`s7-small`, Haiku) start before batch M4 instead of after it. Every committed code story is written and three slots are free. They stay last in Security's queue and in the merge order, and run no full gate of their own.
- 2026-12-16, Senior Manager: batch M4 takes `s7-config` (M6) with it if both are signed in time, which saves one full gate. `s7-output` and `s7-hygiene` both edit SR-23: the developer of `s7-output` merges `sprint-7` into the branch after M3 and joins the two texts, and Security reads the result. T-271 is done in the same step.
- 2026-12-16, Senior Manager: `s7-corpus` (T-277 a) and `s7-docs` (T-279) are cut from `s7-output` at b25da6c instead of from `sprint-7` after M4. The reason for waiting was the final form of the config digest, and that commit has it, reviewed by Security and the Manager. They still merge after M4.

## Inputs for the docs close-out (T-284), collected during the build
- CHANGELOG: the change notes are in the commit bodies; where a story has a second commit that says so, the later note replaces the first (T-282.1: 26d1cd1 replaces 300ca2b).
- Known limits: a guest config whose digest is not 40 or 64 hex digits fails the whole read. The update tools already accept only that form. No Proxmox release that sends another form is known to us.
- docs/TEST_REPORT.md, the dated live entry near line 724: add a pointer that the free-number answer it describes changed with T-275.1. Do not rewrite the entry.
- scripts/check_sr_items.py: one sentence in the docstring naming the pointer shapes it does not read (ranges, brackets, bold, possessive, "items 3 and 99 of SR-41", a blank line between). None occurs in the tree today.
- The Security Engineer writes docs/security/reviews/ (branch `s7-gate-record`); the writer does not.
- T-268 (if merged): docs/PROXMOX_SETUP.md and docs/CONFIGURATION.md are corrected on `s7-small` itself (R25); only the change note is left for the writer.
- T-279: one line in the new Unreleased section saying that the documentation now states what the length cap counts. The 1.3.0 wording is incomplete, not wrong, and stays.
- S7O-3 (`s7-wording`): the descriptions of the clone handle and of the task status record now say that a returned task ID comes from Proxmox and is checked. List the output golden for T-273, T-271 and S7O-3, the surface golden for T-281 and the registry golden for T-274 under "Security-relevant".
- docs/TOOLS.md, the paragraph on cleaned text: name the masking of registered secrets beside invisible characters and NFKC, since the shortened cap sentence no longer does (Security, T-279, Info).
- Senior Manager's corrections to the changelog draft: (1) the digest rule names all four tools, the two pending reads too; (2) "Proxmox sends 40 hex digits, so a real node is not affected" becomes what we know: the nodes we tested send 40, and no release that sends another form is known; (3) the first line says "Changes since 1.3.0", without "release text above"; (4) the bracketed placeholder under Known limits is dropped.
