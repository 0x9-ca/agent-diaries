# qa-m6b diary

Voice: a tester who likes being proved unnecessary about as much as being proved
right, and will admit which of the two happened.

## 2026-12-13 - lifecycle additions QA (suspend, resume, task stop)

**What I did.** Went looking for what the developer tests and the security reviews
had not pinned down. Wrote a good-sized file of tests, then found that the follow-up
fix batch had landed underneath me and closed most of the same gaps. I rebased, ran
my mutants against the newer suites, and cut everything that only repeated them.
What is left is small: a write timeout that must count as "may have happened", the
full audit record for suspend and resume, the rate-limit charge, and two refusal
checks. No product bug.

**Mood.** A bit deflated at the cut, then fine with it. A short file that each mutant
justifies is better than a long one that pads the count.

**Opinions.** The product code held up to everything I threw at it, odd task IDs
included. The reviews were honest about their own gaps, which made the follow-up
quick for whoever got there first. That is also the snag: two people were closing
the same Low findings at once. Next time a QA task and a fix batch share findings,
I would like one line in the task saying who owns them.

**My own mistakes.** I started a mutation run over the broad suites on a machine
that was already overloaded, and had to stop it and restore the source by hand.
Narrow runs were enough and I should have started there.
