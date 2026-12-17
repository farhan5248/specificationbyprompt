---
title: EMF UML to Markdown UML Migration - How the Numbers Were Collected
---

* TOC
{:toc}

---

# Who wrote this report

Claude wrote this report at Farhan's request on 17 December 2026. The request came about an hour after the last step issue of the migration was closed.

The migration was done by Claude in four sessions. One of them is the session that wrote this report, and that is new. The first two reports were written by a session that had done none of the work. This time the same session, which had written both earlier reports, also planned the migration on Sunday night: it read the recipe and the review, surveyed the code and wrote the issues. It did none of the work after that.

Two things follow. The method and the scripts are the ones of the first two reports, so the numbers can be compared. And where the report judges the plan, the judge wrote the plan. [The recipe, reviewed](recipe-review) says where that matters.

Everything here was read from the record. The quotes are verbatim and the times are given, so a reader can check any claim against the transcripts.

---

# The three sources

1. **Session transcripts.** Claude Code writes one JSONL file per session with every prompt, every model message, every tool call and its result, each with a timestamp. Four sessions between 13 and 17 December belong to this work, with two subagent runs inside them. Two of the four were read only in part, which the next section explains.
2. **Git history.** Seven repositories, compared between the last commit on 12 December, which is where the second report ends, and the last commit of the migration on 17 December: 203 commits, of which 149 were made by the release workflows.
3. **GitHub.** The umbrella issue, its seven step issues and the issues that were closed, created or rewritten for the plan, with their comments and timestamps. The 60 workflow runs of the five repositories that have CI, and the logs of the runs that the test counts are taken from.

The cost figures come from the usage records that Claude Code writes into each session's transcript.

---

# What is different from the second report

1. **Two sessions were cut.** The planning session is counted from Sunday 17:32 to 23:53. Everything it did later is the writing of reports. The session that built green went on to the next issues after the migration, and is counted up to Thursday 10:49, when it had closed the last step issue and reported.
2. **The repositories were changing while the report was written.** Another session had started on the renames that follow the migration. Every number from git was therefore read from fixed commits, which are listed at the end of this page, and no working tree was used.
3. **The cost of the two cut sessions was computed, not read.** The counter in a transcript covers the whole session. For the two cut sessions the tokens logged for each model turn inside the window were priced at the rates that reproduce the counters of the two complete sessions.
4. **One kind of file is back.** The first report had a kind for the parser code that Xtext generates. The second did not need it, because no grammar changed. This migration added a grammar, and 17,145 lines of that kind.
5. **No number of the first two reports was found to be wrong this time.** Two statements of the second report can be brought up to date. It said that no regression had been found within hours of its last release. A day and a half later the baseline of this migration regenerated every test from that release, and no file changed. And the model file that the second migration produced held five states twice, which nobody had noticed and which changed no generated file.

---

# Definitions

Where nothing else is said, a term means what it meant in the [first report][m1] and the [second][m2].

## Time

| Term | Definition |
|---|---|
| Time of day | Eastern Standard Time, as logged, to the minute |
| Day | 05:00 to 05:00. No work crossed midnight this time |
| Sitting | A stretch of events, in any session, with no gap longer than 30 minutes. There were 9 |
| Session hours | The sum of the sittings: 20.4 hours. From the first to the last event of each day it would be 37.1 hours |
| Agent running tools | The sum of all gaps between consecutive tool events that are shorter than five minutes: 11.8 hours |
| Human at the keyboard | Blocks of prompts with less than 10 minutes between them (5.5 hours in 47 blocks) or less than 15 minutes (8.9 hours in 30 blocks), with one minute added for each block |
| Time worked on an issue | Read from the transcript: from the first prompt about the issue to the point where it was closed or the session moved on |
| Stretch without human input | From one prompt or answer by Farhan to the next, while the agent was working |

Two sessions ran side by side for half an hour on Monday morning. A sitting takes the events of all sessions together, so that half hour is counted once. The times worked on each issue count it twice, which is why they add up to 27 minutes more than the sittings.

## Prompts and other input

