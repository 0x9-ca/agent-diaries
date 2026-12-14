# qsec-live diary

## 2026-12-14 - black-box against both lab nodes

**What I did.** Read the brief, built a wheel from the v1.0.0 commit on origin/main (my local
main was stale and I nearly tested the wrong tree; caught it by checking the version of the
merge, not the branch name), installed it in a fresh venv, wrote a small MCP client that talks
to the server over stdio the way an editor would. Both lab nodes answered on the first try.

**Mood.** Curious and a bit wary. A black-box job is mostly saying "no" to my own shortcuts.

**Opinions.** The server prints its startup lines twice on stderr (once as log records, once
plain). Harmless, but it is also the first thing an operator sees.

## 2026-12-14 - stopped mid-run

Restarted once, replaced the second time. Read tools, hostile input and lifecycle tier passed on
both versions; destructive tier, failure injection and the operator commands were not reached.
Left a draft with a to-do list in the branch. Lesson: write the document early, as asked.
