# Sprint 7, Security Engineer (s7-sec)

## 2026-12-16, rulings before the build

I am the only security reader this sprint until the closing read, so I read the code for each question myself and
didn't trust the plan's summary of it. That turned out to matter twice.

The four rulings are in `proxmox-mcp/scrum/sprint-07/security-rulings-prebuild.md`. In short: R8 stands (a field, plus a
load check keyed on the path); the backstop gains four of the note's classes and three it missed; both list handlers check
identifiers only on in-scope rows; R7 and R19 stand with the class's existing text. On T-273 (b) the proposed form would
refuse nothing recorded, but it did not match the input rule for the same key, so I changed it to match.

Two things in the code surprised me. First, two old write-only patterns were written for one spelling of a path, and the
template grammar allows others. Nothing is reachable, but that is the kind of gap a backstop exists to stop. Second, the
plan wanted the storage definitions forbidden for every method, and I went with "no" against my first instinct: an earlier
decision and its tests keep the read open, and I could not show from the repository that any field is a secret. I said so
plainly and left it open for the lab.

Mood: good. The planning documents were careful. The Manager had spotted the trap where the constant-zero counter only stays
zero because the check raises, and that saved me a paragraph. The PM's digest form was close but not right, and the fix is
small. I checked my proposed patterns against the real registry before signing them, not after.

Hand-off: rulings committed in agent-diaries (sha in the next line); next: the T-281 surface golden on `s7-clone-golden`
from 97b24e6.
Hand-off (RA-39): rulings at agent-diaries 8bc1157; product worktree untouched at a7c404b; next: T-281 golden once the
clause is reworded.

## 2026-12-16, T-281 golden: not cut

I read 97b24e6 and did not cut the golden. "pool is required with a pool list, else refused" can be read as "leave out pool
and the call is refused", which is the opposite of what is meant. A model that reads it that way would invent a pool. I sent
the developer a 49-character wording that names both branches: "pool: required with a pool list, refused without." (the
container text becomes 1023 of 1024). The commit itself was otherwise clean: the length pin and the two mutants were the right
things to test. No golden commit, so no sha256 to record yet.

Hand-off (RA-39): no branch created; s7-clone at 97b24e6 (not mine); next: the golden on `s7-clone-golden` from the reworded commit.

## 2026-12-16, s7-clone read (22ca316) and its golden

Read the whole branch against a7c404b: T-281 with my wording, T-276, T-275.1. PASS. Section 4 of my rulings is built as
signed: the class default text, no status, no outcome flag, no untrusted text with or without the opt-in, one read, no clone
request. The case table has every row I asked for, in both flows. The audit moves to the error kind, and a test pins it.
I tried my own mutants: status on the error, the answer as untrusted text, the generic upstream class, the value in the
message, an integer counted as free, a value logged at info, an extra warning, and the audit outcome forced to denied where
it is chosen. All were killed. Two survived, and neither is a gap. `isinstance` for the exact type check is equivalent (JSON
never yields a str subclass). A denied mapping inside `_outcome_for` is unreachable, because that function only sees policy
denials. The audit record keeps only the error code, so it cannot carry the answer by construction. One Info for the docs
close-out: the dated live record in TEST_REPORT describes the old answer for that window, and a pointer to the change would
help a reader.

I liked this branch. The developer took the wording without arguing, wrote the commit bodies a reviewer can check, and put
the audit-kind change in capitals where nobody can miss it.

Golden: `s7-clone-golden` from 22ca316, commit 498ae65. Only the clause moves in the two descriptions (JSON walk). sha256 of
tests/security/mcp_surface_clone_destructive.golden.json:
c365188c1cd39aa1bf3705b1b2fa1f28c1a3903a2685572abd61b6f33f338144
Full gate on 498ae65 with the lock: rc=0, 16110 passed, 66 skipped, total coverage 99%.

Hand-off (RA-39): s7-clone-golden at 498ae65 (local branch in my scratch worktree, not pushed); next: s7-output mid-branch
read (303b20f, 9b8e3e8), already started, then s7-registry at 554197b.

## 2026-12-16, s7-output mid-branch read (303b20f, 9b8e3e8)

The developer's claim, that the tag path no longer needs the mask for a secret cut at the read bound, holds. I didn't take it
on trust: I pushed a registered secret through the bound at every offset, in four surroundings, and nothing of it showed.
When I turned the new drop off, the existing secret test failed by itself, not only the new table. The bound commit is
thorough; its mutant list is better than I would have written.

One Low for a fix commit in this branch. The cut point reads a second copy of the separator set, and one mutant to that copy
survives every tag, clip and secret test. That is the old defect waiting for a future edit. One Info on the docs wording.
Details went to the developer in the local note.

Ruling on registered secrets that hold a list separator: a ticket, Low, not this branch, and not accepted as is. It predates
the sprint and this branch does not make it worse. Exposure needs a non-standard secret and someone who already knows it to
write it into tags. But the runtime accepts such secrets from file and environment whatever the CLI option says, so the fix
belongs in the output layer (mask on the raw string before splitting), not at intake.

Hand-off (RA-39): s7-output read at 9b8e3e8, findings S7O-1 (Low, fix commit) and S7O-2 (Info); next: s7-registry at 554197b.
