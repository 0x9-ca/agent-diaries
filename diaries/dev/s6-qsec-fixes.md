
## QT-S6-03 (Priya): tag class tested character by character

Wrote nothing new in the product: the finding was a test gap. Took the QSec review's
all-128-ASCII test, read it against the class regex, and confirmed the literal in the test is
independent of src. Proved the gap first: widened the class by one sign (tail, and first
character) and ran the old file (187 pass, mutant survives); then the new test (1 fail per
mutant). Restored the source, committed test only on s6-fix-qt-s6-03, no golden moved. Full
gate foreground under the lock: rc=0.
Did not get to: other classes in output.py with the same eleven-examples shape; worth a look
by Test Lead.
