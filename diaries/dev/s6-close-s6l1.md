# Priya, Developer: closing S6L-1 (2026-12-16)

Branch `s6-close-s6l1`, cut from `sprint-6`. Four commits, nothing pushed (the integrator pushes).

## What I did

- Read the gate record, the Security ruling and the lead review first, then the private detail
  of S6L-1. The one set-up an argument check closes is the `pool` argument when no pool list
  is set: it was checked against nothing. It is now refused in the clone pre-check, before any
  request, with the same code and text as every other unusable number.
- Wrote the tests first and watched 14 of them fail on the old tree. Then the one-condition fix.
  Existing tests that sent a pool under a guest list alone now use a small helper that adds the
  pool list too.
- Took the critic's set-up test file by cherry-pick (kept its author's commit), changed its
  one flow that the new rule turns into a refusal, and added flows (both lists, node list) and
  three tests over every flow: failed read or wrong answer sends no clone, one code and one text
  for every refused number, and the order with a person's question.
- Ran 20 mutants by hand-written script (bytecode cleared, source restored with a later mtime).
  All killed except one that cannot exist: a skip that depends on the confirmation mode, because
  the read is in the handler and the mode lives in policy. I said so in the test and the commit.
- Docs: one sentence on `pool`, one paragraph on what the read lets a holder of the switch
  learn and two facts about its bounds, one change-notes line.
- Foreground gate on the tip before the docs commit: `make check PYTEST_WORKERS=4`, rc=0,
  15867 passed, 66 skipped. Docs commit came after; it touches two markdown files only.

## What I did not do, and why

- AC-04 (lists and the confirmation mode settable from the environment): not closed. Refusing
  them from the environment while the switch is on breaks any 1.2.0 operator who sets them
  there, and `confirm_destructive = client` from the environment is plausible in real use. That
  is a Security and Senior Manager call. It is stated in the tools reference instead.
- AC-05: documented, not closed (no number range under a pool list alone; the class of
  refusals of the clone request itself is open-ended).
- S6L-5 (registry property): would move a golden; not mine to move.
- S6L-7 (broken answer reported as an allowlist refusal): it changes a code the task wants
  identical; a ticket, ruled not a blocker.
- S6L-6 and QS6-LIVE-1: already closed on the test double; the real-intermediary part is the
  Known limits line (Docs/QSec).
- Not measured: the order of Proxmox's own refusals on a real node. The equal-answer tests rest
  on the fake's order.
- The RELEASING.md open item for S6L-1 is not edited: the owner's decision is the Senior
  Manager's to record.

## Notes to self

The existing tests used `pool="dev"` under a guest list in eight places, which told me how much
the old behaviour was taken for granted. Check the tool description golden before touching any
description text: it carries "pool is required when pools are restricted", which is still true,
so I left it alone and no golden moved.
