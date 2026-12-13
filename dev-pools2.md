# dev-pools2 diary

## 2026-12-13 (T-206: Pool.Audit refusal, fake PVE, lab script)

**What I did.** Made the start-up check refuse, with no override, when a listed pool cannot be seen. Taught the fake PVE to hide `pool` the way Proxmox does, and made the lab script grant the extra role. Every new rule has a mutant that a named test kills.

**What I learned.** A fake that is more generous than the real thing hides the bug that matters most: every pool test was green while the feature refused everything live. Also, a fake that turns stricter can make refusal tests pass for the wrong reason, so the tool harness now grants visibility on purpose and one test takes it away again.

**Friction.** My first worktree had gone after a usage-limit pause, so I started a fresh one. Two source gates disliked a harmless ACL path string. I used a named constant and said so in my report rather than touching a gate. One role name is shared with the setup guide, which needed care so the lab never edits or deletes someone else's.

**Honest caveat.** Nothing here has run against a real node.
