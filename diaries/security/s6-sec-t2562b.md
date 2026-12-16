# s6-sec-t2562b diary (Security Engineer, Ines, Sprint 6, T-256.2b and T-256.1 review)

Generic wording only.

## 2026-12-15 (Sprint 6)

- Read: the manager hand-off, the clip design note (my own, section 8 conditions and section 7 golden tables), the
  T-246 design note and its seven conditions, the two developer commits (one for 2b, one for T-256.1) and their
  bodies, the source diff (`output.py`, the page builder, the list tools), the new tests and the TOOLS.md diff.
- Branch: `s6-t2562b-sec`, cut from the developer branch tip. Two golden commits on top, 2b first, then T-256.1.
- Golden pass 1 (2b): regenerated at the 2b source commit. Structural diff of old and new JSON: no key, type,
  `required` or line-count difference; 109 leaf changes, all `maxLength` or `maxItems`, counted by property and
  equal to the table row by row (names 7, host names 2, tag counts 9, tag items 9, NIC name 2, bridge 4, lock 8,
  status 5, qmpstatus 1, running machine and qemu 2, tokens 18, formats 16, digest 4, task user 19, content, format
  and time 3). No identifier field is in the diff.
- Golden pass 2 (T-256.1): regenerated at the final source commit. Diff against pass 1: no leaf change; ten
  properties added, one per list output, each the same five-line block; 50 added, 0 removed; `required` and the
  `$defs` unchanged. Two sha256 values recorded in the commit bodies. All other goldens and fixtures byte-equal to
  the baseline.
- Mutants: re-ran 36 by hand with a runner (bytecode cleared before and after each run, file restored with a later
  mtime). All named mutants killed except the points below. The schema-level ones (cap widened, narrowed, new
  field with no row, extra property) were also run with the golden test deselected: the literal tables in the
  test file catch them without the golden, as the note requires.
- Gaps found:
  1. Condition 14 names a count-before-scope mutant in the cluster resources storage branch. I wrote it (count
     out-of-scope over-cap rows into the left-out count in that branch): it survives the shipped tests, because no
     differential covers `pve_list_cluster_resources` with `type` storage (node list or storage list) or `type`
     vm. The real code does not leak: a throwaway differential I wrote for both cases passes on the real code and
     kills that mutant. Test gap, not a defect. Follow-up for the developer or QA.
  2. Snapshots have no row-level allowlist (the guest is scoped by the call), so that variant of the mutant has
     nothing to move; noted so nobody looks for it.
  3. Identifier caps in the schema table are ceilings, so narrowing one (task id to 32) is killed by the
     41-character task test, not by the schema table. Matches the note (M4a). Fine.
  4. The approved-type mutant dies at import (the framework refuses an unapproved validator), earlier than the
     named test. Stronger, not weaker.
- Checked by hand: tag filter on forged and odd input (marker text, zero-width inside the marker, full-width,
  tab, newline, NUL, 16, 17, 10 000 tags, 1 MB, separator runs): the list ends in exactly one marker item
  whenever anything was left out, and no input makes a marker item appear without a real omission. A label that
  itself ends in the marker looks clipped; accepted in the note (no decision reads a label).
- Checked in code: no decision reads a label (task user, names, tags are output only; the stop-task user check
  uses the user parsed from the validated task ID). `dropped` counts only after the scope decision, from the
  shared page builder; the task list passes its pre-count after the allowlist; the storage content list counts
  after the pool filter.
- Full gate at the final commit: make check, rc=0, read myself.
- Worried about: the cluster resources storage differential gap above; the docs still need T-270 (SR-23,
  TRACEABILITY, CHANGELOG).
- Need from others: a developer or QA story to add the two differentials (cluster resources storage and vm).
