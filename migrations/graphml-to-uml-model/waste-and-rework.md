---
title: GraphML to UML Migration - Waste and Rework
---

* TOC
{:toc}

---

# The short version

1. **About 3.7 of the 20.5 session hours were spent inside episodes of waiting, retrying or redoing.** About 2.3 of those hours could have been avoided. Last time it was 7.8 hours, of which 6.5 could have been avoided.
2. **Half of it was conversation about what something meant.** The scope of two issues and one explanation took 111 of the 220 minutes. Nothing was running and nothing was broken.
3. **Waiting on machines shrank the most.** Last time six episodes of waiting on an environment or on CI cost about three hours, without counting the two hours of slow round trips. This time five episodes cost 62 minutes, and the agent ended three of them itself.
4. **Almost none of it was wrong code.** One defect from the agent's own cleanup was found by Farhan's hand test and fixed in seven minutes, before anything was pushed.
5. **Farhan ended the conversations and the agent ended most of the waits.** Only one episode ended with a question about how long something was taking. Last time five did.

---

# How the waste was measured

The measure is the one from the first report: time, read from the transcripts.

1. An episode starts when the agent begins something that later turns out to be a wait on a broken setup, a retry or a redo. It ends when the work is back where it would have been.
2. "Elapsed" is the length of the episode. Other useful work sometimes went on in parallel.
3. "Lost" is an estimate of how much sooner the day would have ended without the episode. It is the elapsed time minus the part that was needed anyway.

A conversation about scope counts as an episode when it ends by taking back what an issue said. Part of such a conversation is design that had to happen at some point, which is why its "lost" figure is much smaller than its "elapsed" figure.

---

# Every episode

| When | What happened | Elapsed | Lost | What ended it |
|---|---|---|---|---|
| Wed 23:14 to 23:24 | A fix for an old stack overflow in blue was started, test first | 10 min | 8 min | Farhan: "given we'll be dropping the graphml format, I don't think this is worth it" |
| Wed 23:53 to Thu 00:13 | A rerun of the comparison ran into a ten-minute limit and was killed with no output. It was restarted and then stopped | 20 min | 17 min | Farhan: "the run shouldn't take 10 minutes". Five minutes later the agent stopped the second run itself |
| Thu 09:04 to 09:15 | The cluster on the server had been killed for lack of memory | 11 min | 11 min | The agent's check before the release found it. Restarted by the documented procedure |
| Thu 18:12 to 18:16 | A watcher matched its own command line and kept watching a build that had finished | 4 min | 4 min | The agent noticed |
| Thu 22:17 to 22:22 | Farhan's hand test of the viewer went to the dev environment, which was scaled to zero | 5 min | 5 min | Farhan pointed the viewer at QA |
| Thu 22:58 to Fri 00:06 | The scope of #635. Three proposals by the agent, each taken back | 68 min | 25 min | Farhan, three times |
| Fri 18:10 to 18:38 | The scope of #636, which rested on something the recipe does not say | 28 min | 10 min | Farhan: "from where in the report/recipe did that come?" |
| Fri 20:10 to 20:17 | A defect from the agent's own cleanup, found in the viewer | 7 min | 7 min | Farhan's hand test found it and the agent fixed it |
| Fri 20:40 to 21:02 | QA was deployed before the Maven plugin was released. The smoke test timed out three times | 22 min | 18 min | The agent read the plugin's error after the second timeout and understood it after the third |
| Fri 23:37 to 23:52 | An explanation of two fixes that Farhan could not follow, given again | 15 min | 8 min | Farhan: "the trim is fine / for a, fix hte bug so that the wrong suite isn't reported" |
| All week | Small slips, a few minutes each, listed below | 30 min | 25 min | The next check |
| **Total** | | **3.7 h** | **2.3 h** | |

| Day | Hours in sittings | Minutes in episodes |
|---|---|---|
| Tue 8 Dec | 1.7 | 6 |
| Wed 9 Dec | 2.3 | 34 |
| Thu 10 Dec | 4.6 | 93 |
| Fri 11 Dec | 7.4 | 78 |
| Sat 12 Dec | 4.4 | 9 |

A day runs to 05:00 the next morning, so Friday 00:06 belongs to Thursday.

Saturday is the day the new implementation was finished, the model file was switched, the old implementation was deleted and two releases went to QA. It has nine minutes of slips.

---

# The four that mattered

## Thursday 22:58: what is this issue for?

The issue had been written on Tuesday from the recipe's step 6, which says to find the tests written in terms of the thing being replaced and rewrite them in neutral terms. Its title was "Uncouple graphml specs from graphml-specific wording".

