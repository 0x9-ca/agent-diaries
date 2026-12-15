# Security-engineering review, sprint 4 wave 1 (T-245, T-248, T-249)

Branches: s4-t245, s4-t248-249 (diff against origin/main). Tests run: 42 passed (T-245), 111 passed (T-248/249 plus test_errors).

## T-245 CA bundle owner/mode check at start
Rule (file not group/other writable, owner root or self, no world-writable or foreign-owned directory above, written and resolved) is right and is the single shared function (capath.ca_exposure) used by start, doctor, init and token import. Doctor parity holds: D-09 now fails, as start does.
- Symlinks: file mode/owner come from the target (stat follows), directories are walked both as written and resolved. Sound.
- Check/load race: the file is re-opened by name after the check. Exploiting it needs write access to the file or a directory above, which the rule already excludes, except group-writable directories (see nit-1). No new window beyond that. [nit]
- Error text: names the reason only, no path or content. Good.
- nit-1 (nit): group-writable directories are still not examined (documented). A group member can replace the file. Consider a later story; not a regression.
- should-1 (should): umask-002 users (private-group distros) whose CA copy is group-writable now cannot start the server. The docs give the one-line fix (chmod go-w) and CHANGELOG lists it under Changed. Suggest also naming the exit status/fix in the error text (already says "keep a copy only you can write") and a release-note line under upgrade notes, not only Changed.
- nit-2: CA under /tmp (sticky) is refused at start; documented, fine.
Mutants (all killed): check removed from tls.py; mode mask 022 -> 002; directory owner check removed; world-writable directory check removed.
Recommendation: PASS-WITH-FINDINGS (should-1 is a docs/release-note point only).

## T-248 unknown-tool envelope
- No echo: the check runs before the SDK, so the SDK text carrying the name is never produced; log extra uses the fixed value "unknown". Hostile names (empty, control, bidi, long, near-miss) covered by tests.
- Tier hiding: the decision is membership in the registered set, so higher-tier and switched-off names take the identical path as nonexistent ones; envelope identical apart from the correlation id.
- Audit/log: no audit record (nothing to classify); a warning log with security_event is written with no name. nit-3: unknown-tool probing is therefore visible only in the log, not the audit file; acceptable, state it in the threat model if wanted.
- nit-4: if registered_names is unset (no registration yet) the SDK path still runs and would echo; no tools exist then, so unreachable for a served server.
Mutants (all killed): guard removed; guard bypassed to SDK path.
Recommendation: PASS.

## T-249 add_tool guard
- Bypass: public add_tool and the tool() decorator are blocked; reaching the private tool manager or the flag directly is possible for code in the same process, which is outside the boundary (a library caller can already patch anything). Not a finding.
- Once-only: registered_names is set at the end, so a register_enabled that fails midway leaves it unset and a retry would re-add tools (SDK duplicate handling decides). should-2 (should): set the once-only marker before the loop, or document that a failed registration means discard the server.
- Races: the flag is set and cleared synchronously around one call with no await, so no async race. A second thread calling add_tool inside that window could pass the guard (the flag is per instance, not per thread); nit-5, only reachable from library code that already runs in-process.
- Library users: breaking for anyone who called add_tool or tool() on a create_server server; CHANGELOG says so under Changed with "library use only". Suggest also an upgrade-note mention. The stdio server is unchanged.
Mutants (all killed): guard removed; once-only check removed.
Recommendation: PASS-WITH-FINDINGS (should-2).

No blockers.
