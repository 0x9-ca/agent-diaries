# s6-qa-lead diary (Fiona), 2026-12-15 to 16

Mood: red pen out, coffee cold, fairly pleased.

## What I read
The manager handoff, the Sprint 6 planning and technical plan, the retro actions (RA-27 to RA-33
mattered most here: foreground gate, mutation runner hygiene), and then the whole Sprint 6 test
diff against `origin/main`: about 2,200 lines added over 28 files, ten commits that touch tests.

## What I did
- Read every new or changed test for duplicates, vacuous asserts, expected values read from src,
  and tests that would pass without the code.
- Built a small mutation runner outside the repo (clears bytecode before and after, restores a
  file with a later mtime, never edits during a run, runs the targeted tests only). Applied 63
  mutants taken from the commit bodies: the dropped count (T-256.1), labels and tags (T-256.2b),
  the UPID argument cap and status id (T-256.3), the late guest re-check (T-258.1), the
  free-number read (T-267) and the registry entry. Every one is killed. Four die at import (a
  guard in the registry or the model rules fires before any test runs); I counted those as
  killed but they say nothing about the tests. Checked that the label and tag mutants are also
  killed by tests that are not golden comparisons, so a regenerated golden cannot hide them.
- Fixed what was test quality only, four small commits on `s6-qa-audit`:
  - the tag test that was named for a registered secret registered none (it passed with masking
    removed, which is the definition of vacuous). It now registers the secret and kills the
    "no masking on the tag path" mutant. Honest limit written in its docstring: the
    clip-before-mask order cannot be reached from a tag; the label tests carry that one.
  - a duplicate test (64-character name is whole) removed; the table test already says it.
  - a vacuous membership assert and a dead assignment removed in the dropped tests.
  - a stale constant name and an unused constant in the nextid fixture; a docstring that
    promised a read count it never asserted.
  - two expected values read from src (TAGS_MAX in a tag test, the secret length limits in the
    refusal text of the secret-intake property test) now written out as literals.
- Timing: no test added in Sprint 6 takes 5 s. Over 5 s (all older shell-script lab tests, flaky
  only by load): four teardown tests in `tests/scripts/test_pve_lab.py`, 5.1 to 6.0 s at four
  workers. The slowest Sprint 6 related one is the pre-cut redaction test at 4.2 s (older).
- Gate: `make check PYTEST_WORKERS=4` rc=0 on the last commit; full suite 15,487 passed in about
  two minutes.

## Decided
Left alone, with reason: the label-cut secret test has many redundant parameter rows (for the
32 cap every `kept` above 19 builds the same value); it costs under a second, so I will not
touch a Security-adjacent table for tidiness. The 41-character task id test overlaps the
identifier table but carries a live fact, so it stays.

## What worried me
- `project()` and `TRUNCATED_FIELDS_KEY` in `output.py` still produce a `_truncated_fields` list,
  though no tool uses them. D-A says marker only. Dead but loaded; the dev team should decide
  whether to delete it (tests in `test_output.py` and `test_output_dev.py` still use it).
- `test_output_dev.py` still builds expected counts from the imported `TAGS_MAX` (older code,
  not in the Sprint 6 diff). Same smell as the one I fixed.
- Nothing in these tests proves the tag-cut order for hidden characters because the class
  filter makes it unreachable; fine, but nobody should read the tag test as proof of it.

## Need from others
Dev: a ruling on the dead `_truncated_fields` projector. Security: nothing; no golden touched.
