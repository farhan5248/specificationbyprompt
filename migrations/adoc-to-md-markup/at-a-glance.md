---
title: Markdown Migration - The Week in Numbers
---

* TOC
{:toc}

---

# The short version

1. **It took six calendar days**, and the migration itself took three of them. The first three days were preparation that had been waiting in the backlog.
2. **Farhan typed 9,412 words in 366 prompts** and wrote no Java, grammar or build code. Half of the prompts were 14 words or shorter.
3. **About 100,000 lines were added and 103,000 removed.** Roughly 61% of the added lines were produced by generators, 19% were specs (most of them produced by the new converters), and 20% were code, config and docs written by the agent.
4. **No CI run failed because of a defect in the migrated code.** 91 of 101 CI runs were green on the first attempt, and the other ten were caused by infrastructure or by pushing two repositories at once. One regression passed every test and a release, and was found by Farhan the next evening.
5. **About 8 of the 38 session hours went into waiting, retries and rework.** The largest piece was two hours on Saturday evening spent checking parser fixes through a 20-minute loop when a 21-second loop was available.

The rest of this page gives the numbers behind each statement. Days are counted from 05:00 to 05:00, so that work after midnight belongs to the evening it started in.

<img src="images/effort-per-day.svg" alt="Four small column charts for 2 to 7 December: human prompts (366), agent tool calls (2,800), local Maven test runs (236) and CI runs (101)" style="width:100%;height:auto">

---

# How long it took

| Day | First to last event | Agent running tools | Main work |
|---|---|---|---|
| Wed 2 Dec | 16:09 to 17:23 (1.2 h) | 0.8 h | Reviving a workspace that had been idle since August |
| Thu 3 Dec | 14:40 to 00:30 (9.8 h) | 3.5 h | Grammar changes for web pages, first release, issue triage |
| Fri 4 Dec | 08:50 to 16:57 (8.1 h) | 2.2 h | Grammar changes for program output, old round-trip bugs |
| Sat 5 Dec | 13:48 to 00:57 (11.1 h) | 4.6 h | New grammar, Markdown converters, lossless round trip |
| Sun 6 Dec | 20:54 to 02:18 (5.4 h) | 3.5 h | VS Code fixes, spec swap, Darmok, graph API |
| Mon 7 Dec | 20:54 to 23:21 (2.4 h) | 1.8 h | Decommissioning AsciiDoc, final release |
| **Total** | **38.0 h** | **16.3 h** | |

1. The first commit of the new grammar was on Saturday at 15:13 and the last commit of the week was on Monday at 23:19. That is 56 hours of calendar time, three sittings, 18.9 hours of sessions and 9.9 hours of agent activity.
2. The agent was "running tools" whenever two consecutive tool calls were less than five minutes apart. The remaining session time was Farhan reading, deciding and typing, the model thinking, and both of them waiting for builds that ran in the background.
3. Two to four sessions were in use on each day, but the agent was busy in two of them at once for only 108 minutes of the week.

---

# How little the human had to do

| Measure | Value |
|---|---|
| Prompts typed | 366 |
| Words typed | 9,412 (52,833 characters) |
| Median prompt | 14 words |
| 90% of prompts are at most | 59 words |
| Longest prompt | 210 words |
| Prompts that start with an approval ("yes", "ok", "continue", "start", "commit", "push", "close") | 108 |
| Prompts that contain a question | 91 |
| Times Farhan interrupted the agent | 19 |
| Agent tool calls per prompt | 7.7 on average, 3 at the median, 360 at the most |

1. Farhan did not write code. The work done by hand was editing spec files on three occasions, pushing two repositories, re-running two CI jobs, changing the visibility of seven packages in the GitHub settings and testing the VS Code extension.
2. Being present was the larger cost. Counting a block of attention as prompts less than 10 to 15 minutes apart, Farhan was at the keyboard for an estimated 16 to 20 hours.
3. The longest stretch without any human input was 76 minutes on Monday, during which the agent made 360 tool calls across six repositories.

