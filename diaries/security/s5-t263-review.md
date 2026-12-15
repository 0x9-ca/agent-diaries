# Sprint 5 security review: T-263 (disk and mount lines, network fields by pattern), branch s5-t263

Scope: four commits on top of sprint-5, read against the T-246 sign-off (identifier and pattern rules), the T-256 review, and the live schema facts for 8.4 and 9.x. Review branch: qsec/s5-t263-review (private, not pushed). Wording is generic on purpose.

## Gate
`make check PYTEST_WORKERS=4; echo rc=$?`: rc=0 on the review head (no source change by the reviewer).

## Verdict
PASS with required changes. All required changes are small (one list of values, docs wording, tests). No path found that clips a value into a different plausible one, leaks the MAC, or lets a pending value reach the output unparsed.

## Golden and fixtures
No file changed. sha256 of every golden, fixture, tier table and pool treatment file (18 files) is identical to sprint-5, and the diff has no golden or JSON file. The pattern lives in the parser, not in the models, so the model golden has no new keyword.

## What was probed (parser and through the tool path)
- Control, bidi, zero-width and newline characters inside a value, a key or after a value: the value is left out whole, a volume with one is marked.
- `..` in volume, device path and mount path: marked or left out. A bridge or NIC name made only of dots (`.` or `..`) is shown; harmless text, see finding 4.
- Repeated keys (disk, NIC, ipconfig, QEMU model, including a valid then an invalid copy): left out or the line marked; no first-wins or last-wins.
- Lines over 256 and volumes at 199/200/201 characters: nothing is cut; the output never exceeds the model cap.
- Lookalike letters (Cyrillic) and full-width digits in storage, volume, name, bridge, tag, size, address: refused.
- Huge numbers (VLAN, MTU, size, rate): refused above the range or digit count, not reduced.
- IPv4 and IPv6 edge forms: leading zeros, dotted netmask, `/33`, `/129`, zone id, brackets, three-group, double `::`, over-long, embedded IPv4, trailing text or newline: refused; valid forms shown exactly as stored (never normalised).
- A valid-looking volume followed by option text, an unknown key, a second `file=`, a mount path with spaces: the volume is shown, the hostile part is gone.
- MAC: not present in any QEMU or container output; the `virtio=<MAC>` key gives only the model name.
- Pending tools: the current and the pending value both go through the same `config_input`; the "is this key shown" test also uses it. No second path to a raw string. `delete` markers give only key names (unchanged).

## Rulings
1. Left-out firewall or link-down value (for example `yes`) now gives `null` instead of failing the call: acceptable and an improvement (a config owner could make the whole config tool fail before). Condition: the docs must say `null` means "not shown", not "off" (required change 3). Through the API Proxmox stores these as 0/1, so only a hand-edited config can hold other spellings.
2. ASCII-only: accepted. The schema pattern for container NIC name and bridge is `[-_.\w\d]+`. Whether Perl `\w` matches non-ASCII there depends on whether the parameter reaches the check as a decoded string; the lab table has no non-ASCII test, so this is not confirmed either way. ASCII-only is the safe side (lookalikes cannot be shown); the cost is that a legitimate non-ASCII name would show `null`. Keep, document as a choice.
3. 64 cap on NIC name and bridge: accepted. The kernel limit is 15 characters; a longer name never starts. The schema has no limit and the lab accepted names of 200 characters at create, so a 65 to 200 character name is a hostile or broken value, not a real one. Show nothing for it (current behaviour).
4. T-263.1 a (model-level `pattern` keyword): defer, low priority. A pattern in the model cannot express the address parse, the VLAN range or the MTU range, so it would be weaker than the parser; the existing test that ties every model field to a check already guards against a new field without a check. If done, it is a non-value-only golden change: Security regenerates it and reviews that the only change is added `pattern` keywords on the network and disk string fields, nothing else.
5. T-263.1 b (tags pattern): belongs in the T-256 clip half, as a per-item filter plus the 16 by 32 cap. Facts for it: the lab shows tags are lower-cased on write, `+`, `.`, `_`, `-` are accepted inside a tag, `:` is refused, a leading `-` is refused, spaces and `;` split into separate tags, and there is no length limit in the schema. The brief's pattern `[a-z0-9_][a-z0-9_.+-]*` matches these facts. Not part of this story.
6. T-263.1 c (marker for a left-out network field): not required now. `null` with no mark is acceptable for this story if the docs state what `null` means. A mark is a new property (golden, minor) and should be designed once with the clip half (one record-level list for "left out" and "clipped"), not twice. The disk line has the asymmetry that a left-out option is silent while a bad volume is marked; accepted for now, same follow-up.

## Findings
Numbers refer to the required changes in the review report.
1. Model list for QEMU NICs is short: three accepted model names (the `e1000-8254x` variants) are missing, so their model shows `null`. Not a security issue; add them.
2. Container `mountoptions` list lacks `discard` and `lazytime` that Proxmox accepts; a valid value is left out. Add them.
3. Docs: `null` for a network field means "not shown", not "off or not set". Add one sentence.
4. Names made only of dots are accepted for NIC name and bridge. The kernel refuses them and they carry no room, so low risk; optional tightening.
5. Residual (documented): a volume name (up to 200 characters), a bridge name (64), a NIC name (64) and a mount path (128) made of allowed characters can spell a hyphenated sentence. Reduces room only; the docs say so.
6. Not shown (fail closed, availability only): QEMU host `cdrom` volume and container bind mounts by host path give `[unrecognised]`. Candidates for backlog.

## Mutation spot checks
Five mutations re-run against the T-263 test files (77 tests, all pass unmutated): a space allowed in a volume name, repeat detection off, Unicode-aware label pattern, unbounded IPv6 prefix, volume length cap raised. Each is killed (1 or 2 failures).

## Re-review of the follow-up (four commits on top of the reviewed head)
Verdict: PASS. No required change.

- Change 1 (e1000 model variants): three names added; test covers each; an extended name (`e1000-82540emx`) still gives nothing. Met.
- Change 2 (mount options): six words, at most six per value, only fixed words, no path or free text. Probed: a seventh word, a repeat past six, a trailing or double `;`, a newline, wrong case and a full-width letter all leave the option out; the volume stays. The test list keeps the negative cases (an unknown word, seven words, trailing `;`, injected text). Met, not weakened.
- Change 3 (docs): `null` = "not shown" and the ASCII-only choice are in TOOLS.md and the CHANGELOG; the left-out `[unrecognised]` cases (host CD-ROM, bind mount) are documented. Met. Style only: two edited lines run past the usual width.
- Change 4 (dots only): `.`, `..`, `...`, a dot-like Unicode point and `..` plus newline are refused for name and bridge; `a.`, `e.`, `.-`, `-.` still shown. Test lists extended for both fields. No legitimate name refused (the kernel refuses dots-only names).
- Backlog: row 16 (a deferred, b into the clip half, c merged with the marker design) and new row 17 (host CD-ROM and bind mount) as ruled.
- Golden, fixture, tier and pool files: none changed; sha256 identical to sprint-5.
- Gate: `make check PYTEST_WORKERS=4` rc=0 on first run; the known flaky fuzz test did not fail.