1. A prompt is a message typed by Farhan, including the 4 that were typed while the agent was still working.
2. Text that Farhan pasted into a prompt counts as typed. Three prompts carry an excerpt of the sample that was under review, 302 words in all.
3. An answer to a multiple-choice question from the agent is human input and not a prompt. There was one such dialog with one question, answered in 71 words of free text, which are not in the word count.
4. Two comments that Farhan wrote on the umbrella issue on GitHub, 75 words in all, are not prompts either. They are the only input of the migration that the transcripts do not hold.
5. Tool results, system messages and interruptions are not prompts. Text that the editor adds to a message was removed before counting.
6. Words are counted by splitting on white space.
7. An approval is a prompt that starts with "yes", "ok", "continue", "start", "commit", "push" or "close". There were 32. A question is a prompt that contains a question mark. There were 42.
8. The agent "named the recipe" in a message when the visible text of the message contains the word. The model's reasoning between messages is not counted.

## Tests and CI

1. A local test run is a Maven command typed by the agent, in command position, with a phase or goal that runs tests and without a flag that skips them. There were 61. Commands that only compile are counted separately: 20.
2. Three calls of a script that builds eight modules on Thursday are not in the 61, and neither are about 35 Maven commands that convert files and run no test.
3. The outcome was read from the output of the command or of the background job. All 61 outcomes are known.
4. A red run is "on purpose" when the agent announced the failure before it ran the command: a spec ahead of its code, or a deliberate break.
5. The duration is the time between the tool call and its result. The median of 24 seconds is over the 42 runs in the foreground. The 19 background runs were the slow ones and are not in the median.
6. CI runs were listed with `gh run list` for each repository. "Green on the first attempt" means the run concluded with success and was not re-run. A collision is two runs at the same time in the environment that the integration tests share. There was none.
7. Test counts per module for 12 December are those of the second report. The other two columns were read from CI logs: the runs of Wednesday at 20:42, when blue and green both existed, and the last run of each repository. The six tests of one plugin are in no log. Its test classes did not change, and the count of the second report was kept.
8. A release cycle runs from the start of its first release workflow to the passing smoke test on QA. There were four. The two releases that were not deployed are counted as releases and not as cycles.
9. A watch job is a call of the tool that looks at a background job at a fixed interval. There were 54.
10. A ten-second check "by name" is a message in which the agent calls the look at a cluster by that name before a command that goes to the cluster. There were 17.

## Lines

The net change compares two commits in each repository:

```
git diff --numstat --no-renames <last commit on 12 Dec>..<last commit of the migration>
git diff --numstat -M50%        <last commit on 12 Dec>..<last commit of the migration>
```

1. The first form counts whole files. A file that was deleted in blue and added again in green is one file removed and one added.
2. The second form lets git pair a removed file with an added file that is at least half the same, and counts only the lines that differ.
3. The gross change, the numbers per day and the numbers per issue add up the commits one by one with `git log --numstat -M50%`. The automated release commits are left out.
4. Binary files count as no lines. The size of the code base counts the lines of text files only.
5. A commit belongs to an issue when its message is the issue's title or names the issue. Seven commits belong to no issue: six that moved the projects to newly released plugin versions, and one rule in the process documentation.

Each file falls into one kind, decided by its path. The rules are those of the first two reports, with two additions. The model file in its new form, a `.uml.md` file in the same folder of the specs repository, counts as "Graph model file". The three real model files that the grammar's tests read and write back are in a test folder and count as hand-written test code, 4,418 lines of it.

The whole-file count was split by what happened to each file.

| Group | Rule | Files |
|---|---|---|
| A green file paired with a deleted blue file | Git pairs the two in the second form | 508 pairs |
| Added, no counterpart | Added, and paired with nothing | 233 |
| Deleted, no counterpart | Deleted, and paired with nothing | 155 |
| Changed in place | The same path before and after | 182 |

No pair is identical. Inside the 508 pairs 5,987 added and 5,428 removed lines differ.

A test case in a spec file is a heading of that kind outside a text block. Some specs hold whole spec files inside text blocks, and the issues of this migration counted the headings in those as well. That is why an issue says 111 test cases where this report says 74.

## Waste

1. The episodes were found by reading the transcripts for waits, retries, wrong diagnoses and corrections, as in the first two reports.
2. A conversation about the scope of an issue counts as an episode when it ends by taking back what the issue said.
3. A choice that the agent made, put up for review and then reversed counts from the question to the amended commit.
4. "Elapsed" is the time from the start of an episode to the point where the work was back on track.
5. "Lost" is elapsed time minus the part that would have been needed anyway. It is a judgement.

