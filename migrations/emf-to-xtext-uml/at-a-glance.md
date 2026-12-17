---
title: EMF UML to Markdown UML Migration - The Week in Numbers
---

* TOC
{:toc}

---

# The short version

1. **It took five calendar days and 20.4 hours of sessions.** The first two and a half days were preparation. The new format was designed, green was built for two models, both were switched to and blue was deleted in the last 38 hours.
2. **Farhan typed 3,569 words in 117 prompts** and wrote no Java, TypeScript, grammar or build code. Two thirds of the words went into two designs: how a step is stored, and what the new file format looks like.
3. **The code base grew by 12%.** 76,088 lines were added and 47,421 removed when files are counted whole. More than half of the added lines are green files that are copies of blue files, and blue was deleted. Another 17,145 lines are a parser that was generated from a grammar of 127 lines. With copies paired the change is 41,734 lines added and 13,067 removed.
4. **59 of the 60 CI runs were green on the first attempt** and all four release cycles reached QA, in 10 to 15 minutes each. Two more releases were made and not deployed.
5. **About 2.6 of the 20.4 session hours went into waiting, retries and rework.** Almost half of that was again conversation about what something meant. Waiting on machines took 25 minutes.
6. **The recipe from the first migration was followed in 20 of its 29 steps** and partly in seven. Two did not apply, and none was left out. The four numbers that the recipe wanted at zero are at zero.

The rest of this page gives the numbers behind each statement. Days are counted from 05:00 to 05:00, as in the first two reports.

<img src="images/effort-per-day.svg" alt="Four small column charts for 13 to 17 December: prompts typed by the human (117), agent tool calls (2,515), local Maven test runs (61) and CI runs (60)" style="width:100%;height:auto">

---

# How long it took

| Day | First to last event | In sittings | Agent running tools | Main work |
|---|---|---|---|---|
| Sun 13 Dec | 17:32 to 23:53 | 1.1 h | 0.5 h | An old defect looked at, the backlog reviewed, the plan, eleven issues |
| Mon 14 Dec | 10:02 to 19:56 | 5.6 h | 2.6 h | A baseline on the old system. One state per step, in the library, the service, the viewer and the model file. A release |
| Tue 15 Dec | 19:57 to 23:33 | 3.6 h | 1.6 h | One issue closed with nothing to do. Samples of the new format, and the grammar |
| Wed 16 Dec | 08:28 to 23:20 | 7.8 h | 5.1 h | Heading levels. Green for both models. Three releases to QA. The first cutover and the first deletion |
| Thu 17 Dec | 08:24 to 10:47 | 2.4 h | 2.0 h | The second cutover and deletion, the one red CI run, the last release |
| **Total** | | **20.4 h** | **11.8 h** | |

1. A sitting is a stretch of session time with no gap longer than 30 minutes. There were nine. From the first to the last event of each day the same week is 37.1 hours.
2. The agent was "running tools" whenever two consecutive tool calls were less than five minutes apart. The remaining session time was Farhan reading, deciding and typing, the model thinking, and both of them waiting for builds that ran in the background.
3. From the first prompt about the new format on Tuesday at 20:46 to the closing of the last step issue on Thursday at 10:46 is 38 hours of calendar time and 13.0 hours of sessions. Preparation took the other 7.4 hours. In the second migration it was the other way round: 13.1 hours of preparation and 7.4 for the rest.
4. Four sessions were used. Two of them ran side by side for half an hour on Monday morning, one for the baseline and one for the old defect.

---

# How little the human had to do

| Measure | Value |
|---|---|
| Prompts typed | 117, of which 4 were typed while the agent was working |
| Words typed | 3,569 (20,147 characters) |
| Median prompt | 21 words |
| 90% of prompts are at most | 70 words |
| Longest prompt | 187 words, of which 154 are a pasted excerpt |
| Multiple-choice dialogs from the agent that Farhan answered | 1, with 1 question |
| Prompts that start with an approval ("yes", "ok", "continue", "start", "commit", "push", "close") | 32 |
| Prompts that contain a question | 42 |
| Times Farhan interrupted the agent | 1 |
| Agent tool calls per prompt | 21.5 on average, 5 at the median, 353 at the most |

1. Farhan did not write code. The work done by hand was testing the graph viewer in VS Code on two days, changing one setting of that viewer, and writing two comments on the umbrella issue on GitHub.
2. Being present was again the larger cost. Counting a block of attention as prompts less than 10 to 15 minutes apart, Farhan was at the keyboard for an estimated 5.5 to 9 hours. Most of that was Monday and Tuesday, which were conversations about the two designs.
3. The longest stretch without human input of any kind was 89 minutes on Wednesday evening. One prompt of 54 words covered it, and the agent built green for the second model in 353 tool calls.
4. The median prompt was 11 words last time and is 21 now. There were fewer prompts of the shortest kind, because one prompt now covered several steps.

[What the human did][3] quotes the prompts that mattered.

---

# How smoothly it went

| Loop | Runs | Outcome |
|---|---|---|
| Local Maven test runs | 61 | 41 green and 20 red. 15 of the red runs were intended: a spec ahead of its code, or a deliberate break. Median 24 seconds for the 42 run in the foreground |
| Snapshot CI runs (started by a push or by hand) | 38 | 37 green on the first attempt |
| Release workflow runs | 22 | All 22 green |
| Release cycles deployed to QA | 4 | All 4 deployed and passed the smoke test |

