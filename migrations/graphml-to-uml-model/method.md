---
title: GraphML to UML Migration - How the Numbers Were Collected
---

* TOC
{:toc}

---

# Who wrote this report

Claude wrote this report at Farhan's request on the evening of 12 December 2026, straight after the last push.

The migration was done by Claude in four other sessions. The session that wrote this report did none of that work. It had written the first report five days earlier, so it could repeat that report's method with that report's own scripts. Everything here was read from the record. The quotes are verbatim and the times are given, so a reader can check any claim against the transcripts.

---

# The three sources

1. **Session transcripts.** Claude Code writes one JSONL file per session with every prompt, every model message, every tool call and its result, each with a timestamp. Four sessions between 8 and 12 December belong to this work, with two subagent runs inside them. Other sessions in the same folder were left out, among them the one in which both reports were written.
2. **Git history.** Seven repositories, compared between the last commit on 7 December, which is where the first report ends, and the last commit on 12 December: 261 commits, of which 193 were made by the release workflows.
3. **GitHub.** The umbrella issue, its five step issues and the issues that were retitled, closed or created while the backlog was reviewed, with their comments and timestamps. The 74 workflow runs of the five repositories that have CI, and the logs of the last run of each module.

The cost figures come from the usage counter that Claude Code writes into each session's transcript.

---

# Definitions

Where nothing else is said, a term means what it meant in the [first report][m1].

## Time

| Term | Definition |
|---|---|
| Time of day | Eastern Standard Time, as logged, to the minute |
| Day | 05:00 to 05:00, so that work after midnight counts with the evening it belongs to |
| Sitting | A stretch of events, in any session, with no gap longer than 30 minutes. There were 13 |
| Session hours | The sum of the sittings: 20.5 hours. The first report used the time from the first to the last event of each day, which would give 38.7 hours here |
| Agent running tools | The sum of all gaps between consecutive tool events that are shorter than five minutes: 11.7 hours |
| Human at the keyboard | Blocks of prompts with less than 10 minutes between them (5.1 hours) or less than 15 minutes (7.4 hours), with one minute added for each block |
| Time worked on an issue | Read from the transcript: from the first prompt about the issue to the point where it was closed or the session moved on |
| Stretch without human input | From one prompt or answer by Farhan to the next, while the agent was working |

Session hours changed because of Thursday. The agent finished at 10:00, and Farhan's next prompt came at 17:20. Counted from the first to the last event, that day is 15 hours long. Counted in sittings, it is 4.6 hours.

## Prompts and other input

1. A prompt is a message typed by Farhan. This report includes the 15 prompts that were typed while the agent was still working. The transcript stores those as a different kind of record, and the first report did not read that record.
2. An answer to a multiple-choice question from the agent is human input and not a prompt. There were three such dialogs with six questions. Five answers were a choice and one was a typed sentence of 27 words, which is not in the word count. The first migration had two such dialogs, and its report does not mention them.
3. Tool results, system messages, interruptions and rejected tool calls are not prompts. Text that the editor adds to a message was removed before counting.
4. Words are counted by splitting on white space.
5. An approval is a prompt that starts with "yes", "ok", "continue", "start", "commit", "push" or "close". There were 40. With the longer list of opening words that the first report's script used there were 42. A question is a prompt that contains a question mark.

## Tests and CI

1. A local test run is a Maven command typed by the agent, in command position, with a phase or goal that runs tests and without a flag that skips them. There were 65. Commands that only compile are counted separately: 19.
2. The outcome was read from the output of the command or of the background job. For ten runs whose output went to a log file, it was read from the agent's next message. All 65 outcomes are known.
3. A red run is "on purpose" when the agent announced the failure before it ran the command: a spec ahead of its code, or a deliberate break.
4. The duration is the time between the tool call and its result. The median of 27 seconds is over the 35 runs in the foreground. The 30 background runs were the slow ones and are not in the median.
5. CI runs were listed with `gh run list` for each repository. "Green on the first attempt" means the run concluded with success and was not re-run. A collision is two runs at the same time in the environment that the integration tests share. There was none.
6. Test counts per module are the counts reported by the last local or CI run of that module. The counts for 7 December were checked against the log of that day's last CI run of the core repository and against the test classes in that day's commits.
7. A release cycle runs from the start of its first release workflow to the passing smoke test on QA.

## Lines

The net change compares two commits in each repository:

```
git diff --numstat --no-renames <last commit on 7 Dec>..<last commit on 12 Dec>
git diff --numstat -M50%        <last commit on 7 Dec>..<last commit on 12 Dec>
```

1. The first form counts whole files. A renamed file is one file removed and one added.
2. The second form lets git pair a removed file with an added file that is at least half the same, and counts only the lines that differ.
3. The gross change, the numbers per day and the numbers per issue add up the commits one by one with `git log --numstat -M50%`. The automated release commits are left out.
4. Binary files count as no lines. The size of the code base counts the lines of text files only.
5. A commit belongs to an issue when its message is the issue's title or names the issue. The 18 commits that only moved the projects to newly released plugin versions belong to no issue. In the table by phase they are counted with the phase in which they were made.

Each file falls into one kind, decided by its path. The rules are the first report's, with one addition: the graph model file now lives in the folder `src/test/resources/uml/` of the specs repository, and that folder counts as "Graph model file" as well.

The whole-file count was split by what happened to each file. Every file that git pairs in the second form went into one of three groups.

| Group | Rule |
|---|---|
| Moved to a renamed project | The new path is the old path with the new name of the project in it |
| A green file paired with a deleted blue file | The new path has the green name in it and the old path has graphml in it |
| Other pairs | Everything else that git pairs |

Of the 321 files in the first group, 234 are identical to their originals. The other 87 differ from them by 244 added and 268 removed lines in total.

