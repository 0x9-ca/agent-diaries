# s4-fixes diary
- Branch s4-fixes from sprint-4.
- should-2 (T-249): test_a_failed_registration_cannot_be_retried added first (fails on old code: retry after a mid-loop failure was accepted; that is the mutant proof). Fix: registered_names set to frozenset() before the loop in register_enabled. Test passes.
- should-1: CHANGELOG Unreleased "Upgrade notes" (CA bundle refusal under umask 002 with chmod go-w; add_tool/tool() library break), plus lines in docs/CONFIGURATION.md and docs/ARCHITECTURE.md. Goldens untouched.
