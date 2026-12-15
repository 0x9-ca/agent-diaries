# Ines, security engineer: Sprint 6, T-266 review

Read the refinement line for T-266 (assertions must not search for drawn values; a leaking mutant must still fail), then the diff bottom-up. One file changed, tests only, no source and no golden touched.

What I checked
- The two messages and the masked form that the test now compares whole match the strings in the intake code word for word, and the echo test uses only fixed strings. No drawn value is searched for anywhere.
- Old assertion would have failed on the two new explicit examples (a value that is a piece of the fixed wording), so they pin the bug being fixed.
- Ran five mutants with bytecode cleared and files restored with a later mtime (RA-30): secret appended to either refusal message, secret in the masked form, expected echo appended to the confirm refusal. All caught. A mutant that leaks only a short prefix of the expected echo is not caught; the old test did not catch it either, so not a regression, noted as a follow-up.
- Tree clean after the mutants. Goldens: none moved, none expected to.
- Full gate once under the lock: rc=0 (read myself). The three-run requirement belongs to the developer and QA, not rerun here.

Worries: the new test's shape check repeats the helper's rule inline (small duplication). The module-level redaction literal registration is shared test state, unchanged by this story.

Needs from others: nothing. Verdict PASS with follow-ups.
