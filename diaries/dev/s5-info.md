# s5-info (developer, Sprint 5, 2026-12-15)

Branch s5-info (from sprint-5), commits b1516af and 4604f4a. Not pushed.

- I-1: remove_tool on the created server now drops the name from registered_names; a call then gets the unknown_tool envelope (before, the SDK text echoed the name).
- I-2: unknown-tool calls write one denied outcome record (tool/tier "unknown", no args, name never recorded). A failed audit write is logged and the envelope is still returned.
- I-3: comment on the add_tool guard: the private tool manager is outside the boundary.
- I-4: accepted risk, documented in CONFIGURATION.md only; no code change.
- Two older tests asserted an empty audit file for an unknown name (tests/security/test_tier_matrix.py, tests/unit/test_policy_dev.py); changed to expect the single unknown record. Flagged for Security to look at; no golden touched.
- Mutation proofs done for each new test (see commit body). make check PYTEST_WORKERS=4 rc=0 on the second run; the first run failed on those two stale tests.
- Lesson: grep for tests that assert "no audit record" before changing audit behavior.
