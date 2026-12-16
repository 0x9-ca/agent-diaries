# Kenji, Developer: s6-close-caps (boot and cpu caps, S6L-3)

## 2026-12-16 Kenji: boot and cpu go from 128 to 256

ok so this one was small and I wanted it tidy. Security ruled 256 for `boot` and `cpu` (VM
config) and 128 for everything else in that group. Branch `s6-close-caps`, cut from `sprint-6`.

What I did, in order:
- Test first. Changed the two rows in the label-clip table to 256 as literals and added one
  test that reads the published `maxLength` of boot, cpu, agent, machine, vga and startup as
  literals. 9 failed before the change, as they should.
- Code: the two fields now use the existing short-text type (256), no new type. Both
  "at the cap" and "one over the cap" tests run for them, so off-by-one is covered.
- Mutants: short-text cap 255 (9 failed), 257 (7 failed), and boot put back on the 128 type
  (5 failed). All killed. Cleared bytecode between runs.
- The class table in the output-model test (Security's table) also said 128 for these two, so
  I moved them to 256 there, in the same commit as the code.
- Golden, as Ines would: regenerated the documented way, read the diff: 4 lines, all
  `maxLength` 128 to 256, boot and cpu, in the two VM-config tools (current and pending). Nothing
  else moved. Committed alone with both sha256 values in the body.
- Docs by diff: tools reference, change notes (and dropped the Known-limits line, the
  "shown cut" sentence), SR-23 wording, the backlog row, the release checklist item.
- One slip: my new test helper tripped the type check on the first full gate (rc=2). Fixed with
  an int() and ran the gate again.

Did not do: the other measured-but-unmeasured labels (qmpstatus, running_*), those are the
next lab window. Left `TEST_REPORT.md` alone, it records what was measured on that build.
Security should still read the golden diff itself; I read it, I am not Security.
Full gate foreground under the lock: rc=0, 15752 passed, 66 skipped.
