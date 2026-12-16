# Team performance log (manager-owned)

Each agent is reviewed after every delivery.

## Rating scale (revised 2026-12-12, D-22)

- **Meets** is the baseline: the work is correct, honest, in scope and
  reviewed clean after normal findings. Most deliveries are Meets.
- **Exceeds** is rare. At most about 15 % of the ratings in a sprint (and of the
  team over a quarter) may be Exceeds. It needs something the sprint's goal
  depended on: a real defect nobody else would have found, a security gap
  closed with proof, a design that removed work for others. Finishing on time,
  being honest or being clean are Meets.
- **Below** needs improvement: a written note with the fix expected. Two Below
  in a row means replacement.
- **Removed**: the agent leaves the team.
- Rewards: harder or lead work, a higher effort level, first pick. The manager
  rates each sprint's deliveries together so the 15 % cap is applied against the
  whole sprint, not one task at a time.

### Recalibration of M2 to M5 ratings (the old scale was too generous)

Old A/B/C ratings below were given when almost every clean delivery was an A.
Read them on the new scale as: **old A = Meets, old B = Meets (with the note
shown), old C = Below.** Only these deliveries are re-rated **Exceeds** on the
new scale (about 15 % of the 70 or so M3 to M5 deliveries): dev-power (T-081,
T-082, T-098), sec-m3 (pre-review), qa-m4b (unconfirmable snapshot targets),
qa-live (live run, five defects), dev-confirm (T-100, T-116) and sec-m4 (replay
and forged-answer paths before code existed), plus sec-m5 (T-130, eight
traceability gaps). New ratings use the new labels.

## Carried from M2
- Dev and Security agents: caught and fixed real defects (SR-20, T65-1). Rating A/B.
- QA workers: several vacuous tests found by the QA Lead. Every new test now needs
  a mutation proof (break the code, watch the test fail, restore).
- qa-w9 (Haiku): used tools outside its scope and wrote outside the repo. Stopped.
  Workers are now limited to shell and file tools.