The agent read it as written. It listed five kinds of coupling to graphml in the specs: raw XML, section names, file paths, goal names and service objects. Farhan stopped it there with the longest prompt of the week, which begins:

> OK, I think either the recipe captured it incorrectly or the issue was created incorrectly.
> We're doing the same thing as the asciidoctor to markdown.
> So we can't expect to replace graphml everywhere.

The agent sent a subagent to read the first report and came back with the answer to Farhan's "either, or". It was both:

> the recipe's step 6 checklist says "rewrite them in neutral terms", but what #44 actually did was replace whole documents embedded in text blocks with small tables. #635 took the checklist wording literally.

Two more proposals followed and were taken back.

1. At 23:39 the agent applied Farhan's new naming pattern to all eight existing Maven goals. Farhan: "We don't need to rename the existing graphml goals just as we didn't have to rename the asciidoctor ones".
2. At 23:51 the agent listed seven places where blue and green would need to be told apart. Farhan: "Nothing that you've listed indicates that we have anything to do for this issue with the one exception being the service name itself".

At 00:01 the issue had three items: rename two libraries and two services, turn 39 blocks of raw graphml into tables, and show that the tests can fail.

Most of the 68 minutes was needed. The naming pattern for goals, the two new service names and the decision that green lives inside the existing projects all came out of this conversation and held for the rest of the week. The estimate of 25 minutes lost is the three proposals.

Each proposal did more than the first migration had done. Each correction from Farhan was the same sentence in different words: do what we did last time.

## Friday 18:10: where did that come from?

On Tuesday night, asked to apply the recipe to the four new issues, the agent had rewritten #636 around the code that "bypasses the seam". On Friday afternoon Farhan could not tell that issue apart from its neighbours and asked where the idea was from. The agent checked and answered:

> The recipe doesn't say it. I extrapolated it.

The recipe has a section about applying it to the next migration. That section is about a different model, the one the tests are generated from. The agent had read it on Tuesday as if it were about the graph model.

Farhan then wrote down what each step is for. This prompt is now the definition in the umbrella issue:

> 635 is about both co-existing, 636 is about ensuring new code creation doesn't require altering the existing code, just adding new on top, 638 is adding new on top, 637 is deleting old

No code had been written for the wrong scope, so the cost was 28 minutes of conversation and an issue retitled twice. The gain was a step the recipe does not have. Farhan added: "part of 636 is also deleting unnecessary code so that 638 doesn't think it needs to match that". Two hours later #636 deleted flags, labels and drawing data, and green never had to copy them.

## Friday 20:40: three timeouts with a healthy cluster

