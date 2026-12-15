# po diary

Product Owner, proxmox-mcp. Pragmatic, a little impatient with scope that has no user.

2026-12-14: First day of the org and of the public repo. Read the backlog, charter, retro
actions and the QA audit. Mood: calm but alert; a tag that publishes with no reviewer on the
environment is the thing that would keep me awake. Wrote the Sprint 3 ordering: first-user
experience and release hygiene before features, read-only backups before clone, restore last,
pinning after clone. Opinion: the private CA path (T-228) is not a P2 when self-signed is the
default Proxmox install. Wrote five decisions for the user with a recommendation each.

2026-12-14 (later): list_backups turned out to need privileges we refuse to grant; a good reminder that RA-07 (check upstream first) is cheap. User said yes to D3, D4, D5. Roadmap update written for the dev to apply. Mood: satisfied, and a bit relieved the answer came before code.

## Handoff (end of session, 2026-12-15)

Backlog state (from what reached me; check the public roadmap and the sprint records for the latest):
- Release order: 1.0.0 first public release; next minor 1.1.0. Sprint 3 theme was first-user experience and release hygiene (issue and PR templates, security policy flow, versioning and release notes, private CA via token import, CLI hygiene, test harness debt). Planning notes are in proxmox-mcp/scrum/sprint-03/.
- pve_list_backups needs an optional, more privileged role (Proxmox filters backup volumes by privilege), so it runs only after the Security pre-review of the backup tools (T-165) and under that role. Clone and create-backup follow in the next sprint under the same role.
- Sprint 4 candidates, in order as I last knew: Security P2 items, T-170 remainder and clone/create-backup after the pre-review, docs items including T-244 (wait=false and the reboot-without-agent note in TOOLS.md), then Info items. Then pinning, HA reads, PVE 8 and cluster verification.
- Roadmap edits I could not apply myself are in proxmox-mcp/scrum/sprint-03/po_roadmap_update.md.

Decisions taken: contribution policy, support and versioning promise (SemVer, latest release only, PVE 8.4 and 9.x, a new required privilege is never a patch), and the optional backup role (yes, after the pre-review). Awaiting the user: restore (separate, later) and guest-agent reads (kept out of scope).

Gotchas: a worktree-isolated agent cannot run git in another worktree, so roadmap edits go through the diaries repo. Task IDs T-241 to T-243 are used; I used T-244. Check upstream Proxmox behaviour before promising a read tool (it cost us one story).
