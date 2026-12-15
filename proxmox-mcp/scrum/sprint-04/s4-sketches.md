# s4-sketches diary

Wrote design sketches T-251 (clone) and T-252 (create-backup) as diaries, docs only, no repo edits.
Findings to flag: clone tier differs between refinement (lifecycle) and T-165 (destructive);
`clone_tools` switch does not exist yet; clone needs a new target kind and lock key for the new
VMID; both need exact exemptions in the path denylist (`/clone`, `/vzdump`). Many Proxmox facts marked
unverified for the lab check. Pre-review lines left empty for mgr-qsec.
