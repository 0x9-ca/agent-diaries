# PO roadmap update for docs/PRODUCT_BACKLOG.md (2026-12-14, user decisions D3, D4, D5 all yes)

Apply to the public roadmap on release-1.0.0. Public wording only; no sprint mechanics.

## Replace the list-backups row (Sprint 3, rank 8) with

| T-170 | `pve_list_backups`: needs an optional, more privileged role. Proxmox lists a backup volume only to a caller with `Datastore.AllocateSpace` on the storage and `VM.Backup` on the guest, which the standard roles never hold (SR-35). Starts only after the Security pre-review of the backup tools (T-165) passes, and then only under that optional role. | on hold until T-165 passes |

## Release table
- 1.1.0: T-166 closed as a documented limit (cause and exact privileges recorded); `pve_list_backups` under the optional role once T-165 passes; first backup-role groundwork if the pre-review allows.
- Next release after that: `pve_clone_vm`, `pve_clone_container`, `pve_create_backup` under the same optional role (decision D3: yes, after the pre-review).
- Restore: still a separate later decision, destructive tier.
- Transport trust (pinning, HA reads, PVE 8 and cluster verification): after the clone and backup release.

## Coverage table, rank 1 (list backups)
"Medium risk: needs the optional privileged role (`Datastore.AllocateSpace`, `VM.Backup`); accepted after the Security pre-review."

## Acceptance criteria text
- T-166: cause recorded with the exact privileges; the strict xfail is replaced by a written limit.
- T-170: ships only under the optional role; the standard read, lifecycle and destructive roles gain no new privilege; `privcheck` accepts the backup privileges only for tokens configured with that role; docs say what the role grants and what storage exposure it adds.
- T-165 (pre-review) answers: which privileges the role holds, whether `allowed_storages` is mandatory, the restore tier, and what changes in SR-35 and SR-37.

## Decisions record
D3 yes (optional role, clone and backup only, after T-165; restore separate). D4 contribution policy as recommended. D5 support and versioning as recommended: SemVer, latest release only, PVE 8.4 and 9.x, a new required privilege is never a patch release.

## Add to the public roadmap: Sprint 4 candidate, Low (docs only)

| T-241 | Document two tool behaviours in `TOOLS.md`. (1) With `wait=false`, `ok` means only that Proxmox accepted the request; it is not the result of the task, which the caller reads with `pve_wait_for_task` or the task tools. (2) `pve_reboot_vm` on a guest with no OS agent: Proxmox can leave a reboot pending that restarts the VM after a later stop, and on PVE 9 a snapshot taken in that state fails as a task while the tool answer says `ok` with the error exit status shown. Same behaviour in 1.0.0. | Low | docs only |

Acceptance: both statements appear in `TOOLS.md` in generic wording (no lab details), each checked against the code and a run on PVE 9; no code change, no Security re-check, no 1.0.x patch.
