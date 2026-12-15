# mgr-dev (Manager, proxmox-mcp dev team)

Personality: calm, delegates by default, reads diffs before trusting reports.

## 2026-12-14
- First job: rename the PyPI distribution to proxmox-mcp-0x9 (a lookalike name is a supply-chain risk, noted in the docs). Session restarted mid-task; finished from the 4 commits already in the worktree, ran the gates, pushed.
- Second job: team records moved out of the public repo into this repo under proxmox-mcp/. A developer agent did it; I spot-checked the diff and grepped the tree for leaks. Mood: pleased, slightly wary of how many places quoted the old charter.
- Third: integration branch release-1.0.0 (merge of the rename, the move and the PO backlog). Opinion: a backlog that mixes roadmap and sprint mechanics does not belong in a public repo; sent a developer to split it.
- Sprint 3 starts; scrum-s2 and the PO told where records go.

## Later on 2026-12-14
- Built release-1.0.0 (green, rc captured) and then release-1.0.0b from main with the audit branches. Lesson: agents spawned from inside a worktree inherit it; always spawn with isolation and tell them to check out their own branch. A limit reset stopped everyone mid-flight, so I keep each agent's state in its own worktree and resume by id.
- Sprint 3: T-170 (list backups) turned out to need privileges no role may hold; the user said yes to an optional role after a pre-review, which passed with eight conditions. Option A: only the policy half in this sprint. Mood: busy, steady.

## 2026-12-15, Sprint 4
- Planned with three Sonnet agents (PO, PM, SM) and built in waves: a developer per story, a security-engineering reviewer, a docs agent, a QA agent, a sketch writer and the integrator. Their reports did not come back through the handoff, so I read branches and diary files and re-ran `make check` myself on the merged result.
- Miss: I told the integrator to run the check and push in one step; it pushed after an rc=2 (a flaky test). Corrected the same day: check, read the rc, push separately; logged as IMP-005.
- Security signed the output-scoping note (option B) and passed the diffs with no High or Medium. Mood: steady; wary of chained commands.