[Environments, CI and releases](environments-and-releases#the-release-that-ran-in-the-wrong-order) has the timeline. QA was deployed before the Maven plugin that runs the smoke test was released, and the released plugin still asked for a renamed service under its old name.

Two things are worth adding here.

1. The agent treated the first timeout as a slow start and ran the same test again. Six minutes were needed to find out that something was wrong. The next twelve went into a retry and a guess.
2. Nobody asked how long it was taking, because Farhan was away. The agent found the cause on its own, 19 minutes after the first run started. Last time an episode like this one ended when Farhan asked why it was taking so long.

## Wednesday 23:53: an expectation taken from a run that had failed early

The first run of the comparison took one minute, well inside what the agent had announced: "I expect about 3 minutes and will flag it if it passes 6." It reported 153 identical results and one crash.

The agent removed the inputs that caused the crash and ran the rest again, expecting another minute. Ten minutes later the command was killed by the ten-minute limit the agent had put on it, without having printed anything:

> This rerun should have taken about a minute like the first one, but it's past 10 minutes.

The first run had been fast because it crashed before the slow part. The slow part regenerates every suite once for every file, 133 times 133.

The agent restarted the run in the background. Two minutes later Farhan wrote: "the run shouldn't take 10 minutes, I don't remember any run taking that long so I'd check every minute to see if it's done". Five minutes after that the agent ended it:

> That run will clearly take well over your 10 minutes: the old markdown phase alone is past 7, and the new side repeats it. I'm stopping it.

A version that skipped the slow part ran in 79 seconds and showed no difference.

From that prompt on, background jobs were watched once a minute, and the agent stated the expected duration first. The transcripts have 46 such watches.

---

# The small slips

Each of these cost a few minutes or less and was caught by the next check.

1. The GitHub API was unreachable three times on Tuesday. Retried.
2. An edit of the umbrella issue dropped a list. Farhan saw it: "check 484, I think the list got dropped". Restored in a minute.
3. The four step issues were written without the recipe's steps, and were edited ten minutes later when Farhan asked.
4. A search wrapper skipped the sub-repositories twice, and once made an exit check fail.
5. A watcher was armed with the wrong process id.
6. Two scripted edits failed their own assertions and were corrected. The assertions are why they cost nothing.
7. A probe of a removed route went to the wrong address, and the agent discarded its own result.
8. Friday's comparison died after 29 seconds on the stack overflow that had been found on Wednesday and left unfixed.
9. A push that only changed the chart did not start the ops CI.
10. A raw NUL byte was copied into a new Java file.
11. A version-number expression also overwrote three plugins' own versions. Restored.
12. A script stopped because it expected six replacements and found eight.
13. A regeneration ran without one argument and put files in the wrong folder. The expected number of deletions exposed it.
14. A text-wrapping step split documentation tags across lines.
15. Farhan restarted VS Code by accident twice. The background jobs kept running and the watchers were started again.

---

# Counts of trial and error

| Measure | Markdown migration | This migration |
|---|---|---|
| Local test runs that ended red | 61 of 202 | 12 of 65, of which 11 on purpose |
| CI runs not green on the first attempt | 10 of 101 | 0 of 74 |
| Revert commits | 2 | 0 |
| Times Farhan interrupted the agent | 19 | 4 |
| Tool calls Farhan rejected | 7 | 1 |
| Course corrections by Farhan | about 15 | about 10 |
| Episodes ended by Farhan asking about time | 5 | 1 |
| Runs against an environment in the wrong state | 6 | 4, in two episodes |
| Regressions that reached a release | 1 | 0 found so far |
| Releases rolled back | 0 | 0 |

The first report gave 68 red runs of 236. [The method page](method#corrections-to-the-first-report) explains why this table says 61 of 202.

---

# What git shows

Very little.

| Trace in git | Size |
|---|---|
| An issue that built something and a later issue that removed it | None. The two halves of #638 added 19,614 lines and removed 23 |
| Commits after an issue's first push in a repository | #634 has three commits in core, svc, specs and cli, one for each of its three stages. #638 has two, one for each half |
| The model file | Cleaned on Friday (11,268 lines removed), converted on Saturday, renumbered ninety minutes later |
| Fix commits, revert commits | None |

1. The renumbering of the model file was not a mistake. The viewer assigns ids by position when it saves, so the converted file was brought to the same numbering once, before Farhan's first edit could do it as a side effect.
2. As last time, what git does not show is larger: the two green defects fixed before the first commit, the legend entry removed and put back before the push, and every amended commit.

---

# What went right the first time

1. **The deletion.** Blue was removed from five repositories in 24 minutes without a prompt. Every regeneration matched the number of deletions that the agent had stated beforehand, except one, which exposed a slip. No test run was red and all four CI runs were green.
2. **Green.** Thirty-one twin tests went from a compile error to green in seven minutes on Friday, and thirty-six went from red to green in six minutes on Saturday.
3. **The renames.** About 340 files in seven repositories, with a dependency between two repositories that would have failed a CI run. The agent saw it before pushing.
4. **CI and releases.** 74 runs, none red. Six cycles, none rolled back.
5. **The model file.** One conversion, and the fifteen spec files generated from it came back byte for byte.

---

# What the episodes have in common

1. **The expensive misunderstandings were about words, not code.** "Uncouple", "neutral terms" and "seam" each meant more to the agent than Farhan intended. In each case the agent's reading added work and Farhan's reading was "the same as last time". An issue written in the vocabulary of the first migration's actions (convert the embedded inputs to tables, copy, twin, delete) would have left less to read into.
2. **A recipe is read literally.** The agent applied a section about another migration to this one, and applied one sentence of a checklist more broadly than the work it summarised. The recipe was written by an agent for an agent, and it still needed a person to say what it had meant.
3. **A time limit works when the agent can look.** The expectation was stated before nearly every job. It failed twice: once in a foreground command that could not be watched, and once when each retry of a smoke test was a new job with a new clock.
4. **The check before a run looks at the server.** Both runs against a wrong environment had a healthy cluster and a client that pointed at the wrong thing or knew the wrong name.
5. **Waiting for the human is still a cost and still not counted.** Inside the sittings the agent waited four times for an answer, between 15 and 23 minutes each. The longest gap of the week, from Thursday 10:00 to 17:20, began when the agent had finished everything it had been told to do.

[The recipe, reviewed](recipe-review) turns these into changes to the recipe.
