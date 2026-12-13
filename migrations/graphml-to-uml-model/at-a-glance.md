---
title: GraphML to UML Migration - The Week in Numbers
---

* TOC
{:toc}

---

# The short version

1. **It took five calendar days and 20.5 hours of sessions.** Three and a half days were preparation. The new implementation was built, switched to and the old one deleted in the last 23 hours.
2. **Farhan typed 3,346 words in 131 prompts** and wrote no Java, TypeScript or build code. Half of the prompts were 11 words or shorter.
3. **The code base shrank by 9%.** 47,226 lines were added and 70,561 removed when files are counted whole. About 22,500 lines on each side are files that moved to a renamed project almost unchanged, and with moved and copied files paired the change is 14,873 lines added and 38,208 removed.
4. **All 74 CI runs were green on the first attempt** and all six release cycles reached QA. One of the six ran its steps in the wrong order and lost 22 minutes to a smoke test that could not pass yet.
5. **About 3.7 of the 20.5 session hours went into waiting, retries and rework.** The two largest episodes were not waits on a machine. They were conversations about what an issue was supposed to mean.
6. **The recipe from the first migration was followed in 20 of its 29 steps,** partly in six and not in two. One step did not apply.

The rest of this page gives the numbers behind each statement. Days are counted from 05:00 to 05:00, so that work after midnight belongs to the evening it started in.

<img src="images/effort-per-day.svg" alt="Four small column charts for 8 to 12 December: prompts typed by the human (131), agent tool calls (2,269), local Maven test runs (65) and CI runs (74)" style="width:100%;height:auto">

---

# How long it took

| Day | First to last event | In sittings | Agent running tools | Main work |
|---|---|---|---|---|
| Tue 8 Dec | 21:19 to 23:02 | 1.7 h | 0.6 h | Reviewing the open issues, the umbrella issue, four step issues |
| Wed 9 Dec | 18:34 to 01:02 | 2.3 h | 1.7 h | A baseline on the old system, comparing the two graphml models, merging them |
| Thu 10 Dec | 09:03 to 00:06 | 4.6 h | 2.3 h | Three releases, a service and a library removed, the scope of the next step |
| Fri 11 Dec | 16:10 to 00:22 | 7.4 h | 4.2 h | Renames, test inputs as tables, the seam cleaned up, a release, the new implementation for the pipeline |
| Sat 12 Dec | 13:00 to 20:17 | 4.4 h | 2.8 h | The new implementation for the editor, two releases, the cutover, the deletion |
| **Total** | | **20.5 h** | **11.7 h** | |

1. A sitting is a stretch of session time with no gap longer than 30 minutes. There were 13 of them. The first report gave the time from the first to the last event of each day instead. That measure would say 38.7 hours here, and nearly half of that is gaps of several hours, so this report uses sittings and [restates the first report][9] the same way: 34.9 hours.
2. The agent was "running tools" whenever two consecutive tool calls were less than five minutes apart. The remaining session time was Farhan reading, deciding and typing, the model thinking, and both of them waiting for builds that ran in the background.
3. From the first prompt about the new implementation on Friday at 21:23 to the closing of the umbrella issue on Saturday at 20:16 is 23 hours of calendar time and 7.4 hours of sessions.
4. Four sessions were used, one after the other. Two of them were busy at the same moment for four minutes of the week.

---

# How little the human had to do

| Measure | Value |
|---|---|
| Prompts typed | 131, of which 15 were typed while the agent was working |
| Words typed | 3,346 (18,834 characters) |
| Median prompt | 11 words |
| 90% of prompts are at most | 72 words |
| Longest prompt | 156 words |
| Multiple-choice dialogs from the agent that Farhan answered | 3, with 6 questions |
| Prompts that start with an approval ("yes", "ok", "continue", "start", "commit", "push", "close") | 40 |
| Prompts that contain a question | 32 |
| Times Farhan interrupted the agent | 4 |
| Agent tool calls per prompt | 17.3 on average, 4 at the median, 190 at the most |

1. Farhan did not write code. The work done by hand was testing the graph viewer in VS Code on three days, changing one setting of that viewer, and moving one issue out of the milestone on GitHub.
2. Being present was again the larger cost, but a smaller one than last time. Counting a block of attention as prompts less than 10 to 15 minutes apart, Farhan was at the keyboard for an estimated 5 to 7.5 hours.
3. The longest stretch without human input of any kind was 61 minutes on Friday night, while the agent built the first half of the new implementation. On Thursday one instruction, "keep going until you need a decision from me", covered 53 minutes and 114 tool calls.

[What the human did][3] quotes the prompts that mattered.

---

# How smoothly it went

| Loop | Runs | Outcome |
|---|---|---|
| Local Maven test runs | 65 | 53 green and 12 red. 11 of the red runs were intended: a spec ahead of its code, or a deliberate break. Median 27 seconds for the 35 run in the foreground |
| Snapshot CI runs (started by a push or by hand) | 47 | All 47 green on the first attempt |
| Release workflow runs | 27 | All 27 green |
| Release cycles deployed to QA | 6 | All 6 deployed and passed the smoke test. In the fourth the smoke test timed out three times first |

