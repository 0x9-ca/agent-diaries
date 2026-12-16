# Refinement 07 (Sprint 7)

Date: 2026-12-16. Author: Product Owner (Odile). Inputs: `AGENT_BRIEF.md`, `README.md`, `../sprint-07-candidates.md`, `docs/PRODUCT_BACKLOG.md` (rows T-253 to T-282, D8), the Sprint 6 gate record (sections 6, 7, "Raised after the review"), `docs/RELEASING.md` (open items), `docs/TEST_REPORT.md` (release provenance check), `docs/VERSIONING.md`, `../sprint-06/review.md` and `retro.md`, `../RETRO_ACTIONS.md`, `../VELOCITY.md`, `../sprint-06/refinement.md`, and `main` at a7c404b (checked with grep, not from the records). Generic wording only: unfixed findings appear by id and the gate record's generic title. Points are PO sizes (1/2/3/5/8); the team re-estimates at planning.

## Sprint goal (one)

Cut 1.3.0 from the reviewed Sprint 6 content, then close the Low and Info follow-ups of that review (registry, output shaping, clone pre-check tests, test holes, release verification) so that the next release carries no known gap in the guard itself.

## Standing constraints
- No tags, releases or PRs by agents. The repository owner merges, tags and publishes; the Senior Manager sets the number and date. Restore stays a no. No lab window (declined 2026-12-16): nothing here needs one.
- Goldens (`tests/security/*.golden.json`, `tests/fixtures/tier_tools.json`, `pool_treatment.json`) are regenerated only by the Security Engineer, one commit each (brief). If a golden moves that a story did not predict, stop.
- Capacity is the main team only. The Quality and Security leads are not started, so there is no five-reviewer pass this sprint (see Risks).

## Track A: Sprint 6 completion (first)

Each item was checked against `main` (a7c404b) now, not read from the records.

### Still open (real work)

| # | Item | Evidence it is open now | Owner | Points |
|---|------|-------------------------|-------|--------|
| A1 | Version and date for 1.3.0 | `pyproject.toml` line 3 is `version = "1.2.0"`; `CHANGELOG.md` line 3 is `## Unreleased`; RELEASING open item "The version and date are set" is unticked | Senior Manager (number, date); integrator (commit, `uv lock`) | 0 (release work) |
| A2 | AC-04 confirmation: the owner's "document the rest" covers the environment-settable bounds | RELEASING open item is unticked; gate record section 6 item 4 says the Security Lead and the Senior Manager confirm once. Depends on D8 below | Senior Manager, Security Lead | 0 |
| A3 | Final gate on the exact commit to be tagged: `make check`, `make repro`, `make build`, return codes read, CI green on `main` first | RELEASING open item unticked; gate record item 8 "Open". The gate record's runs are on the `sprint-6` tips, not on a7c404b plus the A1 commit | Integrator; QSec Manager's duty falls to the Security Engineer this sprint | 0 |
| A4 | T-280, remaining scope (see below) | `docs/PRODUCT_BACKLOG.md` row 36 still says "needs a published release and a newer `gh`"; gate record HD-16 and AC-03 still "Open, ticket" | Docs with release owner | 1 |
| A5 | Owed record corrections (list below) | each line has its own evidence | PO, SM, Security Engineer | 0 |
| A6 | Sprint 3 completion figure | `VELOCITY.md` row 03 says "pending"; `SPRINT_LOG.md` row 03 says "in progress" | SM | 0 |

### Checked and already done on `main` (no work; do not re-open)