## M3
| Date | Agent | Model / effort | Task | Rating | Notes and action |
|------|-------|----------------|------|--------|------------------|
| 2026-12-11 | pm-m3 | Haiku / medium | T-096 backlog | C | Backlog accurate and honest about unverified rows. Reprimand: tried a remote-session send_message despite "shell and file tools only" (denied by the permission classifier, nothing sent). Next PM work goes to Sonnet. |
| 2026-12-11 | dev-guards | Sonnet / medium | T-084 guards | A | Small, clear design; found that hooks could not release and fixed it minimally; 9/9 mutation proofs; stated limits honestly. Reward: gets a power-tool task. |
| 2026-12-11 | writer-m3 | Sonnet / low | T-092 AUDIT_LOG.md | A | Verified against code; reported 5 SR-31/code mismatches instead of papering over them. |
| 2026-12-11 | qa-m3a | Sonnet / medium | T-094, WP-INF-1/2 | A | QA Lead accepted without changes; mutation notes belong in commit bodies next time. Also flagged the shared-scratchpad hazard: agents now use a per-agent subdirectory. |
| 2026-12-11 | qa-lead | Sonnet / medium | review of T-094 | A | Independent mutations, removed two duplicates. |
| 2026-12-11 | dev-hygiene | Sonnet / medium | T-095 follow-ups | A | Security approved first time; one commit per finding; golden diff reported exactly. |
| 2026-12-11 | dev-tracker | Sonnet / high | T-080 tracker | A | Applied the late T65-3 ruling cleanly, flagged its own side effects (audit UPID on cancel, slot holding). Security approved. |
| 2026-12-11 | sec-m3 | Sonnet / high | M3 pre-review, 3 branch reviews | A | Reproduced every gap; found two High mutation-path gaps before any tool existed. Reward: keeps the M3 gate. |
| 2026-12-11 | dev-guards | Sonnet / medium | T-097 mutation prerequisites | A | Closed five security gaps in one pass, 18 mutation proofs, approved first time. |
| 2026-12-11 | qa-m3b | Sonnet / medium | T-085, T-089, T65-8 | A | Accurate mutation notes in every commit; spotted the read-stall under four slow POSTs. |
| 2026-12-11 | dev-snapshot | Sonnet / medium | T-083 create snapshot | B | Delivered and reported honestly; probed a colleague's worktree (refused, not retried). Stay in your own worktree. |
| 2026-12-11 | dev-power | Sonnet / medium | T-081, T-082, T-098 | A | Approved with one Low finding (F-1). Found and reported the ignored-unknown-argument hole, then closed it. Team MVP for M3. |
| 2026-12-11 | writer-m3 | Sonnet / low | T-091 lifecycle docs | A | Surfaced the held-lock hard-stop behaviour for Security. |
| 2026-12-11 | qa-m3c | Sonnet / medium | T-086..T-088 | B | QA Lead: strong coverage, but repeated dev unknown-argument tests and asserted only is_error. Assert the exact error category next time. |
| 2026-12-11 | qa-lead | Sonnet / medium | M3 audit | A | 9 duplicates removed, 12 mutations spot-checked. |
| 2026-12-11 | sec-gate | Sonnet / high | lifecycle review | A | 20 own mutations, found the fail-open path in the argument check (F-1). |
| 2026-12-11 | dev-closer | Sonnet / low | T-099 | A | Three findings closed in one pass, approved. |
| 2026-12-11 | sec-gate | Sonnet / high | M3 gate | A | Gate PASS with 15 further mutations; survived a usage-limit interruption. |
| 2026-12-11 | writer-m4 | Sonnet / low | T-115 SECURITY.md | A | Concise; flagged the repository setting the report link depends on. |
| 2026-12-11 | pm-m4 | Sonnet / low | T-120 M4 backlog | A | Stayed within tools; verified against git rather than the brief. |
| 2026-12-11 | sec-m4 | Sonnet / high | M4 pre-review | A | Verified the two protocol flows by running them; found replay and forged-answer paths before code existed. |
| 2026-12-11 | dev-confirm | Sonnet / high | T-100, T-116 | A | Found the second protocol flow before the ruling; approved after 49 security mutations, one Low finding. Reward: noted as first pick for M5 lead work. |
| 2026-12-11 | dev-f1 | Sonnet / low | T-121 | A | Narrow fix, verification left to the gate. |
| 2026-12-11 | dev-destroy | Sonnet / high | T-101..T-103 | A | 46 of 47 security mutations killed; raised the RAM-snapshot restart risk, confirmed by Security. |
| 2026-12-11 | dev-config | Sonnet / medium | T-104, T-105 | A | Approved; shared parameter types, clean merge notes. |
| 2026-12-11 | qa-m4b | Sonnet / medium | T-107, T-108 | A | Found a real bug (unconfirmable snapshot targets) that developer and Security both missed. Commended. |
| 2026-12-11 | sec-m4-tools | Sonnet / high | destructive tools review | A | Checked the RAM-snapshot claim against Proxmox source; owned the 128-cap error. |
| 2026-12-11 | dev-f1 | Sonnet / low | T-122, T-123 | A | Third quick, clean delivery in a row. Reward: raised to the default fixer for gate findings. |
| 2026-12-11 | qa-m4a | Sonnet / medium | T-106, T-117 | B | QA Lead: good proofs, but a stand-in tool and duplicates; branch lagged a cap change. |
| 2026-12-11 | qa-m4c | Sonnet / medium | T-109, T-110 | A | Systematic bounds tests, almost no overlap. |
| 2026-12-11 | qa-m4d | Sonnet / medium | T-111, T-112 | A | Whole-surface sweeps made weaker per-tool tests redundant. |
| 2026-12-11 | qa-lead-m4 | Sonnet / medium | M4 audit | A | Removed 70 duplicate or stale cases, each traced to a covering test. |
| 2026-12-11 | sec-m4-gate | Sonnet / high | M4 gate | A | PASS; checked the audit deletions by mutation; resumed cleanly after a usage limit. |
| 2026-12-11 | dev-lab | Sonnet / high | T-140 lab script | B | Strong tests and honest unverified list; but shipped a token leak under xtrace and a destroy with --purge that Security caught. Safety-critical scripts: review your own shell tracing and destructive flags before reporting. |
| 2026-12-11 | sec-lab | Sonnet / high | T-140 review | A | Reproduced the secret leak, fixed six defects with tests. |
| 2026-12-11 | dev-lab | Sonnet / high | T-141 template arch | B | Real-world failure fixed with a post-create check and 7 mutation proofs. Second review in a row where Security found a residual defect (empty pct config accepted). |
| 2026-12-11 | sec-lab | Sonnet / high | T-141 review | A | Tested the exact half-built lab state from the owner's failed run. |
| 2026-12-11 | dev-m5b | Sonnet / medium | T-136 packaging | A | Refused to guess action SHAs and left a failing lint instead; Manager resolved them. Raised licence, environment and PyPI decisions. |
| 2026-12-11 | qa-m5a | Sonnet / medium | T-131 coverage | A | Found the real weakness (combined figure hid branch gaps), added no padding tests. |
| 2026-12-11 | qa-m5b | Sonnet / medium | T-132 fuzzing | A | 46 properties, a 7-minute 20000-example run, honest about four surviving equivalent mutants and its own over-strict assertions. |
| 2026-12-11 | sec-m5 | Sonnet / high | T-130 traceability | A | About 105 own mutations, 8 real gaps found and rated honestly; nothing above Low. |
| 2026-12-11 | dev-m5a | Sonnet / high | T-134 leakage | A | Four deliberate leaks all caught by the sweep; reported the stderr correlation-id mismatch instead of hiding it. |
| 2026-12-11 | dev-f1 | Sonnet / low | T-143 live defects | A | Reproduced against the real node (read-only), kept F-2 honest as unresolved instead of guessing. Security sign-off of the golden and the 403 fallback is part of T-139. |
| 2026-12-11 | writer-m5 | Sonnet / low | T-138, T-137 docs | B | First pass skipped the verification I asked for; the second pass did it properly and fixed an exit-code error. Verify before reporting. |
| 2026-12-11 | qa-live | Sonnet / high | T-063, T-135 live run | A | Ran the real lab safely (lab VMIDs only, secrets by path), found five real defects, reported one deleted-guest incident immediately. Reward: owns live verification for the release. |
| 2026-12-11 | qa-lead-m5 | Sonnet / medium | M5 audit | A | Found two real fuzz holes and cut test runtime by about a quarter without deleting coverage. |
| 2026-12-11 | sec-release | Sonnet / high | T-139 release sign-off | A | PASS; verified every pinned SHA, inspected the built artifacts, added a test for the one gap found. |

