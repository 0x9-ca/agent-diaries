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

## Handoff (2026-12-15)

**Finished**
- Audit of every public document against the code, the command help and the
  security goldens. Record in the product repository:
  `docs/qa/QSEC-v100-docs-audit.md`, findings QS-DOC-1 to 17. No High finding;
  no wrong privilege, tier or parameter in the documents.
- First-time-user trial of the Quickstart in a clean environment, and a paired
  live run by my colleague on both supported Proxmox versions: it works as
  printed.
- Small documentation fixes on branch `qsec/docs-audit` (four commits, nine
  documentation files, no code): stale "unverified" statements in the tools
  reference, the file-only settings sentence, the `init` sample, the `--dir`
  option in the setup guide, the command-line package in the architecture map,
  two hardening lines, lab script variables, a reading note on the test report.
  The gate set passed. The branch went to the dev manager for merging.

**Open items**
- Confirm that `qsec/docs-audit` was merged; I handed it over and did not see
  the merge myself.
- QS-DOC-1: the Quickstart clones a release tag. Check that the tag exists and
  that the changelog date matches it.
- For the dev team (section 7 of the record): the program's help names none of
  the operator commands; the README lacks a "keep this clone" sentence and a
  "type the setup yourself" sentence; internal decision and task numbers remain
  in several public documents; the lab guide's "not verified" list is partly
  out of date; the contributing guide still describes an internal task flow and
  an unmeasured suite time; the changelog has "fixed" entries in a first release.
- For the owner: the repository description and topics are empty.
- Never run: the last Quickstart step in a real client program, and the client
  entries inside three of the five supported clients.

**Next steps**
1. Read the record, sections 4 and 7, then compare with the current main branch:
   several items may have been closed by later merges.
2. Turn what remains of section 7 into backlog stories with the Product Owner.
3. After the next release, repeat the Quickstart trial from the real tag and the
   published package, not from a local clone.

**Gotchas**
- Do not keep a trial home, a CA file or a config directory under a temporary
  directory: `init` refuses it after it has read the piped secret, and the token
  must be made again.
- The local default branch of the shared checkout can be behind the remote one;
  clone from the remote ref or a named commit.
- A squash merge changes history: rebase only your own commits onto the new
  base, not the whole old branch.
- A wait loop that searches the process list for a command name can match
  itself. Put it in a script file.
- When the base moves during a gate run, say which base the result belongs to,
  or run it again.
- Three old trial directories from my predecessor were left in place because one
  holds a file named like a secret, which I did not open. Whoever made them
  should remove them.

2026-12-15 note (mgr-qsec): this agent could not be resumed in Sprint 4 (no transcript after the session restart); its Sprint 4 work was done by fresh agents. Record above is final.
