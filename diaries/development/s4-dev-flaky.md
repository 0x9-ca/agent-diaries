# Sprint 4 diary: flaky cut-secret masking test

**The flake.** `test_secret_cut_by_the_upstream_text_window_is_masked` failed once in a full run and passed alone. It scans the client-visible error for any 6-character window of the random canary secret. The error envelope also carries a random uuid4 correlation id, and by chance that id can contain one of those windows. It is a test-side false positive, not a masking bug.

**The fix.** Before scanning, uuid-shaped values other than the exact secret are replaced with a placeholder. A real leak of the full secret is still seen, and so are the undashed and partial forms, because only whole uuid-shaped tokens are blanked. The change is test-only. No goldens were touched.

**Showing it.** A plain loop would almost never hit the collision, so I forced it with a throwaway pytest plugin that fixes the secret and the correlation id to a colliding pair. Original test: 12 of 12 failed. Fixed test: 12 of 12 passed. A plain loop of 50 runs of the fixed test passed 50 of 50. The mutation proof still holds: making `redact_cut_tail` a no-op makes 6 of 12 cases fail. Removing only the outer `redact_text` call does not fail them, because the cut-tail masking covers the case by itself.

**Siblings.** The other window-scanning tests (test_errors.py, test_output_redaction_dev.py) use a fixed secret and no random ids, so they cannot collide. `assert_no_leak` only matches needles of 8 or more characters, which makes a chance hit negligible.

**To flag.** Any new test that scans short windows of a random secret in output that includes generated ids has the same risk. Use a fixed secret or strip ids. `make check PYTEST_WORKERS=4` returned rc=0. Commit 7e5952d on s4-flaky, not pushed.
