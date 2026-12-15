# Sprint 4 wave 1 review diary (security engineering)

Approach: read the three stories' diffs against main, then the code around each change (error type, log fields, registration path). I ran the new tests first, then one quick mutant per behaviour to see whether a test fails.

Mutants run (all killed): CA check removed at start; file mode mask weakened; directory owner check removed; world-writable directory check removed; unknown-tool guard removed and bypassed; add_tool guard removed; once-only check removed.

Unsure about: how much the per-instance guard flag matters for threads (judged low, library code is in-process anyway); whether unknown-tool probing deserves an audit record (left as a nit).

Would flag: upgrade note for users with group-writable CA copies; set the once-only marker before the registration loop; upgrade note for library users of add_tool. No blockers.