1. The one red CI run came after the second deletion, on Thursday. A build plugin reads a folder that the deletion had removed, and it only minds when a build does not start with the clean step. Every local build has that step and CI's does not. It was green 19 minutes after the push.
2. The five red local runs that were not intended were short. The longest took four and a half minutes to turn green.
3. The fastest pieces: on Wednesday the 70 twin tests of the first model went from red to 140 passing tests in ten minutes, and the 43 twin tests of the second model in two.
4. The two deletions removed about 23,600 lines from six repositories in eight minutes and about 24,800 lines from five repositories in 33 minutes. Every local build passed.
5. The slowest piece was not code. It took 44 minutes on Tuesday to agree that one issue had no work in it. [Waste and rework][7] has the conversation.

---

# How much was written

| Kind of file | Added, whole files | Removed, whole files | Added, copies paired | Removed, copies paired |
|---|---|---|---|---|
| Hand-written main code | 17,940 | 15,581 | 5,885 | 3,526 |
| Parser code generated by Xtext | 17,145 | 0 | 17,145 | 0 |
| Tests generated from the specs (feature files and step definitions) | 15,957 | 15,282 | 4,561 | 3,886 |
| Hand-written test code | 11,637 | 6,198 | 7,145 | 1,706 |
| Specs: test suites and step objects | 8,153 | 7,806 | 1,762 | 1,415 |
| Graph model file | 4,197 | 1,995 | 4,197 | 1,995 |
| Docs, build and deploy config, editor config, generated specs, other | 1,059 | 559 | 1,039 | 539 |
| **Total** | **76,088** | **47,421** | **41,734** | **13,067** |

1. The numbers compare the last commit on 12 December with the last commit of the migration on 17 December, in all seven repositories.
2. "Whole files" counts a blue file that was deleted and its green copy as one file removed and one added. There are 508 such pairs, with 40,341 of the added and 39,782 of the removed lines.
3. "Copies paired" lets git match a removed file with a new file that is at least half the same. It is the better measure of this week.
4. The code base was 247,382 lines in 2,309 text files before and 276,049 lines in 2,387 text files after. Three fifths of the growth is the generated parser.
5. Hand-written main code grew by 2,359 lines: the grammar project, the viewer's new parser, and what green needs where the UML library used to be.
6. The 133 spec files with 386 test cases became 135 spec files with 392 test cases. While blue and green both existed there were 202 spec files.

[Lines of specs and code][6] has the detail by repository, by day and by issue.

---

# How much was wasted

| Episode | When | Elapsed |
|---|---|---|
| The scope of an issue that turned out to have no work in it | Tue 19:57 to 20:41 | 44 min |
| An explanation of the viewer's buttons, given three times | Mon 13:11 to 13:16 and 14:53 to 15:16 | 28 min |
| A grammar that accepted a heading at any level, made strict | Wed 08:28 to 08:51 | 23 min |
| The one red CI run | Thu 09:52 to 10:11 | 19 min |
| Everything else: a regeneration with the wrong script, a conversion that wrote nothing, transitions in another order, a loop of retries, small slips | all week | 42 min |
| **Total** | | **2.6 h of 20.4 h** |

The figure is elapsed time in each episode, including time when something useful was also happening. An estimated 1.4 hours of it could have been avoided. [Waste and rework][7] has the full list and what ended each episode.

---

# How closely the recipe was followed

| Answer | Steps |
|---|---|
| Followed | 20 |
| Partly followed | 7 |
| Not followed | 0 |
| Did not apply | 2 |

"Partly" is used where a step asks for two things and one of them was done.

The recipe named five numbers it was meant to move.

| Measure | Markdown migration | GraphML migration | This migration |
|---|---|---|---|
| CI collisions from parallel pushes | 3 | 0 | 0 |
| Regressions that reached a release | 1 | 0 found | 0 found so far |
| Hours inside waste episodes | 7.8 of 34.9 (22%) | 3.7 of 20.5 (18%) | 2.6 of 20.4 (13%) |
| Episodes ended by the human asking about time | 5 | 1 | 0 |
| Runs against an environment in the wrong state | 6 | 4, in two episodes | 0 |

The recipe had predicted that the migration after it would bring four of these to zero. The second migration brought two there, and this one all four. The three migrations are not the same experiment, and the same person and agent did all three within sixteen days, so practice explains the fall as well as the recipe does.

[The recipe, reviewed][8] goes through the 29 steps, sets the recipe's forecast of this migration beside what happened, says what became of the sixteen changes that the second report proposed, and lists eighteen differences with a proposed change for each. It also says why this review is less independent than the last one.

---

# What it cost

| Measure | Value |
|---|---|
| Model turns | about 2,580 |
| Time the model spent generating | about 7 hours |
| Time spent in foreground tools | 3.0 hours |
| Output tokens | about 2.8 million, of which about 1.6 million were thinking |
| Cost at API list prices | about 235 US dollars |

The sessions ran under a subscription, so the dollar figure is what the same usage would have cost through the API. For two of the four sessions it is computed from the logged tokens, because those sessions went on after the migration. [How the numbers were collected][9] says how. Opus 5.5 did about 92% of it and Fable 5.2 the planning on Sunday night.

[3]: human-input
[6]: lines-written
[7]: waste-and-rework
[8]: recipe-review
[9]: method#what-is-different-from-the-second-report