1. The one red run that was not intended was a service build on Thursday at 00:17. The test glue saved a file in the wrong step. It was fixed and green nine minutes later.
2. The fastest pieces: on Friday the 31 twin tests of the new implementation went from a compile error to all 98 tests passing in seven minutes, and on Saturday the 36 editor tests went from red to all 135 passing in six.
3. The deletion of the old implementation on Saturday removed 268 files in five repositories in 24 minutes without a prompt, and no test run was red.
4. The slowest piece was not code. It took 68 minutes on Thursday night to agree what the second preparation step was for. [Waste and rework][7] has the conversation.

---

# How much was written

| Kind of file | Added, whole files | Removed, whole files | Added, moves paired | Removed, moves paired |
|---|---|---|---|---|
| Hand-written main code | 13,511 | 15,729 | 4,244 | 6,462 |
| Hand-written test code | 13,308 | 16,321 | 1,663 | 4,676 |
| Tests generated from the specs (feature files and step definitions) | 11,681 | 14,349 | 4,147 | 6,815 |
| Specs: test suites and step objects | 3,513 | 4,620 | 2,136 | 3,243 |
| Graph model file | 1,995 | 15,365 | 1,995 | 15,365 |
| Docs, build and deploy config, editor config, generated specs, other | 3,218 | 4,177 | 688 | 1,647 |
| **Total** | **47,226** | **70,561** | **14,873** | **38,208** |

1. The numbers compare the last commit on 7 December with the last commit on 12 December, in all seven repositories.
2. "Whole files" counts a renamed file as one file removed and one added, as the first report did in its headline. This week two libraries and two services were renamed, so 321 files moved to a new folder. 234 of them did not change at all and the other 87 changed in about 250 lines. Together they account for 22,472 of the added and 22,496 of the removed lines.
3. "Moves paired" lets git match a removed file with a new file that is at least half the same. It is the better measure of this week.
4. The code base was 270,717 lines in 2,431 text files before and 247,382 lines in 2,309 text files after.
5. The 136 spec files with 395 test cases became 133 spec files with 386 test cases.
6. No grammar changed, so the 74,734 lines of generated parser code were not touched.

[Lines of specs and code][6] has the detail by repository, by day and by issue.

---

# How much was wasted

| Episode | When | Elapsed |
|---|---|---|
| The scope of the second preparation step, corrected three times in conversation | Thu 22:58 to Fri 00:06 | 68 min |
| The scope of the third preparation step, built on something the recipe does not say | Fri 18:10 to 18:38 | 28 min |
| QA deployed before the Maven plugin was released, and three smoke-test timeouts | Fri 20:40 to 21:02 | 22 min |
| A comparison that hit a ten-minute limit, was restarted and then stopped | Wed 23:53 to Thu 00:13 | 20 min |
| Everything else: a fix started and dropped, a cluster out of memory, a defect found by hand, an explanation redone, small slips | all week | 82 min |
| **Total** | | **3.7 h of 20.5 h** |

The figure is elapsed time in each episode, including time when something useful was also happening. An estimated 2.3 hours of it could have been avoided. [Waste and rework][7] has the full list and what ended each episode.

---

# How closely the recipe was followed

| Answer | Steps |
|---|---|
| Followed | 20 |
| Partly followed | 6 |
| Not followed | 2 |
| Did not apply | 1 |

"Partly" is an answer the recipe did not foresee. It is used where a step asks for two things and one of them was done.

The recipe named five numbers it was meant to move.

| Measure | Markdown migration | This migration |
|---|---|---|
| CI collisions from parallel pushes | 3 | 0 |
| Regressions that reached a release | 1 | 0 found so far |
| Hours inside waste episodes | 7.8 of 34.9 (22%) | 3.7 of 20.5 (18%) |
| Episodes ended by the human asking about time | 5 | 1 |
| Runs against an environment in the wrong state | 6 | 4, in two episodes |

Two reached zero, two fell without reaching it, and the share of time lost fell less than the hours did. [The recipe, reviewed][8] goes through the 29 steps, lists sixteen differences between the recipe and the week by cause, and proposes a change to the recipe for each.

---

# What it cost

| Measure | Value |
|---|---|
| Model turns | about 2,400 |
| Time the model spent generating | 6.8 hours |
| Time spent in foreground tools | 2.7 hours |
| Output tokens | about 2.45 million, of which about 1.27 million were thinking |
| Cost at API list prices | about 213 US dollars |

The sessions ran under a subscription, so the dollar figure is what the same usage would have cost through the API, as reported by Claude Code's own counter. Opus 5.5 did 92% of it and Fable 5.2 the rest.

[3]: human-input
[6]: lines-written
[7]: waste-and-rework
[8]: recipe-review
[9]: method#corrections-to-the-first-report
