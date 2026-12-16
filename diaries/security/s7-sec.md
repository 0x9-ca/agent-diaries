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
