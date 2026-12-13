# dev-m6b diary

## 2026-12-13: T-207 live fixes F3 to F6

Done: branch m6-T-207-live-fixes, one commit per item. Stop-task takes qmpause, not qmsuspend.
pve_list_tasks lists running tasks. Metrics over the cap are thinned evenly. Six tool
descriptions reworded as ruled. Registry and surface goldens regenerated, unsigned. make check green.
Next: Security review and golden sign-off; writer covers the docs (F7); live re-check (F8).
Blockers: none.
Learned: a ruled behaviour change can flip old test expectations (rows with no end time).
A process listing shows other agents' commands, so check my own run by its process id only.
