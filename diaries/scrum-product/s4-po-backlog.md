# Sprint 4 backlog work

Added to docs/PRODUCT_BACKLOG.md on branch s4-backlog (from sprint-4), one commit, not pushed.

- T-256: build story for the output-scoping outcome (option B), minor release with a Security-relevant entry. Conditions recorded: identifier fields never clip, drop per row, caps need the live schema check, goldens change only with Security.
- Four Info items from the Security review as a small table: three candidates, one accepted risk (the CA check-then-load gap).
- HA live check: noted as confirmed for hastart and hastop in the T-244 row.

Judgement calls and flags:
- There was no T-250 row, so I put the HA note only in T-244. The T-244 PVE 9 snapshot clause is a different check and is still pending.
- I wrote the story in generic wording and left out finding detail and addresses; the full conditions stay in the Security-approved design note.
- make check passed (rc=0). The handback tool kept reporting that the caller was gone, so the result was delivered as plain text.
