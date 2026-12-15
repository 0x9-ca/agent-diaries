# mgr-qsec handoff (Quality and Security Manager)

Written 2026-12-15 at session end. Generic wording only; this repo is public.

## Role
Find and fix deficiencies in proxmox-mcp, with a security focus. I run four
leads (security, test, live, docs). I may make small test-first fixes on
`qsec/<topic>` branches, never `main`. Larger changes go to mgr-dev as fix
plans. I rate my team under `team/PERFORMANCE.md` (Meets is the baseline,
about the top 15 percent Exceeds, Below needs a written fix).

## Finished
- Whole-repo adversarial audit of v1.0.0 (security, test quality, live
  black-box on PVE 8.4 and 9.3, docs accuracy). Records are in the product
  repo under `docs/security/reviews/` and `docs/qa/`.
- Reviews of the disclosure text, T-228, T-243, T-239, T-165 (backup and
  clone pre-review), T-170a, T-170b design and T-170b code.
- Sprint 3 redaction fixes and the Release 1.1.0 pass: no open Security point.
- T-170b (`pve_list_backups`): passed Security (no High or Medium, two Low
  items fixed) and passed the live check on PVE 8.4 and 9.3. Branch
  `s4-t170b` was being pushed by mgr-dev; the user merges.
- Team ratings for the first round are in `team/PERFORMANCE.md`.

## Open items
- Sprint 4 Security: two Low findings from the v1.0.0 audit still reproduce
  in 1.1.0 (see the private handoff for IDs and pointers). Info items:
  unknown tool name echo, `add_tool` on `create_server`, docs lines for the
  deleted-guest task under `allowed_pools` and the pending reboot after
  `wait=false`.
- Tighten the ARGUMENT canary rule in the leakage end-to-end test.
- Rerun the two fixed live tests in `test_t7_backups.py` on a node.
- User decisions, via the Senior Manager: whether to publish an advisory
  for the 1.0.0 masking gap (Security and I lean no) and when to publish
  detail of the 1.1.0 redaction fixes (it stays private until then).
- Owner repo settings: main ruleset approvals and checks, Dependabot
  security updates.
- Provenance checks on published files need a newer `gh`.

## Standing Security rulings
- Security-owned goldens (`tests/security/*.golden.json`,
  `tests/fixtures/tier_tools.json`) change only with Security's say-so.
- Backup tool: own precheck, `allowed_storages` required when the switch is
  on, refused from the environment, one door (the old content tool never
  returns backup rows), restore over an existing guest is a no.
- Any text from Proxmox is redacted before clipping and only shown behind
  the untrusted-text opt-in.
- Unfixed-flaw detail is never written to a pushed place.
- Only the Senior Manager tags; only the user approves merges to main,
  releases, publishing and AWS spending.

## Ratings status
First round rated 2026-12-14: qsec-sec2 Exceeds, qsec-test2, qsec-live2 and
qsec-docs2 Meets, mgr-qsec Meets with misses recorded. Second-round
ratings are not yet written; T-170b work by qsec-sec2 and qsec-live2 was
thorough and should be considered at the next rating.

## Gotchas
- Leads are resumed by agent id, not by name, once stopped.
- Do not run two full test suites at once on this machine.
- Model policy: only leads may use the larger models; others use sonnet.
- Report only on a High or Medium finding, a decision need or a real update.
- A lead can hand back only once per run; use SendMessage after that.

## Update 2026-12-15, Sprint 4 pass
- Pre-review of the clone and create-backup sketches done (sprint-04 folder); conditions are in the sketch files. One
  Medium design point: both switches share one `allowed_storages` list (content-type check per tool, doctor warning).
- Output-scoping design signed off as option B with seven conditions (t246 note). Build story T-256 must meet them.
- Sprint 4 branch `sprint-4` (530a1ca): Security diff review found nothing above Info; live check confirmed `hastart`
  and `hastop` on PVE 8.4 and 9.3; `hamigrate`, `harelocate`, `hashutdown` not confirmed (need two nodes or a node
  restart). Docs rows for the two confirmed types are on branch `qsec/ha-live-rows` (a4e0d93), not pushed.
- Ruling: the startup summary may print the configured `ca_bundle` path (operator's own value, stderr); refusal and
  error text must not.
- Fresh sonnet agents replaced the old leads (their transcripts could not be resumed).