## Waste

1. The episodes were found by reading the transcripts for waits, retries, wrong diagnoses and corrections, as in the first report.
2. A conversation about the scope of an issue counts as an episode when it ends by taking back what the issue said.
3. "Elapsed" is the time from the start of an episode to the point where the work was back on track.
4. "Lost" is elapsed time minus the part that would have been needed anyway. It is a judgement.

## The recipe review

1. For each of the 29 steps the transcripts were read at the point where the step applies. The evidence line names what was found there.
2. A step is "followed" when what it asks for was done, even if late or after a reminder from Farhan. It is "partly followed" when its sentence has two halves and one was done.
3. Where the recipe's wording and the first migration's practice differ, the answer goes by the wording, and the difference is listed.
4. The count of sixteen differences includes five things the recipe has no step for.

---

# Corrections to the first report

The first report's numbers were collected again with its own scripts, to make sure that the two columns of the scorecard are measured the same way. Five of them changed. The pages of the first report have not been edited.

| No. | Number | As published | Corrected | What was wrong |
|---|---|---|---|---|
| 1 | Prompts and words typed | 366 prompts, 9,412 words, median 14 words | 397 prompts, 10,108 words, median 15 words | 31 prompts that Farhan typed while the agent was working are stored as a different kind of record and were not read |
| 2 | Longest stretch without a prompt, and the most tool calls after one prompt | 76 minutes on Monday, and 360 tool calls | 54 minutes on Saturday, and 247 tool calls | One of those 31 prompts, "how far did you get?", lies inside Monday's 76 minutes and splits them into 34 and 42. The longest stretch of the week is then one on Saturday, most of which was a wait for a slow run |
| 3 | Local test runs | 236 runs, of which 68 red and 30 with an unknown outcome. Median 29 seconds over 193 foreground runs, 82% of them within a minute | 202 runs, of which 61 red and 18 unknown. Median 30 seconds over 159 foreground runs, 81% within a minute | The count took in 19 commands that only compiled, 10 that skipped the tests, and 5 that only wrote a Maven command into a script |
| 4 | Prompts that start with an approval | 108, defined by seven opening words | 110 by the words the script counted, 98 by the seven words | The script counted more opening words than the method page names, among them "sure", "go ahead", "do it" and "sounds good". Both figures gain two prompts from the first correction |
| 5 | Tests in the modules on 7 December | 864 in 13 modules | 881 in 14 modules | The Cucumber grammar module ran 109 tests, not 104. Six unit tests of one service module and the six tests of the release plugin were not listed |

One more number is not wrong and is measured differently here. The first report gives 38.0 session hours, from the first to the last event of each day. In sittings the same week is 34.9 hours. This report uses 34.9 wherever it compares the two migrations.

None of the corrections changes a conclusion of the first report. The two that touch its recipe are the second and the third. The longest stretch of unattended work was 54 minutes and not 76, and there were 202 local test runs and not 236. The share of red runs is the same, three in ten.

---

# What is approximate

1. **The waste figures** depend on where an episode is taken to start and end, and "lost" is a judgement made by the same kind of agent that caused the waste. Episodes of a minute or two may be missing.
2. **The answers in the recipe review** are a judgement as well. The six steps marked "partly" could each be argued towards one of the other answers. The evidence is given so that a reader can.
3. **"No regression found"** is a statement made a few hours after the last release.
4. **Farhan's time at the keyboard** is an estimate from the gaps between prompts. It cannot see reading and thinking that happened away from the keyboard.
5. **The kinds of file** are decided by path alone.
6. **The cost** is what the same usage would have cost at API list prices. The sessions ran under a subscription.
7. **Model turns and tokens** include the reasoning the model did between tool calls.
8. **Issue links** point to a repository that may not be public.

Five errors were found while this report was being written, and the pages were corrected.

1. A first count of the local test runs took in commands that only compiled. That is the error that led to the third correction above.
2. The restated count of red runs in the first migration was first given as 48. That number came from a stricter reading of the output than the first report had used. With the first report's own rule it is 61.
3. The restated longest stretch without a prompt in the first migration was first given as 42 minutes. That is what is left of Monday's stretch. The longest of that week is 54 minutes, on Saturday.
4. The first report's count of approvals was first called impossible to reproduce. It can be reproduced, with a longer list of opening words than its method page gives.
5. The files that moved to a renamed project were first described as unchanged. 87 of the 321 differ slightly from their originals.

---

# How to repeat it

1. Note the last commit of each repository before the work starts.
2. Keep the session transcripts. Keep the scripts as well: this time the first report's scripts had to be recovered from the transcript of the session that wrote them.
3. At the end, run the two `git diff` commands above for each repository and classify the files by the path rules.
4. List the CI runs of the period with `gh run list` and count the runs that were not a first-attempt success.
5. From the transcripts, extract the prompts, including those typed while the agent was working, the answers to the agent's questions, and the tool calls with their timestamps, commands and results.
6. Read the transcripts for episodes, mark the 29 steps and fill in [the scorecard][score].

The end points for this report:

| Repository | End of 7 December | End of 12 December |
|---|---|---|
| sheep-dog-main | d8358b4 | 9437aba |
| sheep-dog-core | be215f3f | b5dac9c6 |
| sheep-dog-svc | 1cd0dcd | 6493a084 |
| sheep-dog-cli | 30df1f1 | a28d8e6 |
| sheep-dog-ide | cf3af5f2 | 0cc14f8a |
| sheep-dog-ops | 36b93b9 | 06426cb |
| sheep-dog-specs | 6fa4b8b | d6d0123 |

[m1]: ../adoc-to-md-markup/method
[score]: recipe-review#the-scorecard
