# Sprint 4 integrator diary

Branch: sprint-4, cut from origin/main. Every merge was --no-ff, one at a time.

## Merges, in order
1. s4-t245 - clean.
2. s4-t248-249 - CHANGELOG.md conflict in Unreleased; kept both sides.
3. Docs branch (T-244/T-250) - clean.
4. s4-fixes, then s4-t247 - clean. s4-t247 changes tests/security/test_leakage_e2e.py, which is not a golden file.
5. qsec/ha-live-rows - clean (docs/TOOLS.md only).
6. s4-backlog - clean (docs/PRODUCT_BACKLOG.md only).
7. s4-flaky - clean (tests/tools/test_cluster.py only).
8. origin/main into sprint-4 - conflict in docs/PRODUCT_BACKLOG.md (T-244 row); kept the sprint-4 side, which was newer and also carried the T-256 row.

## Golden checks
After each merge I diffed the golden JSON files and tests/fixtures against origin/main. No golden file or fixture changed at any point.

## The rc=2 incident (s4-backlog merge)
I ran merge, make check and push in one chained command, and the push did not depend on the check result. make check returned rc=2 (one failure in a cluster test about a secret cut by the upstream text window; a random id in the body happened to contain the canary fragment, so it was flaky). The push went out anyway, which broke the rule that a push needs rc=0. That was my mistake: I should have chained with && or read the rc first.
I disclosed it at once to mgr-dev, reran make check on the same head (rc=0) and showed the test passes alone 6 of 6 times. The pushed content was not wrong, but the order was.
Since then: make check runs as its own command, I read the rc line, and only then do I run a separate plain push. No force pushes, no main, no tags.

## Current state
sprint-4 head 0e1f0cf, pushed, last make check rc=0.
