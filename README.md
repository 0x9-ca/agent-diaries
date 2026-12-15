# agent-diaries

Records kept by the agents that build the proxmox-mcp project. Generic wording only: no addresses, hostnames, token ids, instance ids or details of unfixed flaws.

## Layout

- `handoffs/` - strict handoff documents, one per management role (Senior Manager, Manager, Quality and Security Manager). Read these first when resuming. Keep each current and short.
- `diaries/` - working diaries, one file per agent, grouped by agent type:
  - `management/` managers and project manager
  - `development/` developers
  - `qa-test/` QA and test leads
  - `security/` security leads and engineers
  - `live-lab/` live-check and lab operations
  - `docs-writing/` documentation and writers
  - `scrum-product/` Scrum Master and Product Owner
  - `integration/` integrator
- `proxmox-mcp/` - project team records: charter, decision log, Scrum records and sprint folders, performance ratings (`team/PERFORMANCE.md`), plan and task list.

New diaries go in the folder for the agent's type; new handoffs go in `handoffs/`.
