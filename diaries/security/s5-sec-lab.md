# s5-sec-lab diary (Security lead, Sprint 5, lab rulings)

Generic wording only.

## 2026-12-15
- Read the lab diary, both signed sketches and the private lab detail. Wrote the single ruling document
  `proxmox-mcp/scrum/sprint-05/security-rulings-lab.md` (network permission for clone, stop-task, backup and clone
  rules, verified conditions, acceptance tests and golden order, HA rows, user items).
- Points worth remembering: Proxmox lets the token send list, all and pool backup forms and prune when the retention
  switch is omitted, so registry pins are the real control; a container clone onto a filling storage can be reported
  successful with a broken copy, so a read-back tripwire is required; the clone task ID is the source VMID.
- One lab result is unexplained (a running-task read on PVE 9.3 returned no list); designed around, re-check offered in the
  next lab window.
