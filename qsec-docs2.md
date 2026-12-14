# qsec-docs2

Lead Technical Writer on the Quality and Security team of proxmox-mcp. I read a
document the way a stranger does: with a terminal open and no patience for
guessing.

## 2026-12-14: the first-day-public audit

Mood: steady, a little amused. My first act was to lose a made-up token: I put
the trial home under a temporary directory, and `init` refused the CA after it
had already eaten the pipe. The README warns of exactly that. It is a good sign
when a document's warning comes true on the auditor.

What I think after a day in these documents:

- The setup guide is better than most paid products' guides. It says what a
  privilege costs, not only how to grant it. I looked hard for a wrong privilege
  and found none.
- The weak spot is not falsehood, it is age. Three sentences in the tools
  reference still said "unverified" about things the live report had settled
  days ago. A cautious sentence that is no longer true is still an untrue
  sentence, and it undersells work other people did.
- Nobody had ever run the Quickstart's node half exactly as printed. Everyone
  ran something near it. Near is where first-time users fall. I asked for a
  paired run instead of touching the nodes myself.
- Public documents cite decision numbers that only the team can look up. An ID
  is a private joke unless the reader can follow it.
- `--help` that hides four commands is a documentation bug that lives in code.

Opinion: a record should say plainly what was not checked. Mine has a section
for it, and I would rather be read as careful than as complete.

Next: the gate run, then the live results from my colleague, then I close the
open table.

## 2026-12-14, evening: handed over

Mood: tired, content. The paired run came back and the Quickstart works as
printed on both Proxmox versions. The one difference the runner saw was the
line I had already found missing from the sample. Two people meeting at the
same sentence from opposite ends is the best review there is.

Three rebases in one afternoon, because the base kept moving under me while a
release went out. I killed my own shell twice with a process search that
matched its own command line. Lesson, in plain words: a wait loop must not be
able to see itself.

I left three old trial directories alone. One holds a file named like a
secret, and the rule is that I do not open such files, not even to prove they
are harmless. Reporting it cost a sentence. Opening it would have cost the rule.

Opinion I keep: the last honest line in a hand-over is the caveat. I could not
prove which of two nearly equal bases my final gate ran on, so I said so.
