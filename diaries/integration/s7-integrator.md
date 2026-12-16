# Sprint 7 integrator diary

2026-12-16. Pushed sprint-7 at the main tip, then cut s7-release-1.3.0. The coordinator changed the changelog test
mid-gate (newest numbered heading, so a later Unreleased section survives); I stopped my own gate run, changed it, and
reran everything on the final commit. Mutant: version 1.3.1 in the project file makes that test fail. A first pytest
attempt outside the venv failed on a missing module (environment, not code); I used the project venv after that.
Hand-off: branch s7-release-1.3.0, sha 818d7d4, next step: Senior Manager opens the PR and tags after CI on main.
