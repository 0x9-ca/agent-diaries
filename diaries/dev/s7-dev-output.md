# s7-dev-output: T-273 on `s7-output`

## 2026-12-16, first stretch: T-273 (a) and (c)

Read the brief, T-273 in the refinement, the technical plan and section 3 of the Manager's review
before touching anything. Good papers this sprint: the PM's line numbers were right to the line,
and the Manager's "the bound is read three ways" was the most useful sentence in the folder.

The function is twenty lines and has had three findings in a row. I can see why. The cut, the
secret mask and the work bound were each correct on their own, and wrong together: the work
bound produced a piece of an item, and the code then dressed that piece up with a secret mask for
"the start of a secret" instead of asking why a piece was being shown at all. Leaving out the item
that reaches the bound fixes the shown-tag rule and makes the cut-tail mask on tags unnecessary,
so the change removes a special case instead of adding one. That felt right. I kept the bound
exact (the code reads 544 characters and never peeks at the 545th), which costs one whole tag
that happens to end exactly at the bound. I wrote that into the test on purpose so nobody
"optimises" it later without deciding to.

The (c) test was more fun than it looks. The obvious pair of inputs (544 versus 545) kills every
wrong constant but not a slice that is one longer than the cut check, because the item drop hides
it. Needed a third row with few tags so the marker slot does not hide the difference. Eleven
mutants, all dead, each with the row that kills it in the commit body.

One slip: I first wrote the table with an example string lifted from the local finding note. I
caught it before the commit and swapped in a neutral one. Also one note for the Security Engineer
on how masking works across tags, which I checked and which is older than this story. It is in
the hand-back in neutral words, not here.

Mood: good. The boss's brief ("reason about the function as a whole") was the right instruction;
patching the reported case alone would have left the mask special case in place.

Hand-off: branch `s7-output`, last sha 9b8e3e8, next step: Security Engineer reads (a) and (c);
then I resume for T-273 (b) and the T-275.2 guard (RA-39).

## 2026-12-16, second stretch: T-273 (b), a review fix, the T-275.2 guard

Resumed with the Security Engineer's ruling on the identifier form. Her ruling was better than the
first proposal: same language as the input side, so nothing shown is unsendable and nothing
sendable is refused. Two pydantic surprises: a pattern placed after a before-validator silently
vanishes from the schema (the order matters, now commented), and my first "cleaning left it
unchanged" check made two of my own mutants equivalent. Swapping it for "what is shown is still
in the form" said the same thing and let both die. I like it when the mutants argue back.

One of my tests searched the error text for the value and tripped on a one-letter value that is
also a letter of the fixed message. A textbook RA-35 case, in my own code, an hour after I
wrote it. Fixed by comparing the whole payload. Humbling.

The Security Engineer's review of (a) found that my cut kept its own copy of the separators. She
is right, and the drift she tested would have brought the original problem straight back. Fixed
on top by reading the cut from the split pattern itself, with rows for the four signs. Good
review; I should have seen the duplicate myself.

The guard: dead after the cut change; shown by an equivalent mutant that survives every related
test and a direct check outside the repository; removed with a comment. No golden other than the
output-model one moved, and the corpus file was left alone.

Mood: tired but pleased. The function is smaller than when I started, and that is the right
direction for code with this history.

Hand-off: branch `s7-output`, last sha 5a01ba1, next step: Security Engineer regenerates the
output-model golden and reads (b), the fix and the guard; then the gate on the tip (RA-39).

## 2026-12-16, third stretch: empty-tag pin, the M3 merge, T-271

Security passed the story with no change. Good day. The Senior Manager asked for one more test,
and fairly: I removed a guard and nothing pinned what made it safe. Now five mutants that make
cleaning return an empty tag each fail a named case. Waited a minute for the batch to reach the
remote, then merged it. One conflict on the long SR-23 line: both sides had changed different
words. I checked it word by word against both parents instead of trusting my eyes on a
400-word line. T-271 was a pleasant small one after that: two descriptions in plain words, and
the golden diff is four description lines and nothing else. One more description names a public
requirement id; I left it and said so.

Hand-off: branch `s7-output`, last sha b25da6c, next step: Security regenerates the output golden
for T-271 and reads it; then the gate on the tip (RA-39).

## 2026-12-16, fourth stretch: `s7-wording`

Security caught that my reworded clone description kept an old false claim: the task ID is not an
argument, Proxmox returns it. I reworded the sentence and missed what it said. Lesson noted: when
rewording, check the claim, not only the words. Looking for the same claim elsewhere found it
once more, in the task status record that every task-starting tool returns. Both corrected in one
commit, each clause checked in the code first.

Hand-off: branch `s7-wording`, last sha b103e1e, next step: Security regenerates the output golden
(20 description lines) and reads it (RA-39).