[What the human did][3] quotes the prompts that mattered.

---

# How smoothly it went

| Loop | Runs | Outcome |
|---|---|---|
| Local Maven test runs | 236 | 136 green, 68 red, 30 not determinable from the transcript, 2 rejected. Median 29 seconds for the 193 run in the foreground |
| Snapshot CI runs (started by a push or by hand) | 66 | 63 ended green, 5 of them on a second attempt. 2 failed and 1 was a cancelled duplicate |
| Release workflow runs | 35 | 33 green. 2 failed on Thursday because a container registry was full |
| Release cycles deployed to QA | 7 | All 7 deployed and passed the smoke test. After the first, each cycle took 7 to 14 minutes |

1. A red local run is not a failure of the process. The work was done test-first, so each new feature starts with a red run.
2. None of the ten CI runs that were not green on the first attempt was caused by a defect in the migrated code. [Environments, CI and releases][5] lists each one.
3. The fastest pieces: the Markdown converters in the UML library went from 39 new tests in error to all 79 passing in four minutes, and Darmok's switch to the Markdown API went from 88 of 105 tests failing to all 105 passing in two minutes.
4. The slowest piece was the round trip that proved no content was lost in conversion. It took most of Saturday evening. [Waste and rework][7] explains why.

---

# How much was written

| Kind of file | Lines added | Lines removed |
|---|---|---|
| Parser code generated by Xtext from the grammars | 44,999 | 40,918 |
| Specs: test suites and step objects | 18,728 | 19,191 |
| Tests generated from the specs (feature files and step definitions) | 13,514 | 12,220 |
| Hand-written test code | 9,024 | 8,250 |
| Hand-written main code | 7,805 | 7,343 |
| Specs generated from the graph model | 3,055 | 3,506 |
| Docs, build and deploy config, editor config, graph model, other | 3,180 | 11,722 |
| **Total** | **100,305** | **103,150** |

1. The numbers compare the last commit before 2 December with the last commit on 7 December, in all seven repositories, counting whole files.
2. When git is allowed to pair a deleted file with a similar new file, the totals fall to 52,984 added and 55,829 removed. The difference is content that moved rather than changed.
3. The code base was 273,562 lines in 2,531 text files before and 270,717 lines in 2,431 text files after.
4. The 136 spec files with 387 test cases became 136 spec files with 395 test cases.

[Lines of specs and code][6] has the detail by repository and by issue.

---

# How much was wasted

| Episode | When | Approximate cost |
|---|---|---|
| Checking parser fixes through full round trips on the dev cluster | Sat 20:46 to 22:45 | 2 h |
| A regression in how `{ }` and `< >` are mapped, found by Farhan in a regenerated test | Sun 22:09 to 23:16 | 1 h 7 min |
| Three failed starts of the first spec conversion | Sat 18:55 to 19:41 | 46 min |
| A local build waiting out timeouts because the dev cluster had a stale chart | Sat 18:07 to 18:52 | 45 min |
| Everything else: a reverted feature, slow diagnosis, CI collisions, a stuck CI run, a full registry, small slips | all week | 3 h 12 min |
| **Total** | | **7.8 h of 38 h** |

The figure is elapsed time in each episode, including time when something useful was also happening. An estimated 6.5 hours of it could have been avoided. [Waste and rework][7] has the full list and what ended each episode.

---

# What it cost

| Measure | Value |
|---|---|
| Model turns | about 3,100 |
| Time the model spent generating | 6.1 hours |
| Time spent in foreground tools | 7.3 hours |
| Output tokens | 2.2 million, of which about 1 million were thinking |
| Cost at API list prices | about 249 US dollars |

The sessions ran under a subscription, so the dollar figure is what the same usage would have cost through the API, as reported by Claude Code's own counter. Opus 5.5 did 86% of it and Fable 5.2 the rest.

[3]: human-input
[5]: environments-and-releases
[6]: lines-written
[7]: waste-and-rework
