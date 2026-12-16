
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

## HD-01 (Priya): a traceability row named a test that no longer exists

One reference in the T-256 tests bullet pointed at a function that was renamed during the
sprint. The gate reads only bullets labelled exactly Code or Tests, so a bullet with a story
tag is never resolved. Wrote the test first: a new file under tests/scripts that resolves every
reference of every Code and Tests bullet (tagged or not) using the gate's own resolver, plus a
small case on a made-up document so the main check cannot pass vacuously. It failed on the
document, naming that one reference. Then removed the reference (the same single edit the docs
review branch makes, so a later merge sees identical text). I ran my own resolver over all
tagged bullets first: that was the only broken one. Named mutant: put the reference back.
I did not widen the gate script itself (a separate finding); the new test is the stop-gap.
Full gate foreground under the lock, result in the hand-back. Branch s6-fix-hd-01, committed,
not pushed. No goldens touched.

## QS6-LIVE-1 (Priya): clone pre-check and the status text

The "taken number" test of the clone free-number read leaned on the status text of the answer,
which was only measured on a direct connection and through a hop that copies it. Chose the
variant that reads only parts a hop keeps: status 400 plus an error on the number's key; the
status text is no longer read. The read sends one validated number, so a 400 blaming that key can
only mean "not usable". Wrote the tests first: the fake and fixtures now carry the body message
field the live answers have, and a new case runs both recorded versions through six forms of the
status text (live, canonical, empty, default, no full stop, trailing space), on both clone
tools, with the untrusted-text opt-in on. Saw the canonical form fail, then changed the one
function. Named mutants (reason required again, status test dropped, key test dropped): each
fails a different part of the file; ran all three by hand. One old negative case (a 400 with a
foreign status text) moved: it was only "failed" because of the text.
Docs: tools reference and change notes now say what was checked live and what was not (a hop
that rewrites the text was tested only with recorded answers, not a real hop).
Not done: the older 500-with-phrase mapping and the SDN hint read the status text too; same
dependency, separate decision for Security. No golden moved. Full gate under the lock, see the
hand-back for the rc.

## QT-S6-01 (Priya): failed-read table of the free-number check

The review branch had twelve extra answers for the failed-read table (a 2xx or 3xx the client
refuses, an unusable body, an oversized answer, no connection) plus a test that every answer of
the check carries the call's id. I did not merge the review branch whole: it also carries a
flake fix I was not asked to take, and the id test only runs when that fix's top-level import of
the policy module is present. Cherry-picked just the one commit without committing, ran the file
and watched the id test fail with a NameError (my first red). Added the one import; the file
passes, lint and format are clean. Then ran the named mutants against both the old file and the
new one, one at a time, source restored after each: a refused body treated as free, a read with
no HTTP status treated as free, every status under 400 treated as free, an oversized answer
treated as free, and the not-the-number refusal raised without the call's id. Old file passed
every one; the new file fails each. Product unchanged, no golden moved.
Standing note: when the read path of the check changes, keep the table and add the new way a
read can fail. Full gate foreground under the lock, rc in the hand-back.

## 2026-12-16 Priya: traceability gate reads tagged bullets (finding HD-02, Medium)

Examined the bullet pattern of the traceability script. It read only bullets that start
exactly with "Code:" or "Tests:", so tagged and combined bullets (about 75 references,
all of Sprint 6's rows) were never resolved. Wrote the test file first: ten cases failed on
the old pattern. Widened the pattern (optional tag before the colon, "Code and tests"
form; a path under tests/ counts as a test reference in a combined bullet). Mutants run:
old pattern restored, and combined bullets forced to count as tests; each is killed.
With the wider pattern the real document showed one dead test name (the HD-01 item); I took
the one-line doc change from the sibling fix branch unchanged so the two merge without
conflict, and the gate stays green. Did not get to: a second look at whether other docs hold
reference bullets in a shape the script ignores (checked this document only). No golden
moved. Full gate foreground under the lock: rc=0.

## 2026-12-16 Priya: cut label length claim (finding HD-03, Medium)

Examined the clip path for labels. A cut label ends in the marker and is never longer than
its cap, but the three docs (tool reference, SR-23, changelog) said it is exactly its cap
long. That holds except for a raw value longer than the pre-clip bound (four times the cap
plus 64 characters): it is cut before invisible characters are removed, so the part left can
be shorter than the cap and is still marked. Wrote the test first, for every label in the
clip table: a value of exactly the bound is shown whole and unmarked, one character more is
marked and shorter than its cap. It passes on the unchanged code (the code is the reference;
the docs were wrong), so the proof it can fail is the mutants: bound one lower, bound one
higher, and the pre-clip marker branch disabled. Each failed all 46 cases, source restored
after each. Corrected the three sentences. Did not get to: other docs that may repeat the
"exactly the cap" wording (searched docs, changelog, src and tests for it; no other hit).
No golden moved. Full gate: queued behind other agents on the shared lock; result in the
hand-back.

## 2026-12-16 Priya: identifier cases that keep or remove a row (finding HD-04, Medium)

Examined what the code does for the three identifier cases the rule text did not fit: the
pool column of the cluster resource list, a backup volume ID over 200 characters, and the
task id of a status read. Ran the first two through the tool with a fake upstream. The code
is the reference (it is the safer behaviour: nothing over a cap is shown), so the docs were
corrected, not the code. Test first: two tool-level tests pin rows, total and dropped for
the pool and backup cases (they pass on the unchanged code; the status-read case already had
a test), and two docs tests require both documents to state the three cases next to the
rule (they failed first). Mutants: pool returned as sent (killed, 2 tests); backup name
check loosened with the length limit raised (killed, 1 test); sentence removed from either
document (killed). Noted that the 200 limit for a backup volume ID cannot fire on a valid
name (the longest valid one is about 160 characters), so any over-200 value is a
non-standard name; a mutant that only raises that limit is equivalent. Did not get to:
adding the new tests to the traceability list (that line is shared with other fix
branches; left for the integrator). Security should confirm that the as-built behaviour is
the intended one. No golden moved. Full gate foreground under the lock: rc=0, 15491 passed.
