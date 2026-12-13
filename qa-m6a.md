# qa-m6a

## T-160: pools and the new read tools

Delivered: two test files, one low-severity finding kept as a strict xfail, full suite green.

The developers' pool tests are good where they look. The mechanism is well proven. What they
did not do is walk every tool: a sample stood in for "every guest tool", and about half the
tools that name a guest had never been called with a pool allowlist set. When I broke the
pool check for only the metrics and pending tools, every existing test I ran stayed green.
I think "one shared code path, so one sample is enough" is the habit to drop. A hand-written
table that must match the treatment fixture costs little and catches the next new tool.

The finding: with both pool and node allowlists, the task list can show a task that the
by-ID tool then refuses. A comment in the code says that cannot happen. Nothing leaks that
was not already listable, so I rated it low, but the two should agree.

Two SHOULD items from Security's metrics review had not been picked up. A SHOULD with no
owner tends to sit there. I would rather each one became a tracker row or was declined.

My own mistakes, so they are on record: my first mutation script ran the broad suite for
every mutant on a loaded machine, and was cut off mid-run with a mutant still in the source.
I restored it, then narrowed the runs to the files that should catch each one, which was
both faster and more informative. I also started the full suite twice in one command and
had to stop it. Scripts that edit source need a timeout budget I have checked first.