These are the "owed" items of the Sprint 6 review's "Before the tag" list that the sprint's last merge closed:
- SCV-1 (wrong requirement pointer): `grep "SR-35, item 7" docs` finds only the gate record's own description; `SECURITY_REQUIREMENTS.md` lines 573, 634 and 702 read "SR-41 item 7".
- SCV-2 (clone check 6 wording): `grep "confirmed question" docs/TOOLS.md` finds nothing; `TOOLS.md` around line 1250 says that with `confirm_destructive = client` and a client that cannot ask, no person is asked.
- The Known-limits line (order of Proxmox's own refusals, free-number read behind a real intermediary, not measured): present in `CHANGELOG.md` line 128 and `TOOLS.md` line 1258.
- Backlog corrections: rows T-281 (SCV-3) and T-282 with D8 exist; `T-279` no longer lists HD-17.
- `boot` and `cpu` caps at 256, rows T-273 to T-280: ticked in RELEASING and present.
- T-255 itself: it ran (next section).

### The T-255 record error

`docs/TEST_REPORT.md` lines 656-658 ("Release provenance check", dated 2026-12-15) record that the PyPI hashes match and `gh attestation verify --repo 0x9-ca/proxmox-mcp` (GitHub CLI 2.107, user-local) passes for all six files of 1.0.0, 1.1.0 and 1.2.0, naming `release.yml` at the matching tag, with the PEP 740 records matching; `CHANGELOG.md` line 103 repeats it. The Sprint 6 review, the velocity row, the handoff and the gate record's HD-16 say it was not run. The run is the evidence; the records are wrong. One thing was not done and the report says so: no independent cryptographic check of the PEP 740 signatures (record contents and digests only). That is the honest remaining gap and it feeds T-280.

### Owed record corrections (A5)

By diff, never whole-file checkout (RA-29); each as a dated correction line, not a silent rewrite.
1. `VELOCITY.md`, Sprint 6 row: T-255 was run; recount per the RA-37 ruling below; name the rule and the literal alternative. SM.
2. `sprint-06/review.md`: the T-255 row, "Not counted although merged", and "Before the tag" item 6 ("the check itself was not run"); also "the merge to `main` and CI on `main` are not verified" is now verified (a7c404b, CI green per the Senior Manager's README). SM.
3. The Sprint 6 handoff (Senior Manager's file): same T-255 line. Senior Manager.
4. Gate record `docs/security/reviews/sprint-06-gate.md`: a dated note under HD-16 and AC-03 that the check ran on 2026-12-15 (TEST_REPORT lines 656-658). Whether HD-16 is then "closed" is the Security Engineer's call, not mine; I recommend closed on that evidence, with the PEP 740 signature check named as not done. Security Engineer.
5. `docs/PRODUCT_BACKLOG.md`: row 36 (T-280) rewritten to the remaining scope below; row T-255 "merged on `sprint-6`" reads "merged to `main` in a7c404b" (same for the other Sprint 6 rows that say `sprint-6`: T-256.1, T-256.3, T-258.1, T-266, T-267). PO, in this sprint's backlog commit.
6. `SPRINT_LOG.md`: row 03 ("in progress") and row 05 ("1.2.0 not tagged, pending") are stale; 1.2.0 is tagged and published (`VELOCITY.md` note of 2026-12-15, `CHANGELOG.md`). `sprint-03/README.md` status line is also stale. SM.
7. RA-37 in `RETRO_ACTIONS.md`: set to closed once the ruling below is in the Sprint 7 planning record. SM.

### Sprint 3 completion figure (A6)

Not recorded in any sprint record (no review or retro exists for Sprint 3). From the product repository's history, the evidence is:

| Story | Pts | Evidence on `main` |
|-------|-----|--------------------|
| T-236 | 3 | `c24934a` merge s3-writer; community files present |
| T-237 | 2 | same merge, `ae7cff9` |
| T-238 | 3 | same merge, `08d6263`, `9ea964b` |
| T-228 | 2 | `78bf92d`, `cef5813`; merge `640a532` |
| T-239 | 4 | `907afe8`; merge `640a532` |
| T-241 | 1 | `28b954e`; merge `640a532` |
| T-243 | 3 | `9faa827`; merge `640a532` |
| T-165 | 5 | `ef48142`, merge `0a9ef73` |
| T-233 | 3 | `453e214`; merge `a048902` |
| T-166 | 3 | `2d89c32`; merge `7df7367` |
| T-170a | 3 | `0507316`; merge `3f98aee` |
| **Evidenced** | **32** | all of the above released in 1.1.0 (`66929b7`) |
| T-242 (Security review and gate) | 3 | no gate record in the public repository (only `sprint-06-gate.md` exists); 1.1.0 shipped, so a gate probably ran, but it is not evidenced here |
| T-240 (README "if something goes wrong", triage) | 1 | no commit; `grep -i "goes wrong\|triage" README.md SUPPORT.md` finds nothing: not done |

Proposal: close the Sprint 3 row as **32 of 36 evidenced** (35 if the Security team's private folder holds the gate, which the SM may check once and then stop; T-240 not done, 1 point, left in the backlog as P1 row 10 of the old table). Do not chase it further: it is 1.1.0 history and no sizing depends on it. Sizing keeps using Sprints 4 to 6.

## RA-37 ruling: how an open Low or Info ticket counts against a story

**Ruling.** An open Low or Info finding that has a backlog row does not hold back the story it was found in. A story counts, at its full points, at the merge that closes the sprint, when all three hold:
1. its acceptance criteria pass as written (the test or the check the criterion names);
2. no Medium or High finding on it is open: each is closed with evidence on the merged tip, or decided in writing by the repository owner (as S6L-1 was);
3. no "before the tag" item on it is open at the merge to `main` (the sprint's close).

The one exception that holds a story back: a Low or Info finding that shows one of the story's own written acceptance lines is not met. The review names the line. A finding about something the criteria did not ask for is a ticket, not a failed story.

Why: a ticket with a row is scheduled work and earns its own points in the sprint that does it (T-273 to T-282 do). Holding the parent back as well would count the same work as missing now and again as done later, and it made Sprint 6 read as 11 when 24 changes were merged, gated and passed. The count tells the team how much it can carry; the findings list tells the reader what is open. Each story's open tickets are listed as "carried" in the review so nothing is hidden. The rule applies from Sprint 6 (re-counted below); the velocity row names it and gives the literal alternative (RA-37 check).

**Sprint 6 under this ruling, with T-255 corrected: 24 of 24.**

| Step | Figure | Basis |
|------|--------|-------|
| SM literal rule (any finding open at close holds the story) | 11 | `review.md` |
| SM alternative (open Low and Info tickets not held) | 21 | `review.md`: 24 minus T-255 1 minus T-270 2 |
| T-255 corrected: it ran and passed; its criterion (checks pass on the three releases, result written generically) is met; HD-16 and AC-03 are Low tickets (T-280) | +1 = 22 | `TEST_REPORT.md` lines 656-658 |
| T-270: its three open "before the tag" docs items (SCV-1, SCV-2, the Known-limits line) are closed on `main` at the sprint's merge (a7c404b); AC-06 is a Low ticket (T-279) | +2 = **24** | grep evidence above |

I checked the other 21 points against the exception: T-256.2b (S6L-4, HD-07, QT-S6-06), T-258.1 (AC-02) and T-267 (QT-S6-05 and the other Low and Info tickets) each have only Low or Info tickets about things their criteria did not ask for; T-267's one Medium (S6L-1) is decided by the owner in writing; T-269's two owed corrections are done on `main`. None meets the exception. Not verified by me: the final gate on a7c404b itself (A3). The velocity row should carry 24, the rule, and the 11 and 21 as alternatives. For sizing: counted 21 (Sprint 4), 36 (Sprint 5), 24 (Sprint 6); average 27.

## Track B: ranked Sprint 7 stories

Order is by risk closed times value; the build order is in Waves. "Golden" says whether a Security-owned golden is expected to move. All Track B rows are Low or Info; none blocks 1.3.0.

| Rank | ID | Story | Pts | SR | Tier | Golden moves |
|------|----|-------|-----|----|------|--------------|
| 0 | T-280 | Release verification, remaining scope (Track A) | 1 | SR-40 | n/a | no |
| 1 | T-274 | Registry enforces the new entry's property at load; denylist fuzz against the SR-19 backstop | 3 | SR-05, SR-19 | n/a (registry) | probable: `registry.golden.json` if the property becomes a golden field; Security decides |
| 2 | T-273 | Output shaping: a shown tag is a whole item or the cut is marked; identifier-like field bound to its form; tag work bound pinned | 3 | SR-23, SR-07 | read | probable: `output_models.golden.json` (added `pattern` or bound); Security |
| 3 | T-276 | Clone pre-check tests: exact taken-answer match on every axis; fixtures hold full recorded answers and are replayed; 9.3 wording in a leak list | 2 | SR-41, SR-22 | destructive | no (fixtures and tests only) |
| 4 | T-277 | Test hardening: hostile corpus covers the lost field and the passing regression class; older fuzz property made robust (RA-35); renewed guest check before a backup tested in the common set-up and with wait | 3 | SR-12, SR-23, SR-35 | lifecycle (backup) | no |
| 5 | T-275.1 | Wrong-type free-number answer gets its own refusal text and still fails closed; comments and docstrings match the evidence (S6L-7, QT-S6-12, HD-18) | 2 | SR-22, SR-41 | destructive | no expected (runtime text, not a surface description); stop and report if one moves |
| 6 | T-281 | Model-facing description of both clone tools says `pool` is refused without a pool list (SCV-3) | 1 | SR-32, SR-41 | destructive | yes: clone surface golden(s), descriptions only |
| 7 | T-283 (new) | Check that every "SR-NN item N" reference resolves to an existing item (RA-38) | 2 | SR-39 | n/a | no |
| 8 | T-282.1 (new split) | Start-up warning when `clone_tools` is on and `allowed_vmids`, `allowed_pools` or `confirm_destructive` comes from the environment (pending D8) | 2 | SR-14, SR-41 | n/a (config) | no |
| 9 | T-275.2 | Hygiene: dead guard and constant-zero fields removed or justified; list-handler validation order (AC-07, ruling below); stale comments (QS6-LIVE-8, S6L-I2, QT-S6-07) | 2 | SR-13, SR-23 | read | no expected |
| 10 | T-279 | Cut-length sentence made exact and checked against the code (AC-06) | 1 | SR-23 | n/a | no |
| 11 | T-272 | Test: the stderr line for a failed audit write does not contain the supplied tool name | 1 | SR-21, SR-31 | n/a | no |

Committed: Track A 1 + Track B 22 = **23 points**. Reserve for findings: **4** (27 total, the three-sprint average). I commit under the average because Security is a single narrow pipe again: three goldens can move (T-274, T-273, T-281), each a separate Security commit, and the review depth is thinner without the Quality and Security leads.

Stretch, only from unused reserve, in this order: T-253 (3), T-271 (1, rides on T-281's golden pass), T-254 (2), T-268 (1) = 7.

### Acceptance (testable) and test notes

**T-280 (1), remaining scope.** T-255 already ran, so what is left is not a first run. (a) Close HD-16 on the TEST_REPORT evidence (Security Engineer's call, with the PEP 740 signature check named as not done). (b) AC-03: change the documented command in `RELEASING.md` "Verify a release" to pin what the text beside it claims. Today it says the result "must say" repository, workflow and tag, which the reader checks by eye; the command should enforce them (the `gh attestation verify` flags for the signer workflow and the tag ref) and step 1 should compare the file hash to the one in the PyPI JSON. Acceptance: the exact command text is run unchanged against the published 1.2.0 wheel and sdist (it needs network and `gh` 2.49 or newer; the repository's agents have neither, so the Senior Manager or the release owner runs it, or grants network for that one task) and passes, and a run against a wrong repository or a wrong tag fails; the generic result goes in `TEST_REPORT.md`. It is then run again on 1.3.0 as step 3 of the post-publish check, which costs nothing new. Test notes: the negative run is the mutation proof (wrong `--repo`, wrong tag). No code, no golden.

**T-274 (3).** (a) A registry entry that lacks the property its caller enforces today is refused when the registry loads, with a named error; a test builds the bad entry and the real registry still loads. (b) A denylist fuzz generates unregistered paths of the sensitive classes the SR-19 backstop patterns name and asserts every one is refused; it runs in `make check` in under 10 s and uses a fixed seed or names why a chance match cannot happen (RA-35). Mutants: remove the load-time check; delete one backstop pattern; both must fail a named test. Registry golden: Security regenerates if it moves, one commit.

**T-273 (3).** (a) In every case where tags are cut, a shown tag is a whole item of the original list or the list ends in the marker; a test over the cut cases (long list, over-length item, class-filtered item, text cut before it was read). (b) The identifier-like field is bound to its known form in the model; an off-form value is left out as identifiers are today, and a test shows it. (c) A test pins the tag work bound (the size the code will read), with a value one over. Mutants: widen the bound by one; show a shortened tag unmarked; drop the form check. This changes what is shown: a Security-relevant entry in the change notes under VERSIONING (minor). Before changing what is refused, grep the tests for the old behaviour and name both protocol flows (RA-32). Golden: output models, Security reads line by line.

**T-276 (2).** (a) A test pins the exactness of the taken-answer match on the axis where one mutant survives today; the survivor is killed. (b) Fixtures hold the full recorded answers (not shortened bodies); a replay test sends each recorded body through the client and the pre-check and asserts the same outcome; shortening one fixture body makes it fail. (c) The recorded 9.3 taken wording is in the leak word list, with a test that no refusal contains it. Tests and fixtures only.

**T-277 (3).** (a) The hostile corpus covers the output field it lost, and the regression class that passes today now fails (mutant named in the commit). (b) The older fuzz property no longer searches a short or random value in text with a random id (the T-266 pattern), and says why a chance match cannot happen; and a grep check over the test tree for random ids searched in text finds none unexplained (the RA-35 check, written into the story, not left to a reader). (c) The renewed guest check before a backup is tested in the most common set-up and with `wait`; the mutant "skip the renewed check" fails in each. Tests only. Run the changed fuzz file three times and read the rc line (RA-16, RA-25).

**T-275.1 (2).** A free-number answer of the wrong type (a success that is not the number) gives its own fixed refusal text and still fails closed, with no Proxmox text; a test with the live-shaped answer; a mutant that treats it as free fails. Comments and docstrings checked against `TEST_REPORT.md` and the change named in the commit. Security signs the refusal text. RA-32: grep the old behaviour first and name both protocol flows.

**T-281 (1).** Both clone tool descriptions say that `pool` is refused when no pool list is set; the clone surface golden(s) are regenerated by the Security Engineer and the diff is description lines only; a test fails if the sentence is removed. Check that no description exceeds the description length gate (SR-32 static descriptions).

**T-283 (2).** A script or test (name chosen at planning, not before: grep first) extracts each reference of the forms "SR-NN item N" and "SR-NN, item N" in `docs/` and `tests/` and checks that the section exists and has that numbered item (SR-35 has none; SR-41 item 7 does). Today it must pass with zero findings; a planted bad pointer in a temporary file makes it fail; it runs in `make check`. Mutants: resolve against the wrong section; skip the comma form. Satisfies the RA-38 check.

**T-282.1 (2), pending D8.** With `clone_tools` on, a setting among `allowed_vmids`, `allowed_pools`, `confirm_destructive` that came from the environment produces one start-up warning line naming the setting and saying that it replaces the file's value; no refusal, no value printed. Tests: each of the three triggers it; none when the same value comes from the file; none when `clone_tools` is off. Mutants: warn on a file-sourced value; miss one of the three. `TOOLS.md` and T-CLONE-1 sentence updated. No golden. Exits and existing configs are unchanged, so this is additive.

**T-275.2 (2).** The dead guard and the two constant-zero fields are removed, or kept with a comment that says why and a test that pins them (the equivalent mutants of QT-S6-07 disappear or are named equivalent). AC-07 ruling: the task list validates a row's fields only after the scope decision, as the other list handlers do, so a row outside scope cannot change what a caller in scope sees; this changes what is refused in one case, so Security signs, RA-32 grep first, and a hidden-row test with a malformed field shows the read still succeeds. If Security prefers to keep the order, the story documents it instead. Stale comments fixed.

**T-279 (1).** Each sentence about the cut length in `TOOLS.md`, SR-23 and `CHANGELOG.md` is checked against the code and the check is noted in the commit body.

**T-272 (1).** A test makes the audit write fail with a supplied tool name and asserts the stderr line does not contain it; the mutant that adds the name to the line fails the test. Test only.

### Stretch

| ID | Pts | Acceptance (one line) | Gate |
|----|-----|-----------------------|------|
| T-253 | 3 | `init` and `token import` have a check-only mode: every check runs, nothing is written, same exit codes and refusal text; a test shows the file system untouched (SR-44 to SR-48) | yes (CLI, secrets path); first in line because it is the one first-user value item left |
| T-271 | 1 | The `CloneHandle` description in the output golden uses plain wording; Security regenerates it in the same pass as T-281 | yes, golden |
| T-254 | 2 | A named mutant of the terminal check fails a test; proof in the commit body | no |
| T-268 | 1 | The `doctor` zone warning prints only when no refused `SDN.Use` finding exists | no |

## Release question: recommendation

**Cut 1.3.0 now from Sprint 6 content (main at a7c404b plus the version and date commit only), and release Sprint 7 work later.** Sprint 7 work goes to 1.4.0 if T-273 lands (it changes which tags are shown, a minor change under VERSIONING.md and a "Security-relevant" entry); if T-273 slips, the rest is a 1.3.1 patch. T-282.1 adds a start-up line and T-281 and T-275.1 change text; none of those alone needs a minor.

Reason, one: the Sprint 6 content has been through a five-reviewer pass and a gate (PASS WITH CONDITIONS, no High, every Medium closed or owner-decided), and every Track B row is a Low or Info follow-up that the gate said does not block the tag. Waiting for Sprint 7 would make the next release carry that reviewed change set plus new, thinly reviewed code (no leads this sprint), and the gate verdict would no longer be about the tip. Two more points support it: T-280 and the post-publish check can only be done on a fresh publish, and a separate release keeps each set of change notes small enough to read (VERSIONING asks the notes to say what was cut or hidden for each output change). The cost is one more pass of the release checklist (A1 to A3), about one gate run and a PR.

What this needs before the tag: A1 to A3 and the D8 answer. If D8 is "close in code now", it does not go into 1.3.0: it would refuse set-ups that run on 1.2.0 and the release notes would carry a major-change rule (see D8); the owner should say "keep, with the warning" or "close in a later major" to keep 1.3.0 unblocked. Version, date, tag and publish stay with the Senior Manager and the owner.

## D8 / T-282: close the environment-settable bounds in code, or keep them documented

In plain words: with `clone_tools` on, the clone tools rely on three bounds, `allowed_vmids`, `allowed_pools` and `confirm_destructive`. A value for any of them in the server's environment replaces the file's value (environment wins). `allowed_storages` is already refused from the environment while `clone_tools` is on; these three are not. The owner decided on 2026-12-16 to document this; D8 asks whether to close it in code.

Options:
1. **Keep documented (status quo).** Nothing breaks for a 1.2.0 user. The remainder stays as T-CLONE-1 states it; an operator who does not accept it does not enable `clone_tools`.
2. **Keep documented and warn (T-282.1, 2 points).** Same as 1, plus one start-up line when any of the three comes from the environment while `clone_tools` is on. Nothing breaks; a 1.2.0 user who set one this way sees one new stderr line. Additive, so a minor-safe change.
3. **Refuse at start-up (T-282.2, 3 points; same pattern as `allowed_storages`).** A 1.2.0 user who has `clone_tools = true` in the file and any of the three in the environment (for example `PROXMOX_MCP_CONFIRM_DESTRUCTIVE=client` in the client's config block) gets a refused start and must move the value into the file. `clone_tools` is file-only, so every clone user already has a file; the break is a one-line move, but it is a break: the docs say today that these settings are allowed, so this is not "refusing what the documentation already refused" (VERSIONING), and by that file's own rule a changed meaning is a major change. It would need a major release, or a named exception granted by the owner as 1.2.0 had for backups.

**Recommendation: option 2 now, option 3 only through the deprecation rule.** VERSIONING.md already provides the path: warn in a minor release (1.3.0 or 1.4.0), keep working for at least one minor, refuse in the next major. This closes the gap for anyone who reads their start-up output, breaks nobody, and leaves the owner's 2026-12-16 decision ("document the rest") intact. If the owner would rather close it outright, the story is T-282.2 and the cost is the release number, not the code. It is the owner's decision.

## Decisions the repository owner must make (one go)

1. **Release plan.** May the team prepare 1.3.0 now from Sprint 6 content (a7c404b plus the version and date commit), with Sprint 7 work in a later release? Recommendation: yes. Merge, tag and publish stay the owner's.
2. **D8 (T-282).** Keep documented, keep and warn, or refuse at start-up? Recommendation: keep and warn (option 2); refuse only in a major release after the warning has shipped.
3. **If the answer to 2 is "refuse": which release rule?** Hold it for a major (2.0.0), or grant a named exception like 1.2.0's, accepting that a 1.2.0 setup with those settings in the environment stops starting until the value is moved to the file.

Not for the owner (team level): AC-04 confirmation (Senior Manager and the Security Lead, A2); the 1.3.1 or 1.4.0 number for Sprint 7 work (Senior Manager, after T-273); who runs the network check of T-280 (Senior Manager). T-278 is left out as asked.

## Deferred or declined, with reasons

- **T-278** (repeatable live test, QT-S6-09): left out. It needs a lab window the owner declined; the Known-limits line stands in. Reopen only on an owner approval.
- **T-282.2** (refuse at start-up): held for D8 and for a major release; not scheduled.
- **T-258.2** (per-node backup lock): decline. Proxmox's own node lock is the real control; no queueing problem reported. Stays Info.
- **T-263.1(a)** (a `pattern` keyword on network models): decline, as in Sprint 6 (weaker than the parser). Security to confirm at planning.
- **T-263.2** (host CD-ROM and bind-mount lines): leave as documented; they fail closed.
- **T-253, T-254, T-268, T-271**: stretch only. T-253 has the most user value but is a Security-gated secrets path and was not reached in Sprint 6 either.
- **Accepted items** (QT-S6-10, QT-S6-11, QS6-LIVE-5 to 7, HD-19) need no story. Restore, owner-only repository settings, branch housekeeping, HA rows, pinning, HA read tools: not this sprint.
- Dispositions needed from the Security Engineer at planning: confirm that T-275.1's refusal text is not in a surface golden, and decide whether T-274's property is a registry golden field.

## IDs (RA-28)

`T-283` (the reference check) and the splits `T-275.1`, `T-275.2`, `T-282.1`, `T-282.2` were searched for in the backlog, the sprint records and the repository docs and are unused. T-273 to T-282 are existing rows. The backlog rows for T-283 and the splits go in with the T-280 rewrite (record correction 5).

## Waves (proposal; the Manager and PM own the build order)

- Wave 0, day one: A1 to A3 for 1.3.0 on its own branch from a7c404b (no Sprint 7 code), A5 record corrections, A6. The release does not wait for Wave 1.
- Wave 1: T-274, T-273, T-281 (the golden movers) start first so the Security Engineer's queue is ordered: T-281 diff (smallest, certain), T-274, T-273. T-276, T-277, T-272, T-283 in parallel (tests and scripts, no goldens).
- Wave 2: T-275.1, T-275.2, T-282.1 (after D8), T-279, T-280 on 1.3.0's publish.
- Stretch only after Wave 2 and unused reserve.

## Risks
- Security Engineer is the narrow pipe: three golden moves plus two refusal-text sign-offs (T-275.1, T-275.2). If it backs up, T-275.2 and T-282.1 slip first; they carry no user risk.
- No Quality and Security leads: Sprint 6 found 59 findings with five reviewers, so expect that fewer findings found this sprint is not fewer findings present. Apply RA-34 (a second reader other than the author, merged the same day, "closed" only after the original reproduction fails on the tip) to every test commit. The Senior Manager should decide whether the 1.4.0 candidate gets an independent review before its tag; 1.3.0 already had one.
- T-273 is the only story that changes shown output; keep it small and separate so it can slip without moving the rest.
- The 1.3.0 gate (A3) runs on the exact commit after the version bump; one run only, foreground, rc read (brief).
- Runtime: the last gate took 223 s at 4 workers (soft budget 180 s, D-31); T-274's fuzz and T-283's check must each stay under 10 s.
- RA-34 to RA-39 are working rules, checked at the review: RA-34, RA-36, RA-39 by process; RA-35 in T-277; RA-37 ruled above; RA-38 in T-283.
