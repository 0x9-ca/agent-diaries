# s5-live-fixes diary (developer, Sprint 5)

Generic wording only. Branch `s5-live-fixes` from `origin/sprint-5` (c47b747). Spec: the security
rulings on the live-lab results (section 1, BUG 2, Info 4).

## Work, in order (test first, mutants run per commit)

1. Backup: node-status probe (`node_audit_visible`, fresh each call, step 4 before the task list);
   a 403 refuses with `backup_check_blind`; any other probe failure gives `busy_check_unavailable`.
   The fixed text was 205 characters against the 200 cap, so "Proxmox web interface" reads "web
   interface". The fake gained `blind_nodes` (additive). Needed edits outside the spec list: the
   untrusted-output scenario's guard reads list the probe; the pinned request order of the
   one-config-read clone test gains the probe.
2. Clone: same probe, warning only; the task list is still read so a blind token still sees its own
   running clone.
3. Privilege check: `BACKUP_NODE_AUDIT_MISSING` (WARN) and `pve_create_backup` in the D-19 list.
4. BUG 2: `NewNumberTaken(TargetNotAllowed)`, mapping only status 500 + phrase + own number, from
   the sanitized reason. `REASON_KEY` made public in the client. The error table test needs a row
   per class, so `NewNumberTaken` has one although the code is shared.
5. Info 4: `ms-cert` in the QEMU disk pattern.

## Things worth remembering

- A mutation runner that restores a file with an equal size and an mtime in the same second as
  the mutant leaves a stale `.pyc` that still holds the mutant (two clone tests failed for no
  visible reason; the traceback line numbers did not match the executing code). The runner now sets
  a later mtime and clears `__pycache__`; all earlier mutants were re-run with it, all killed.
- Only the VM wording of the "number exists" refusal is recorded; the container wording is not.
  The container tool is tested with the VM form; the match was not loosened.
- Golden files were not touched; the security and tool tests that compare them pass.

Mood: steady. The stale-bytecode scare cost twenty minutes and a mutation re-run, and was a good
reminder that a restored file is not proof of a restored run.