## The recipe review

1. For each of the 29 steps the transcripts were read at the point where the step applies. The evidence line names what was found there.
2. A step is "followed" when what it asks for was done, even if late or after a reminder from Farhan. It is "partly followed" when its sentence has two halves and one was done.
3. The answer goes by the recipe's wording, with one exception. Step 6 is answered by the wording that the second review proposed, because the plan of this migration was written from that wording. The page gives the other answer as well.
4. The count of eighteen differences includes three things the recipe has no step for.
5. A proposal of the second review counts as applied when an issue of this migration carries it and the work went that way.

---

# What is approximate

1. **The waste figures** depend on where an episode is taken to start and end, and "lost" is a judgement made by the same kind of agent that caused the waste. Episodes of a minute or two may be missing.
2. **The answers in the recipe review** are a judgement, made by the session that planned the work. The seven steps marked "partly" could each be argued towards another answer, and so could four of the steps marked "followed": 2, 21, 25 and 28. The evidence is given so that a reader can.
3. **"No regression found"** is a statement made a few hours after the last release.
4. **Farhan's time at the keyboard** is an estimate from the gaps between prompts. It cannot see reading and thinking that happened away from the keyboard, or what Farhan did during the five hand tests of the graph viewer.
5. **The kinds of file** are decided by path alone.
6. **The cost** is what the same usage would have cost at API list prices. The sessions ran under a subscription. For the two cut sessions it is computed: about 220 US dollars come out of the logged tokens, and about 235 after raising them by the gap between logged tokens and counter that the two complete sessions show.
7. **The time the model spent generating** is an estimate of about 7 hours, from the output tokens and the rate of a session whose counter records it.
8. **Model turns and tokens** include the reasoning the model did between tool calls.
9. **Issue links** point to a repository that may not be public.

Nine errors were found while this report was being written, and the pages were corrected.

1. The share of the new grammar project in the lines added to one repository was first given as 22,634. Its parts add up to 24,160.
2. The lines added by the commits that deleted blue were first given as 185. The list of commits gives 301.
3. The new model class of the State Machine was first said to differ from the blue class in 339 lines. That compared it with the blue class of 12 December. Against the blue class on the day of the copy it is 144.
4. The drop from 69 to 63 step-object files was first explained by twins that name a directory. Git shows seven files deleted and one added.
5. Wednesday's conversion of the model file was first described as the product converting its own model. It was a throwaway script, and its result was read and written back by green.
6. One slip was no slip. A build file that was switched after the last release was first listed as a consumer found late. The transcript shows that the agent had planned it that way.
7. The agent's messages that name the recipe with a step number were first counted as 21. There are 14.
8. A build of the viewer was first said to fail on two log lines. There were three.
9. Tuesday's exchange about the order of the transitions was first given as one exchange at 22:14. There were two, at 21:36 and at 22:14.

---

# How to repeat it

1. Note the last commit of each repository before the work starts.
2. Keep the session transcripts. Keep the scripts as well: they were recovered from a transcript again this time, and are still kept nowhere else.
3. If a session goes on to other work, note the time at which the migration ended in it.
4. At the end, run the two `git diff` commands above for each repository and classify the files by the path rules.
5. List the CI runs of the period with `gh run list` and count the runs that were not a first-attempt success.
6. From the transcripts, extract the prompts, including those typed while the agent was working, the answers to the agent's questions, and the tool calls with their timestamps, commands and results.
7. Read the transcripts for episodes, mark the 29 steps and fill in [the scorecard][score].
8. Have the report written by a session that did not plan the work.

The end points for this report:

| Repository | End of 12 December | End of the migration, 17 December |
|---|---|---|
| sheep-dog-main | 9437aba | b6522d7 |
| sheep-dog-core | b5dac9c6 | 16e2403b |
| sheep-dog-svc | 6493a084 | 2e9b4b9e |
| sheep-dog-cli | a28d8e6 | 262ccb9 |
| sheep-dog-ide | 0cc14f8a | e105f6cc |
| sheep-dog-ops | 06426cb | 6d696d8 |
| sheep-dog-specs | d6d0123 | 6f9e52b |

[m1]: ../adoc-to-md-markup/method
[m2]: ../graphml-to-uml-model/method
[score]: recipe-review#the-scorecard