## Sprint 1 (M6), rated together 2026-12-13

17 agents rated, 2 Exceeds (12 %), no Below. One rating per agent for the whole sprint.

| Agent | Tasks | Rating | Notes and action |
|-------|-------|--------|------------------|
| qa-live-m6 | T-162 live check | Exceeds | Found that pool allowlists refused every guest on a real node. No test or review could see it, and the sprint goal depended on it. |
| qa-lead-m6 | T-204, M6 audit | Exceeds | Cut `make check` from 283 s to about 105 s with coverage unchanged, and set a budget. Removes waiting for every later agent. |
| sec-m6 | T-152, goldens, rulings, sign-off, T-164 | Meets | Flagged the `pool` field as unverified before code existed; thorough gate. |
| sec-rev | story reviews | Meets | Reviews with reproductions; found the suspend/resume denylist anchor gap. |
| pm-m6 | backlog | Meets | |
| sm-scrum | ceremonies, records | Meets | Caught the missing QA Lead audit. |
| dev-m6a | T-153 | Meets | Follow-up needed on the denylist anchor. |
| dev-pools | T-154, T-159 | Meets | Note: fix rounds needed; keep list and get behaviour consistent. |
| dev-pause | T-155, T-156, T-205 | Meets | |
| dev-metrics | T-157, T-158 | Meets | |
| dev-pools2 | T-206 | Meets | Reported four judgement calls for Security instead of deciding them. |
| dev-m6b | T-207 | Meets | Followed the ruling over a wrong brief from the manager and said so. |
| qa-m6a | T-160 | Meets | |
| qa-m6b | T-161 | Meets | |
| qa | T-210 live rerun | Meets | Honest about what the run could not show. |
| writer-m6 | T-163 | Meets | |
| writer | T-208 | Meets | Fixed two old statements the live run had contradicted. |

Manager note: one developer was launched with an unfilled placeholder instead of the team
rules, and one brief misstated a ruling. Check each brief before launching.

## Sprint 2 (M6.1), decided by the manager 2026-12-14

Drafted by the SM and accepted by the manager as proposed. 18 rated, the manager included: 2
Exceeds (11 %), no Below.

