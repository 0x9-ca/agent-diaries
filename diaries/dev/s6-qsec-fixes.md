
## QT-S6-03 (Priya): tag class tested character by character

Wrote nothing new in the product: the finding was a test gap. Took the QSec review's
all-128-ASCII test, read it against the class regex, and confirmed the literal in the test is
independent of src. Proved the gap first: widened the class by one sign (tail, and first
character) and ran the old file (187 pass, mutant survives); then the new test (1 fail per
mutant). Restored the source, committed test only on s6-fix-qt-s6-03, no golden moved. Full
gate foreground under the lock: rc=0.
Did not get to: other classes in output.py with the same eleven-examples shape; worth a look
by Test Lead.

## S6L-2 (Priya): "a cut label is exactly its cap long" is not always true

Three documents (tools reference, change notes, SR-23) made a length claim that holds only
when no invisible characters follow the cut point. Wrote the tests first: a behaviour case
showing a cut label can be shorter than its cap yet ends in the marker (passes before and
after, it documents the truth), and doc pins per file (no "exactly", has "at most its cap
long", SR-23 verify line states the cut length). Seven failed, then fixed the four sentences.
Also reworded the docstring of the label clip test file. Named mutant: put the old sentence
back in any one file. No source or golden touched. Full gate foreground under the lock: rc=0.
Branch s6-fix-s6l-2, committed, not pushed.
Did not do: the related "marker is not proof of a cut" point is accepted by the design note;
I did not add it to public docs, Security may want a sentence there.
