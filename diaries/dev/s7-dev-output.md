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
