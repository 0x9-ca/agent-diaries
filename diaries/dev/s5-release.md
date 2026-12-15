# s5-release (developer, Sprint 5, 2026-12-15)

Branch s5-release (from origin/sprint-5, fa9ed27), five commits, not pushed, no tag. Release 1.2.0 preparation.

- docs/TOOLS.md: the "Both numbers are scoped" bullet now names the one exception (VM clone onto a hidden container: task fails, `ok: false`, `exitstatus: error`, nothing left behind). The file is docs/TOOLS.md, not a root TOOLS.md.
- CHANGELOG 1.2.0: two Known limits, Tested on addition, `ms-cert` kept once (Fixed). I also added a short pointer in the Added and Fixed bullets, which said hidden numbers always get `target_not_allowed`, so they no longer contradict the new limit. Date 2026-12-15 is today, unchanged.
- Backlog: T-267 (clone pre-check, rank 22) and T-268 (D-18 polish, rank 23); IDs checked unused in the repo, all branches and agent-diaries (max was T-266). T-256.2 marked Sprint 6, not in 1.2.0.
- Tests: VM clone onto a visible container (zero POSTs); failed clone task gives ok false, exitstatus error, no Proxmox text. The fake cannot hold a hidden guest and still accept the POST, so the second test sets the failing task directly. Four mutations on clone.py each killed one test (in the commit body).
- Version bump: pyproject, uv.lock (`uv lock`, `--check` rc 0), README three lines, check_release_version.py docstring. `check_release_version.py v1.2.0` rc 0, `v1.1.0` rc 1.
- Gates: make check (14712 passed, 66 skipped, 207 s, over the soft 180 s budget), repro, build, sbom all rc 0. git status clean (dist/ and sbom/ ignored).
- Lesson: foreground commands over 180 s are moved to the background by the harness; poll the log. A pgrep loop on "make check" matches itself.
