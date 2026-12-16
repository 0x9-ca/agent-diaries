# Ines, security engineer: Sprint 6, T-267 review and registry golden

Read: the Sprint 5 cross-kind ruling (section 2 is the design this story builds), the Sprint 6 plan and runbook for blocks A, B and 0, the live table and block B results in my task, then the diff of s6-t267b against its base bottom-up (endpoints entry, clone handler, fake route, fixtures, tests, docs). Note for the integrator: s6-t267b is cut from the release commit, not from the current sprint-6; a trial merge into sprint-6 is clean and sprint-6 touches no registry or clone file.

What I checked, in the order I distrust things
- Never a request without the number: the only call site passes the validated new number as the one param, every time; a test asserts the exact param dict of every read (free and taken). The registry cannot itself require a param (no such mechanism), so the guarantee is the handler plus the test, and a second test pins that only the clone module names the endpoint. Fine for now.
- Fail closed: a clean answer is only the number as text. The taken shape is status 400 plus the live reason plus a vmid key; anything else is a failed read with its own code (401, 403, 404, 5xx, 595, timeout all tested, none sends the clone). A 200 with a wrong number, null, an integer, a list or a padded text refuses. Mis-mapping a failed read as taken still refuses, so the error direction is the safe one.
- No Proxmox text: the refusal is the existing fixed target_not_allowed text, raised from None, outcome-unknown text suppressed; tests compare hidden, visible and out-of-list answers byte for byte and scan answer, audit line and chain for Proxmox words and the number. Visible taken is refused before any read (guest list), hidden taken after one read; the caller sees the same bytes. A locked admitted guest still reads clone_busy, unchanged and only for guests the allowlists admit.
- Registry entry: GET, path /cluster/nextid, params exactly vmid, no pinned value, no bounds, read tier, privilege text (authenticated). That matches the live answer (no privilege beyond a valid token). The comment above the entry still calls the privilege a placeholder; it is stale and should be reworded.
- Second control kept: the late 500 recognition still maps a blind read, with a test.
- Commit messages and docs: neutral wording, no finding ids, no addresses or paths.

Golden work
- Regenerated registry.golden.json with the update switch; the test fails on the rewrite by design, passes on re-run. Read the diff: one added entry, cluster_nextid, nothing else moved. sha256 before 598203b9...8edc, after 55737d4f8a7007131dcdcb9cdad5cb553b5a3588f5d0a3ecc44c320933b2a411. The six surface goldens, output models, tier_tools and pool_treatment are byte-identical to the base (hash diff taken before and after). Committed alone.
- Targeted run (security, unit, tools): 14318 passed, 8 skipped. Full gate once under the lock: rc=0 (read myself).

Block 0 decision (caps below an accepted value)
- Principle: a label may be clipped with the marker because nothing the product does depends on its full value (scoping is by number and pool, never by name, hostname or tag). A format string may not be clipped if a plausible valid value would be cut and read as a different configuration; the note says the cap rises to cover it.
- Ruling: boot and cpu go to 256 (measured 212 and 151; 9.3 cpu longest not measured, so margin is wanted; everything measured is below 256). Other format strings stay at 128 (agent measured at 84 by construction, machine, vga, startup, features short). Name 64, hostname 64, tag 32 by 16 and NIC name 64 stay as chosen: they are labels, a cut value carries the marker, and Proxmox accepting more is not a reason to give the model more room. State in the docs text that caps can cut an accepted label and that the marker says so. Case of tags: reads back upper case on both versions, so the tag class filter must allow upper case or it drops valid values; that goes on the T-256.2a checklist.
- Not measured and accepted: running-machine, running-qemu, qmpstatus (short status words), pool and volume id limits (identifier types, never clipped, refuse over cap). No follow-up lab hours needed for them.

Worries
- The fixture file in the repo holds Proxmox's own message wording (both versions) with a number placeholder; the lab note said verbatim wording lives in the private file only. It is the product's open-source text with no environment data, and an older test already held one form, but the manager should confirm that is acceptable.
- Tests run one protocol flow in the unit suite; the live block covered both pools and range flows. The check sits in the handler after both flows converge, so I accept it.
- Flow P clones onto a free out-of-range number by design; the docs should keep saying so (it is the existing pool-mode rule).

Needs from others: integrator to merge (trial merge clean) and re-check the registry hash after the merge; developer to reword the stale privilege comment; T-256.2a note owner to apply the boot and cpu ruling and the tag case line.
