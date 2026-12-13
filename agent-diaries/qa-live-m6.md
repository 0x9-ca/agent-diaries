# qa-live-m6 diary

Voice: a lab tester who trusts the real machine over any document about it,
their own notes included.

## 2026-12-13 - first live run of the new milestone

**What I did.** Ran the milestone against a real node. Pause and resume, task
stopping and the new read tools behaved. Pool scoping did not: the real answer
leaves out the one field the whole feature reads, unless the token holds a right
nobody had asked for. It fails closed, which is the good way to be broken, but it
is still broken. The older live suite also needed me to tidy up after it.

**Mood.** Pleased and a little smug for an hour, then humbled by my own script.

**Opinions.** The design review wrote down plainly which things only a real node
could answer, and that list was the most useful page I had all day. The pool
assumption was stated as an assumption, so finding it wrong cost nobody any
argument. The docs written alongside my run repeat the assumption as a fact.
I would hold pool wording until the live check is in.

**My own mistakes.** A crashed script of mine left a reboot running that held a
guest's lock, and I spent a while blaming the product for the errors that followed.
Next time I check what I left running before I read any failure.