| Agent | Tasks | Rating | Evidence |
|-------|-------|----------|----------|
| Security (sec-s2) | T-192 to T-200 reviews, T-202 | Exceeds | Stopped T197-1 (Medium: `--replace --base-url` dropped a config's allowlists) before merge; found the sdist build fallback in T-224; gate with its own mutants. One own miss, found and closed by itself (T192-8) |
| qa-live-s2 | T-221 | Exceeds | First PVE 8 runs; found T221-1 (Medium, a printed command that does not exist); first live guest outside a pool allowlist. Its red results caused by its own leftovers were identified as such |
| qa-sweep | T-201 | Meets | Close to Exceeds: T201-1 secret leak, the hang and the order flake traced to causes, carried T164-1 and T162-6 done. Runtime ended over budget (reported, not hidden) |
| dev-cli | T-192 | Meets | Approved first time, two Low fixed in T-193; fixed E-1 |
| dev-doctor | T-193 | Meets | 479-case parity test; three Low in review |
| dev-online | T-194 | Meets | Approved with Info only |
| dev-client | T-195 | Meets | Checked the OpenCode shape against the program; no High, Medium or Low |
| dev-writer-lib | T-196 | Meets | Two Low (leftover secret temp file, `chmod` advice) |
| dev-import | T-197 | Meets | One Medium needed a changes-required round; fixed with the two Low |
| dev-init | T-198 | Meets | One Low, one Info; stated the limit of the typed confirmation |
| dev-lab-export | T-199 | Meets | Note: four shellcheck findings reached CI (no local tool). Claimed mutants killed before reading the output, then corrected it unprompted |
| dev-fixes | T-223 | Meets | All four closed and passed live |
| dev-ci | T-224 to T-227 | Meets | Fast CI recovery and clear limits stated; T-224 needed one Security change |
| docs-m61 | T-200 | Meets | Ran the commands and found the CA-mode trap; three Low and three Info from review |
| lab-ops | two lab nodes | Meets | Both labs built and handed over; own `pipefail` stumble, self-reported |
| SM, planning (T-212) | refinement, planning | Meets | Flagged over-commitment and light Security points; both proved fair. Refinement written without the other roles (disclosed) |
| SM, close (scrum-s2) | review, retro | Meets | |
| Manager | merges, rulings, coordination | Meets | Misses recorded: merged a test fix without `make check` (CI red, RA-14); needed the user's reminder to delegate hands-on work (RA-18) |


## Quality and Security team, first round (2026-12-14, rated by mgr-qsec)

Four audit leads on Mythos 5.2 (qsec-sec2, qsec-test2, qsec-live2, qsec-docs2), after four Sonnet
predecessors (qsec-sec, qsec-test, qsec-live, qsec-docs) that were stopped by a session restart and
the staffing change. 8 rated, the manager included: 1 Exceeds (12 %), no Below.

| Agent | Tasks | Rating | Evidence |
|-------|-------|----------|----------|
| qsec-sec2 | V100 audit pass 2, T-237 re-check, T-228 review, T-165 pre-review | Exceeds | Found T237-1 and T237-2 (Medium: the non-GitHub reporting route could not work; "private branch" does not exist in a public repo) before the pull request, and QS-SEC-11 to 15; split the record into a publishable and a local version without being asked twice; T-165 verified against the PVE 8.4 and 9.3 sources and listed what it did not verify. One own miss: an early diary line named QS-SEC-11 before the public-repo rule (Low, reworded, history stays) |
| qsec-test2 | V100 test audit | Meets | 3,225 mutants, 18 findings and killing tests, no product defect found; explained its conftest change with before and after. Its three pytest slots starved the 1.0.0 gates until told to stop |
| qsec-live2 | V100 live black-box, Quickstart run, lab cleanup | Meets | Close to Exceeds on coverage (144 destructive cases per node, failure injection, containment with direct ACLs) but only Lows came out. Cleaned the predecessor's lab guests; restored the temporary cert and service changes. Delivered the Quickstart check docs2 needed |
| qsec-docs2 | V100 docs audit | Meets | 17 findings, fixed what the 1.0.0 docs needed, closed the Quickstart evidence gap with live2, noted the make check base uncertainty honestly |
| qsec-sec, qsec-test, qsec-live, qsec-docs (Sonnet, stopped) | first drafts | Meets | Each left a committed draft that the successor extended. qsec-live's destructive run was killed mid-way and left lab guests; the successor cleaned up |
| mgr-qsec | orchestration | Meets | Misses: briefed leads before the public-repo rule and had to move a plan out of the diaries tree (never pushed); did not catch the test slots starving the gates until the security lead reported it; Mythos model value not available in the Agent tool, so the first leads ran on Sonnet |


## Quality and Security team, second round (2026-12-15, rated by mgr-qsec)

Work since the first round: Sprint 3 redaction fixes, the Release 1.1.0 pass, T-170b (`pve_list_backups`) review and
live check, the Sprint 4 pre-reviews and the Sprint 4 diff and live passes. Seven rated (the manager included):
1 Exceeds (14 %), no Below. The Sprint 4 passes were done by two fresh Sonnet agents, because the four earlier leads
could not be resumed after the session restart.

| Agent | Tasks | Rating | Evidence |
|-------|-------|--------|----------|
| qsec-sec2 | T-165 follow-up, T-170a, T-170b design and code review, 1.1.0 redaction re-check | Exceeds | T-170b passed with two Low items found and fixed before merge; the redaction re-check closed the 1.1.0 findings with proof; every Proxmox privilege claim in the backup design came from the package sources and the unverified rest was listed. The design answers it left made the Sprint 4 pre-review of clone and backup quick |
| qsec-test2 | T-170b test audit, leakage test review | Meets | Mutation-checked the new tests and named the weak canary rule that Sprint 4 then tightened. Nothing that changed a decision |
| qsec-live2 | T-170b live check on PVE 8.4 and 9.3 | Meets | Listed with the pair, not listed with read-only privilege, out-of-scope backups not returned. Two live tests it wrote needed fixing and a rerun is still open |
| qsec-docs2 | 1.1.0 docs pass | Meets | Docs matched the code on the points checked; no open Security point |
| security diff review (Sprint 4, Sonnet) | T-245, T-248, T-249, T-247 and config, log, privilege changes | Meets | Mutations run and all caught; four Info items, none needing a fix. Ended its first run without handing back a report |
| live check (Sprint 4, Sonnet) | HA task types, pending-reboot snapshot, CA refusal, unknown-tool envelope | Meets | Confirmed `hastart` and `hastop` on both versions and said plainly what it could not run. Same miss: no hand-back on the first run, and the lab ran for the whole check |
| mgr-qsec | pre-reviews, sign-offs, orchestration | Meets | Misses: `git add -A` in the shared diaries repo pushed other agents' files; sent messages to dead agent ids before starting fresh agents; briefs did not say "hand back in your final message" (two agents ended without a report); the Medium shared-storage point came from my own read, so the sketches should have named it |

## Sprint 4 (2026-12-15), rated by mgr-dev

14 rated: 1 Exceeds (7 %), no Below. The manager's own rating is left to the Senior Manager; inputs below.
mgr-qsec's leads are rated by mgr-qsec.

| Agent | Tasks | Rating | Evidence |
|-------|-------|----------|----------|
| security-engineering reviewer (s4-seceng-review) | review of T-245, T-248, T-249 | Exceeds | Ran the new tests and its own mutants (killed all), and found two real "should" items before Security's pass: a failed registration could be retried and re-add tools, and the umask-002 start-up break needed upgrade notes. Both fixed same day |
| dev, T-245 | CA bundle check at start | Meets | Tests first, five mutants, reused the one shared rule and kept doctor parity. Stated the ambiguity (stricter than the plan: directories above) instead of hiding it; the umask test dependence it created was found and fixed by itself |
| dev, T-248 and T-249 | unknown-tool envelope, add_tool guard | Meets | Two commits, tests first, goldens unchanged, named what the guard does not cover. The once-only gap was caught in review, not by the dev |
| dev, fixes | review follow-ups | Meets | Test failed first on old code, small fix, upgrade notes |
| dev, flaky test | secret-cut masking test | Meets | Made the test deterministic and kept its mutation proof; it showed it stable by repeated runs |
| QA, T-247 | canary rule | Meets | Exact allowed shape, an unknown-tool phase, mutants for old rule and disabled check; branch dependency stated |
| security-eng, T-246 design note | output scoping | Meets | Close to Exceeds: options A to E, golden effect and VERSIONING impact per option; Security signed option B with 7 conditions. Left no sign-off for itself |
| writer, T-251 and T-252 sketches | clone, create-backup | Meets | Flagged the tier disagreement between plan and pre-review, the missing switch and denylist exemptions, and marked unverified Proxmox facts |
| docs, T-244 and T-250 | TOOLS.md, request | Meets | Checked statements against code, refused to add an unsupported PVE 9 sentence, left cells pending until the live check |
| docs/PO, backlog commit | T-256, Info items | Meets | Correct rows, no detail |
| PM (planning) | technical plan | Meets | Golden flags and conflict map held up in practice; found the T-244 gap early |
| PO | refinement | Meets | Nine stories with acceptance; kept design-only items from becoming code |
| SM | README, planning | Meets | Planning was written from both inputs; the PO approval line stayed "proposed" in the file and Sprint 3 velocity was still pending |
| integrator | merges and pushes | Meets, with a note | Merged cleanly and checked goldens each time. Pushed sprint-4 after a first `make check` with rc=2 (flaky test) although told to push only on rc=0; it disclosed this itself at once and the rerun was rc=0. My call: not Below because the instruction was one chained step from me and it self-reported, but any repeat is Below. Since then it checks, reads the rc and pushes separately every time |

Manager inputs for the Senior Manager: the agents' reports mostly did not arrive through the handoff, so I
verified branches and re-ran `make check` myself each time (rc=0 each time). My miss: the chained check-and-push
instruction (IMP-005).

## Managers, Sprint 4 (2026-12-15), rated by the Senior Manager

Across the sprint, 2 Exceeds of 21 ratings (about 10 %), no Below.

| Agent | Tasks | Rating | Evidence |
|-------|-------|--------|----------|
| mgr-dev | Sprint 4 plan, build, merge, flaky-test fix, records | Meets | Delivered the whole committed sprint, `make check` re-run by the manager each time, no golden changed, and disclosed the integrator's push after a failed check at once and fixed the cause. Misses: the chained check-and-push instruction behind IMP-005; agent hand-backs went missing and branches had to be read instead |
| mgr-qsec | sketch pre-reviews, T-246 sign-off, diff and live passes | Meets | Sketches answered point by point, one Medium design point raised, option B signed with conditions, Sprint 4 passed Security without blockers. Misses as it recorded them: `git add -A` pushed others' files, messages to dead agent ids, briefs without a hand-back line. Round-two ratings for three leads rest on handoff evidence only and are soft |

## Sprint 5 (2026-12-15), rated by the Senior Manager

Sprint 5 had no standing mgr-dev or mgr-qsec agent: I ran the manager work and the quality-and-security
coordination directly, so the roles below are rated together, from the facts in
`scrum/sprint-05/review.md` ("Manager performance data"). 11 ratings: 1 Exceeds (9 %), no Below. 1.2.0 shipped
on 2026-12-15 (36 of 39 committed points counted; the clip half of T-256 moved to Sprint 6 by the user's decision).

| Role | Tasks | Rating | Evidence |
|------|-------|--------|----------|
| live lab agents (three windows) | T-259 lab check, wave-3 live check, final re-check | Exceeds | The wave-3 run found a real Medium that no test or review had seen (the backup busy check was blind for a token without `Sys.Audit`), plus a Low and an Info; the final window proved both fixes on both versions with wire evidence and found one more Low. Each window was scripted, torn down and swept across all regions. This is the one rating the sprint's release gate depended on |
| Security team (lead, reviewers) | reviews of T-256, T-257, T-258, T-263, Info items, live fixes; rulings | Meets | Two Medium findings in T-257 that the developer's own run could not see, 19 mutants on the live fixes, denylist fuzz of millions of strings, clear rulings including the cross-kind case. Misses: reports re-delivered many times after backgrounded gate runs |
| developers | T-256, T-257, T-258, T-263, T-260 to T-262, flaky test, live fixes, release pass | Meets | Named mutants in every commit body, review changes closed one commit each, no golden changed without Security. Misses: an invented role name (ruled out), `git checkout` of a file discarded uncommitted edits (T-256), a stale-bytecode mutation rerun |
| integrator | eight integration rounds | Meets | Plain pushes only, push only on rc=0, goldens checked by sha256, applied a shared-document diff instead of a whole-file checkout after seeing it would delete a paragraph. Miss: one trailer redo |
| QA Lead | mutation checks, test review | Meets | Work is visible in the developers' and Security's diaries; no separate Sprint 5 diary, so the evidence is soft (RA-30 on bytecode caches) |
| technical writers | 1.2.0 notes, setup sections, TEST_REPORT | Meets | Statements checked by running where possible and the unrunnable ones listed; the final TEST_REPORT section was written from a diary and said so |
| PO | refinement, backlog | Meets | Honest counting (36 of 39, T-256 as 5 of 8) and clear sub-items. Miss: proposed an ID that was already in use (T-264) and rank collisions reached `sprint-5` before the integrator fixed them (RA-28) |
| SM | planning, ceremonies, records | Meets | Planning and the closing records were complete and marked what could not be verified. Sprint 3 completion is still unrecorded |
| records agent | review, retro, velocity | Meets | Marked the unverifiable items (lab window count, repeated reports) instead of filling them in; the lab window count was corrected afterwards from the diaries |
| Manager (me, acting directly) | Sprint 5 plan, build, merge, release | Meets | Whole committed scope delivered, every gate rc read before each push, three lab windows with the user's approval each time, cleanup scoped conservatively. Misses: I said "T-263's prerequisite work" was in `sprint-5` before it was; I let repeated reports run before telling agents to run gates in the foreground and report once; the T-264 duplicate reached `sprint-5` |
| Quality and Security coordination (me, acting directly) | rulings routing, live-fix cycle | Meets | The probe re-check was routed to a lab window as Security required before the tag. Miss: the lab-window count and cost were not tracked (RA-31) |

Fix expected next sprint: gates run in the foreground with one report (RA-27), backlog IDs checked before use (RA-28), shared documents merged by diff (RA-29), lab windows planned with node-hours (RA-31).

## Quality and Security team, Sprint 6 (2026-12-16), rated by mgr-qsec

Five reviewers (security, test, live, docs, critic) plus the fix and re-verification cycle. 7 ratings: 1 Exceeds
(14 %), no Below. Evidence: the gate record `docs/security/reviews/sprint-06-gate.md`, the lead hand-backs, and
my own re-runs on the tip (full gate rc=0, one surviving mutant re-run per open Medium test finding).

| Agent | Tasks | Rating | Evidence |
|-------|-------|--------|----------|
| Security Lead | whole-change review, S6L-1 to S6L-10, rulings on the lab window | Exceeds | Found the finding of substance of the sprint: the new pre-check changes what a caller can learn about hidden guests, reproduced against the released version, which the Sprint 5 acceptance had not seen. Caught a signed condition (the cap rise) that existed only in a diary, wrote rulings with named owners and "before the tag" lines, ran 14 own mutants and two full gates (one failed rc=2 by chance and was traced to its cause). Misses: the map (below); the order of Proxmox's own refusals for the S6L-1 set-up is not lab-measured |
| Security Lead, attack-surface map | docs/security/ATTACK_SURFACE.md | Meets | 44 tools, 44 registry entries, tier counts, pins, limits and defaults all held when the Docs Lead re-ran them; one count is an undercount (HD-17, Low) |
| Test Lead | mutation of T-267 and T-256.2b, flake root cause, re-verifications | Meets | Two Medium test holes shown with whole-suite runs of combined mutants (the suite stayed green), the flake traced to a short number in text with a random id, a fix cycle that re-ran variants and said where its own first fix fell short. Misses: the first fix was narrowly not closed and her follow-up commit is her own, so two Mediums are still open on the tip until a second reader merges them |
| Live Lead | lab-window review, QS6-LIVE-1 to 8, re-verification | Meets | Medium finding on a transport detail the lab had checked only on a direct connection, closed with variants; teardown confirmed from the cloud's records; gaps between diary and kept evidence listed rather than smoothed. No lab node used, none requested |
| Docs Lead | docs review, HD-01 to HD-19, re-verifications | Meets | Close to Exceeds: six Medium findings, among them a traceability gate that skipped 12 tagged bullets (83 references) and a changelog that overstated the live check; closed three with independent re-readers. Miss: her own corrected rule sentence was one case short, found by her own re-check, so HD-04 is still open |
| Critic | independent re-run of the claims that fix severity, AC-01 to AC-07 | Meets | All 12 claims it re-ran held, with combined-mutant evidence; seven own findings, one Medium (the pre-check tested in one set-up) and a decision note for S6L-1 |
| Fix and re-verification cycle | eight fixes, second-lead re-checks | Meets | Five merged and re-verified; three reported not closed rather than waved through; no re-check was done by the author of the fix. Fix expected next sprint: reviewed test commits are merged on the day they close a Medium (QT-S6-01, QT-S6-03 were left on review branches) |

Manager note (mgr-qsec, for the Senior Manager to rate): I ran the gate, repro and build myself, re-ran one mutant for
each open Medium test finding before writing "open", and kept every unfixed detail in the private folder. Misses: three
fixes were not closed within the cap and two Medium findings had no fix attempt; I did not run a second reader on the
Test Lead's own commits.

## Primary team, Sprint 6 (2026-12-16), rated by the Scrum Master for the Senior Manager

Scale as revised 2026-12-12 (D-22). 10 ratings: 1 Exceeds (10 %), no Below. Evidence: the agent diaries, the Security gate
record on `sprint-6`, the close verification and the sprint records (`scrum/sprint-06/review.md`). I re-ran nothing; return
codes are as the agents reported them. The Quality and Security team's Sprint 6 ratings are above (rated by mgr-qsec) and not repeated.

| Role | Tasks | Rating | Evidence |
|------|-------|--------|----------|
| live lab agent (one window) and runbook | block 0 caps gap check, T-267.1 table, T-267 re-check, teardown | Exceeds | One window, 0.7 of 8 approved node-hours, scripted and torn down and swept the same day. The caps check measured valid `boot` and `cpu` values (212 and 151 characters) above the proposed cap of 128, which became a signed condition and then the cap rise to 256 (S6L-3); the table was identical across five identities on both versions and the answer set fed the developer. Misses: a few fields not measured (guest state strings, 9.3 maxima), stated in the diary rather than smoothed |
| Product Owner | refinement, backlog, Sprint 7 rows | Meets | Order of work held; rows T-273 to T-280 cover every ticket item of the gate (each id mapped by the QSec manager). Misses: two backlog corrections still owed at close (a done item left in T-279, rows for SCV-3 and AC-04) |
| Project Manager | technical plan | Meets | Sizing and conflict map were right where checked (merge order held, one docs conflict class resolved by diff). Miss: the plan made the live table a merge gate for T-267 and said "never merges without it" without a change entry when the rule was later reworked (RA-36) |
| Scrum Master (me) | planning, ceremonies, close | Meets | Planning reconciled PO and PM inputs in a table and wrote the totals under each user answer; the close marks what is unverified and gives two velocity figures instead of picking one. Misses: no daily record until the first batch was well under way (RA-12 only partly met); the Sprint 3 completion still blank; my finding-to-story mapping is a judgement |
| developers | T-266, T-258.1, T-256.3, T-267, T-256.2b, T-256.1, close-out branches | Meets | Failing test first and named mutants in commit bodies (11 hand mutants on T-267, all killed; 16 on the argument check by the verifier); no golden committed without Security. Misses: T-267 tests held a chance assertion that failed a gate (S6L-8) and a test hole shown by whole-suite combined mutants (QT-S6-01); one type-check slip in the first full gate of the cap change (rc=2, fixed); two stories carry open Low tickets (S6L-4, S6L-7) |
| Security engineers (story reviews, goldens) | T-256.2a note, T-266, T-258.1, T-256.3, T-256.2b, T-267 reviews and goldens | Meets | 17-condition clip note signed before code; goldens regenerated, read and committed alone; the T-267 review checked fail-closed on every status and byte-equality of refusals. Miss: the cap rise written into the note's table was not applied until the lead review found it (S6L-3), and the T-267 privilege comment was left stale (QS6-LIVE-8) |
| QA Lead | audit of the Sprint 6 tests, mutation runner | Meets | 63 mutants from the commit bodies run with a runner that clears bytecode and restores with a later mtime (RA-30), all killed; vacuous and duplicate tests removed in four small commits; four mutants that die at import were counted and flagged as saying nothing. Miss: two of her statements did not hold as written (QT-S6-11, accepted; she corrects the lines) |
| integrator | merges of every story, fix and close-out branch | Meets | Plain pushes only, gate rc=0 after each merge per the diary, goldens untouched by merge, sha checked twice, an add/add conflict resolved by applying the later diff and hash-checked. Misses: none recorded; the reports were not repeated (not verified) |
| docs writers | T-269, T-270, T-255 note | Meets | Backlog and checklist hygiene with a disposition table for the older Info items; closing docs checked against the code. Misses: the docs review found six Medium and thirteen smaller points (a changelog line that overstated the live check, a wrong cross-reference copied forward), so the first versions were not verified enough (RA-02, RA-38) |
| manager (acting) | sprint run, merge order, user decisions | Meets | Whole scope landed on `sprint-6`; every user decision of 2026-12-15 and 16 was brought as a decision; no push to `main`, no tag. Misses: the review and the close were hit by two usage-limit pauses (RA-39); two Medium findings were reported fixed before they were closed on the tip (RA-34) |

Fix expected next sprint (the only ratings with a note): backlog corrections done on the day (PO), a dated entry when a plan gate changes (PM, SM; RA-36), cross-references checked against their target (docs writers; RA-38), a second reader for any fix of a Medium before "closed" (RA-34).

## Primary team, Sprint 7 (2026-12-16), rated by the Senior Manager

Scale as revised 2026-12-12 (D-22). 16 ratings: 2 Exceeds (12.5 %), 14 Meets, no Below. The Manager agrees with every line and objects to none; the rating of `s7-mgr` is the Senior Manager's alone. Evidence: the agent diaries, the Security gate record, the hand-backs, the integrator's merge records and `scrum/sprint-07/ratings-input.md`; nothing re-run by the Scrum Master. "Not seen by the Manager" marks evidence the Manager did not see at first hand; for those lines the evidence is the gate record, the hand-backs and the merge records.

| Role | Tasks | Rating | Evidence |
|------|-------|--------|----------|
| Security Engineer (`s7-sec`) | four rulings, reads of every code branch, five golden commits, gate records, closing-read fixes | Exceeds | Rulings given before the build, so no code story was built twice; found the copied separator set that 1411 tests missed, had the hand-written equality removed, found the third kind of skipped task row. One reader for a sprint that had five reviewers in Sprint 6; every finding fixed in its branch within hours; own mutants on each read (fifteen on the registry); goldens read as JSON and hashed. Not seen by the Manager: the separator-set finding (S7O-1), the third kind of skipped task row, the deletion of the unneeded equality. Reported own overstatement in the CloneHandle text. All four closing-read Info items were in its own texts, fixed the same day |
| Manager (`s7-mgr`) | delivery review, order of branches, hand-back checks | Exceeds | Eight plan changes that took out both late collisions (T-277 (a) after T-273, the changelog test, the guard moved), fixed on paper before any build; the 520 permission combinations compared before and after T-268 found the hidden warning and led to the narrower filter (R25); a `base_url` mutant found the untested equality; a reviewer's own mutant at each batch. Rating is the Senior Manager's alone |
| Product Owner | refinement, RA-37 ruling, backlog, Sprint 8 order | Meets | Checked the open items against `main`, not the records; the RA-37 ruling and the Sprint 3 evidence held; rows T-283 to T-289 added. Backlog statuses were corrected after the closing read |
| Project Manager | technical plan | Meets | Sizes held (every size accepted); four differences from the PO listed. The Manager's eight changes to order and batches followed |
| Scrum Master | planning, record corrections, four dailies, review, retro | Meets | Planning sum shown from rows; Sprint 6 records corrected next to the old text, including my own wrong count and "check not run". Dailies marked "as reported" |
| integrator (`s7-int`) | Track A, batches M1 to M7 | Meets (close to the line) | Every batch gated with the return code read and the 1.3.0 release without a slip: tagged on a gate rc=0; each batch gate rc read, hashes checked, no force push; stopped and reran a gate when the test changed. Not seen by the Manager at first hand except M1 |
| developer, clone (`s7-dev-clone`) | T-281, T-276, T-275.1 | Meets | 5 points; found the recorded mutant no longer existed and pinned what the code reads today; audit outcome change named. One Info |
| developer, registry (`s7-dev-registry`) | T-274 | Meets | 3 points; full class table instead of a random draw; one Info (a write table, as a test commit) |
| developer, output (`s7-dev-output`) | T-273, guard, T-271, S7O-3 wording | Meets (close to the line) | The hardest story, with strong mutant proofs: eleven mutants, each with its killing row; one Low (S7O-1) fixed. Kept a false claim when rewording T-271, then found the same claim in the status record that 18 tools return. Reported an example string from a private note before commit. Not seen by the Manager: the kept false claim in the T-271 text |
| developer, tests (`s7-dev-tests`) | T-277 (b), (c), T-283 | Meets | The RA-35 grep across the tree and reasons written where missing; T-283 counts the two quoted old pointers instead of hiding them. Pointer shapes it does not read are named in the docstring |
| developer, hygiene (`s7-dev-hygiene`) | T-275.2 lists, T-277 (a) | Meets | Grepped the old behaviour first (RA-32); pinned the real wall for the dead check; reported that the first mutants survived (two walls on one field). Two weak spots in the corpus tests found by QA |
| developer, config (`s7-dev-config`) | T-282.1 | Meets | Two Low (an equality the brief asked for, and the Manager's) and one Info, all fixed in 26d1cd1. The equality came from the Senior Manager's brief and is not held against the developer |
| developer, small (`s7-small`, Haiku) | stretch T-254, T-268, two tests | Meets | 3 stretch points kept apart; T-268's first cut over-claimed the same-grant reading and hid a warning, fixed under R25, but the brief was looser than the acceptance text and the developer said so; reported its own lost edit unasked, restored from a saved copy; flagged the brief-versus-refinement wording difference |
| docs writer (`s7-writer`) | T-279, T-284, T-280 | Meets | Every sprint sentence read against the code; one inexact sentence found; corrected its own test note when a mutant survived. The old sentence also stood in places beyond the three files searched, found by a reviewer |
| closing reader (`s7-reader`) | one fresh read of the whole diff | Meets | No High, Medium or Low; four Info on wording; own mutants; kept to proof apart from suspicion |
| QA reader (`s7-qa`) | second reads, test audit | Meets (close to the line) | Found that no tool-level test fed hostile text to the pending reads; audit done (R29). Put three failures in its timed run down to load without testing that; the cause was an ignored SIGHUP (R30). Not seen by the Manager: that finding and the load attribution. A timing run held the test lock while the release gate waited, about five minutes |

Fix expected next sprint (the notes that matter): a story brief states the outcome and gives a reason for any constraint on how (RA-40); a whole-tree grep for the old sentence before a docs story (RA-41); a Haiku change read in full (RA-42); the reviewer's own mutant and a before-and-after comparison (RA-43); never switch branches in the main checkout.
