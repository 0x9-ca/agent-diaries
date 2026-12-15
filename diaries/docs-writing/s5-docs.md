# Diary: s5-docs (T-265, docs and release notes for 1.2.0)
- Branch s5-docs from origin/sprint-5 (9c97b44). Docs only; no code, tests, goldens, pyproject or tag.
- CHANGELOG: the file has no standing Unreleased section after a release (1.1.0 left none), and
  RELEASING.md wants `## X.Y.Z (YYYY-MM-DD)` with Security-relevant, Upgrade steps and Tested on, so the
  Unreleased text became one `## 1.2.0 (2026-12-15)` section in that form (not the `1.2.0 - date` form
  of the brief). Golden list checked by diffing the goldens against the 1.1.0 release commit:
  registry +3 entries, tier_tools +3 groups, pool_treatment +4 rows, output_models (new models and
  maxLength changes, T-263 changes no schema), three surface goldens (description only), three new
  surface goldens. pve_list_backups is new in 1.2.0 (1.1.0 had no backup tool), so "was 256" for its
  volume ID was dropped.
- Checked by running: `chmod go-w` fixes the ca_bundle refusal (server exit 5, doctor D-09 fail to OK);
  a world-writable parent such as /tmp keeps it refused, so the note says so. Offline doctor, --help,
  check_release_version, depsdoc, traceability, grep gates all pass.
- TOOLS.md HA rows per the Security ruling section 6 (no "never"); added the command-line
  migrate and relocate note. hamigrate row now confirmed.
- README: one table of the switches and roles, links to PROXMOX_SETUP 13 and 14. CONFIGURATION
  `allowed_storages` row said mandatory only with backup_tools; code requires it for clone_tools too.
- TEST_REPORT: new Sprint 5 lab section (generic); header said clusters and HA untested, now says the
  tools are untested there and the HA task types were observed.
- Not verified: pveum role and acl commands of PROXMOX_SETUP 13 and 14 (no Proxmox host), the
  built tools against a live node (the wave 3 live check is still open), `doctor --online`.
- Long lines: wrapped the two TOOLS.md lines in the disk and network section; CHANGELOG line 69
  is gone with the rewrite. Two older over-100 lines in the 1.1.0 section left as history.
