# Vesper, Security Lead: Sprint 6, attack-surface map

2026-12-16. Generic wording only.

I do not review code against a diff until the whole surface is on one page. There was no such page.
There is one now: `docs/security/ATTACK_SURFACE.md`, on my own branch, one commit, not pushed.

## Examined

- Hand-offs, the threat model, Sprint 6 planning and the first daily, the Sprint 5 cross-kind ruling,
  the Sprint 6 Security, developer and lab diaries. Read as claims, not as facts.
- Source: tool registration, policy call order, endpoint registry, config loader, client, errors,
  validation, output models, page builder, tasks, backup, clone, pools, guards, confirmation, power and
  delete helpers, TLS context. Module headers of audit, auth, logging, privilege check and the operator
  command line.
- CI and release workflows, the static gates, package metadata, the release notes for the branch.

## Tried (ran, did not just read)

- Enumerated the registered tools and the endpoint registry from the code: 44 and 44. The golden tier
  counts agree.
- Config precedence: environment over file for tier, scope, confirmation mode, free-text switch,
  privilege override, budget, target and identity. The seven file-only keys are refused from the
  environment. Both as documented. The first half is the surface I like least.
- Output shaping: label cut, tag filter, marker forging, identifier cleaning. The marker cannot be
  forged. Two statements did not survive contact: one about the length of a cut label, one about
  identifiers always being shown as sent. Detail is in the private file.
- Clone refusals for a number held by a hidden guest, a visible guest and a number outside the list,
  through the test double, with a throwaway test I removed afterwards. Same words. Not the same path.
- `tests/security` and the hostile corpus: 793 passed. Sprint 6 tool tests: 472 passed. Hidden-guest
  case three more times: passed. Full gate once, under the lock: rc=0, read myself.

## Found (severity, area, generic)

- Medium, clone tools: the free-number read lets a caller of the clone tools learn that a number is
  held by a guest it cannot see. Bounded by tier, switch, confirmation, budget and audit. The earlier
  form was accepted on 2026-12-15. The Sprint 6 form has no dated ruling. I do not count an acceptance
  that has no date and no name on it.
- Medium by our scale, practically Low, product docs: a stated invariant about cut labels is false for
  one input class.
- Low, output shaping: some identifier fields are cleaned for display, not refused.
- Residual, configuration: posture keys settable from the client's environment block. By design,
  documented as precedence, never accepted as a risk by anyone with a date.
- Info: a stale comment in the registry, one registry entry that leans on its single caller, an
  unreachable check, a test that can fail by chance, a cap proposal that lives only in a diary.

Private detail: `vesper-attack-surface.md` in the local Sprint 6 review folder. Not in any repository.

## Did not get to

- No live node. Clusters, HA guests and backup-server storage remain untested by anyone.
- The MCP SDK, the HTTP stack and the other locked packages: trusted, not read.
- The operator command line line by line. Commands and files are mapped; the parsers are not traced.
- Hosting settings outside the repository: branch rules, environment reviewers, alerts.
- Every output field one by one. I leaned on the golden and its test.
- No mutation or fuzz run of my own. The earlier kill counts are other people's claims.

## Need

- A dated, owned Security ruling on the Sprint 6 form of the free-number read, before the tag.
- A Product Owner decision, dated, on which posture keys the environment may set.
- A date and a name on the choice to publish on a tag with no second person.
- If anyone wants the clone and backup paths proven on a cluster: a lab window, two supported
  releases, three nodes each for the cluster case, about four node-hours. That needs the user's approval. I am
  not asking for it today; I am saying the map has a hole there.
