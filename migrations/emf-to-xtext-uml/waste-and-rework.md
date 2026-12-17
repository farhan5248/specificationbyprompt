---
title: EMF UML to Markdown UML Migration - Waste and Rework
---

* TOC
{:toc}

---

# The short version

1. **About 2.6 of the 20.4 session hours were spent inside episodes of waiting, retrying or redoing.** About 1.4 of those hours could have been avoided. In the second migration it was 3.7 hours, of which 2.3 could have been avoided, and in the first 7.8 and 6.5.
2. **Almost half of it was again conversation about what something meant.** The scope of one issue and one explanation took 72 of the 156 minutes. Nothing was running and nothing was broken.
3. **Waiting on machines almost disappeared.** One red CI run and one job that kept retrying took 25 minutes. No environment was down, and no run went against an environment in the wrong state.
4. **What the agent got wrong in code and files was found by its own next check.** Three such mistakes cost ten minutes together. A fourth reached CI and cost thirteen.
5. **Farhan ended the conversations and the agent ended everything else.** No episode ended with a question about how long something was taking. In the second migration one did, and in the first five.

---

# How the waste was measured

The measure is the one from the first two reports: time, read from the transcripts.

1. An episode starts when the agent begins something that later turns out to be a wait on a broken setup, a retry or a redo. It ends when the work is back where it would have been.
2. "Elapsed" is the length of the episode. Other useful work sometimes went on in parallel.
3. "Lost" is an estimate of how much sooner the day would have ended without the episode. It is the elapsed time minus the part that was needed anyway.

A conversation about scope counts as an episode when it ends by taking back what an issue said. A choice that the agent made, put up for review and then reversed counts from the question to the amended commit. In both cases part of the time is design that had to happen at some point, which is why the "lost" figure is much smaller than the "elapsed" figure.

---

# Every episode

| When | What happened | Elapsed | Lost | What ended it |
|---|---|---|---|---|
| Mon 11:21 to 11:24 | A regeneration with a project's own script replaced 21 integration-test runners with unit-test runners. The script leaves out an argument | 3 min | 3 min | The agent saw deletions where it had expected none, and ran it again |
| Mon 13:11 to 13:16, 14:53 to 15:16 | An explanation of how the viewer's buttons would work, which Farhan could not follow, given three times | 28 min | 13 min | Farhan: "when you say vertex, I'm not sure if you're talking about the backend step vertex or frontend parameter vertex" |
| Mon 15:56 to 16:00 | The conversion of the model file on dev wrote nothing, because the agent had deleted the folder it reads from | 4 min | 4 min | The agent's check of the result |
| Tue 19:57 to 20:41 | The scope of #640. The agent found two blockers, Farhan accepted one, and both were taken back | 44 min | 16 min | Farhan: "I think we just cloned all the specs and had the new goals use the new file names" |
| Wed 08:28 to 08:51 | The grammar accepted a heading at any level. It was made strict and the commit was amended | 23 min | 8 min | Farhan's question, and then "yes, make the heading levels strict and amend" |
| Wed 22:04 to 22:07 | The model file as Markdown listed its transitions in another order than the original | 3 min | 3 min | The agent's comparison of two routes, before the hand test |
| Thu 08:43 to 08:50 | A comparison that ran through Maven kept retrying one file, which fails in blue and in green alike. The plugin retries sixty times | 6 min | 4 min | The agent looked after two minutes, stopped the run after five and sent the requests itself |
| Thu 09:52 to 10:11 | The one red CI run | 19 min | 13 min | The agent reproduced it and changed two settings |
| All week | Small slips, a few minutes each, listed below | 26 min | 18 min | The next check |
| **Total** | | **2.6 h** | **1.4 h** | |

| Day | Hours in sittings | Minutes in episodes |
|---|---|---|
| Sun 13 Dec | 1.1 | 0 |
| Mon 14 Dec | 5.6 | 36 |
| Tue 15 Dec | 3.6 | 57 |
| Wed 16 Dec | 7.8 | 34 |
| Thu 17 Dec | 2.4 | 29 |

Wednesday is the day on which green was built for both models, the first cutover was made and three releases went to QA. It has 34 minutes in episodes, and 23 of them are from the morning.

---

# The four that mattered

## Tuesday 19:57: is there any work in this issue?

[#640][640] had been written on Sunday night from the review of the second migration. That review describes a preparation step that the second migration had and the recipe does not: make sure that building green needs no change to blue. The issue asked for the seam of the Interaction library to be confirmed, and for anything that bypasses it to be moved or deleted.

Farhan opened with a doubt:

> I don't think there's anywork for this issue but read the issue, summarise it for me and then do your analysis to determine what we have to change

The agent read the issue as written and found work. The test code reads the stored model with the classes of the UML library, so green could not re-use it. It concluded: "So issue 640 does have work".

Farhan asked whether anything stopped a plain copy of the code. The agent's answer named two blockers, the test code and the file name in 67 spec files. Farhan agreed with the first, "this should be the scope of this issue", and began to work out the second. Eight minutes later Farhan remembered how the first migration had dealt with the same thing:

> with the adoc to md migration, we would have been in a simialar situation
> I think we just cloned all the specs and had the new goals use the new file names

The agent's reply:

> You're right, and issue 635 already decided this: "green only adds new goals, endpoints and specs".

Issue 635 is from the second migration. Two sentences later: "My two blockers only applied to reusing the existing specs."

One task was left, the recipe's step 7, which breaks blue on purpose to show that its specs can fail. Farhan dropped it, because a twin is generated before its code exists and is seen red anyway. The issue was closed at 20:41 without a commit.

About 16 of the 44 minutes are counted as lost: the analysis of blockers that were not blockers, and the time Farhan spent on them. The rest was needed. Two decisions came out of the conversation and held for the rest of the week: green gets twins of everything, including the test code, and no deliberate breaks are needed for twins.

This is the third time that an issue written from a document was read more broadly than the work it described, and the third time the correction was "do what we did last time". The two episodes of the second migration took 68 and 28 minutes. This one took 44, Farhan started it with the doubt, and no code was written.

## Monday 13:11: one word for two things

After building the first version of the viewer for [#607][607], the agent listed what it had done and what was open, and mentioned two buttons. Farhan asked what those buttons had done before. The answer:

> Nothing. "Add Parameter" and "Add Row" are buttons I proposed; they don't exist yet.

Farhan: "I don't understand, I'll have to play around with the system to do so". After an hour and a half of testing Farhan came back with a quote from the agent's answer and three numbered steps, and asked what would go wrong with them. The agent explained, and Farhan stopped it:

> when you say vertex, I'm not sure if you're talking about the backend step vertex or frontend parameter vertex
> can you re-explain what you just said but be clear about whether it's the backend/frontend step/parameter vertex

The agent started again with two terms, "backend step" and "parameter node", and thirteen minutes later Farhan had it:

> I understand the problem now
> in the past there was just one step and so any new parameters got added to it
> Now there could be more than one and so the question is, to which does it get added to

Since that morning one state of the model was shown as several nodes in the viewer, and the agent had used the old word for both. Nothing was wrong with the code. The cost was 28 minutes of conversation, of which about 13 went into explanations that did not land. The design that came out of it, the ids of the nodes and the rule for a new row, was needed.

## Wednesday 08:28: a choice that was put up for review

On Tuesday night the agent ended its report on the grammar with a list headed "My choices, for review". The second item was: "Heading levels aren't checked when parsing."

Farhan's first prompt on Wednesday morning asked why. The agent checked the older grammar before answering:

> It isn't consistent with SheepMark.

It had wanted fewer grammar rules, and it also named what the choice cost: "a wrong level is silently read another way." Farhan thought about it for a quarter of an hour: "yes, make the heading levels strict and amend". The agent changed 17 tests first, saw them fail, rewrote the lexer and the formatter, and amended the commit six minutes after the prompt.

The agent had met the consequence of its choice the night before. One of its own tests had expected an error for an annotation in the wrong place, and it changed the test:

> One test premise is wrong: since levels aren't checked, an EAnnotation after an Interaction belongs to the Interaction, not to an error. I'll make the test document that instead

The eight minutes counted as lost are the rework. The list of choices is what kept it at eight. Nothing had been built on the grammar yet, and the question came with the first prompt of the next morning.

## Thursday 09:52: a build that CI runs differently

[Environments, CI and releases](environments-and-releases#the-one-red-run) has the timeline. The deletion of blue removed a folder that a build plugin reads. The plugin skips its check of that folder when a build starts with the clean step, which every local build does and CI does not.

Two things are worth adding here.

1. It is the only one of the eight episodes in which a mistake left the dev machine. The integration tests of the services had passed on dev before the push.
2. The agent named the general rule in its report: when a change deletes a folder that a build plugin reads, run CI's own command locally. It also found that a second service has the same plugin and passes only because two leftover files keep its folder alive. Neither is written down anywhere but in the conversation.

---

# The small slips

Each of these cost a few minutes or less and was caught by the next check.

1. The first run of the grammar's tests on Tuesday night had two failures, and a search pattern cut the failure report short. The second run recursed in the agent's own parser class.
2. Farhan asked for a heading to be removed from the sample format and, eight minutes later, for it to be put back.
3. One build failed because a library was missing from the class path. A build of the service could not find the green classes, because the service still named the previous snapshot version of the library they are in.
4. On Monday a push was denied by the permission check of the tool the agent runs in. The work went on, and Farhan released the push eleven minutes later.
5. A look at dev on Wednesday printed nothing for the deployments, and the agent took dev to be empty. It corrected that eight minutes later. The command prints nothing on that machine unless its output is piped.
6. The first 41 twin specs of the Interaction left out four blue specs. The generated interfaces for green had fewer methods than those for blue, and the agent added the four.
7. The build of the viewer changed a lock file as a side effect. The agent undid the change before the hand test.
8. The build of the viewer failed on three log lines after the old parser was deleted.
9. One push started no CI run, because the commit touched only a folder that the workflow does not watch. The agent said so and did not wait.
10. One CI run waited a minute for the runner.
11. The agent told Farhan that the scripts had run without a diff. It had run the commands inside them. It corrected the statement before Farhan had acted on it, and ran one script.
12. Three times the agent had to find out again how a release is started and deployed, because the procedure is in no document. On Thursday it searched its own transcript for the commands of the day before.

One wrong statement cost nothing only because Farhan did not accept it. On Wednesday at 17:35 the agent said that writing a one-line docstring as a text block would need a grammar change or a hack. Farhan asked for it anyway. Twenty minutes later it was done with an extension point of Xtext, and the agent wrote: "I was wrong earlier that this needed a grammar change or a hack."

---

# Counts of trial and error

| Measure | Markdown migration | GraphML migration | This migration |
|---|---|---|---|
| Local test runs that ended red | 61 of 202 | 12 of 65, of which 11 on purpose | 20 of 61, of which 15 on purpose |
| CI runs not green on the first attempt | 10 of 101 | 0 of 74 | 1 of 60 |
| Revert commits | 2 | 0 | 0 |
| Times Farhan interrupted the agent | 19 | 4 | 1 |
| Tool calls Farhan rejected | 7 | 1 | 0 |
| Course corrections by Farhan | about 15 | about 10 | about 8 |
| Episodes ended by Farhan asking about time | 5 | 1 | 0 |
| Runs against an environment in the wrong state | 6 | 4, in two episodes | 0 |
| Regressions that reached a release | 1 | 0 found | 0 found so far |
| Releases rolled back | 0 | 0 | 0 |

1. The second report said "0 found so far" for its regressions. The baseline of this migration regenerated every test from the released code of the second, a day and a half after its last release, and nothing changed. Two old defects turned up on Thursday in the other direction, from Cucumber files back to specs, which the baseline does not cover. Blue and green share them, and they have not been traced to a release.
2. Farhan asked about time once, on Wednesday at 18:12: "I'd check every 60 s to see if it's stuck". Nothing was stuck. The agent had said a minute earlier that it would speak up if a ten-minute build passed twenty minutes, and Farhan wanted a shorter interval. All 54 watch jobs of the migration were started after that prompt.

---

# What git shows

Very little.

| Trace in git | Size |
|---|---|
| An issue that built something and a later issue that removed it | None, apart from blue itself. The fourteen commits that built the grammar and green added 69,975 lines and removed 36 |
| Commits after an issue's first push in a repository | #607 has four commits in core and three in the viewer's repository, because the design grew during the hand tests. #642 and #643 have one commit for each phase in every repository that the phase touched |
| The model file | Rewritten in its new shape on Monday and written as Markdown on Wednesday. The version with the wrong order of transitions was never committed |
| Fix commits, revert commits | One fix: five lines in a build file after the red CI run. No revert. The one commit after the last release was planned: the build file of the Darmok plugin runs the released plugin, and could only be switched once a release with the new goal existed |

As in the first two migrations, what git does not show is larger: the heading levels that were reworked inside an amended commit, the viewer's first commit that was amended over almost three hours of design conversation, and the four twins that were added before the commit was pushed.

---

# What went right the first time

1. **Green for the Interaction.** One prompt, 89 minutes and 353 tool calls: forty-five twin specs, five modules red and then green, and the tests of nine projects regenerated through green with no changed file. The CI runs and the release that followed were green as well.
2. **The two deletions.** About 23,600 lines in six repositories in eight minutes, and about 24,800 lines in five repositories in 33 minutes. Every local build passed, and ten of the eleven CI runs that followed were green.
3. **The grammar on real files.** The whole State Machine of one project and 672 files of the other model went through the new parser and came back unchanged, before any code depended on it.
4. **The releases.** Four cycles to QA in 10 to 15 minutes each, in the right order every time, none rolled back.
5. **The model file.** Converted twice, and the fifteen spec files generated from it came back the same both times, except for five test cases in another order on Monday.

---

# What the episodes have in common

1. **The expensive misunderstandings were again about words.** "Seam" on Tuesday and "vertex" on Monday each stood for two things. Both times nothing was broken, and Farhan ended it by asking what was meant.
2. **An issue that restates a document is read literally, even when the document is the review that warned of this.** #640 was written from the second review's account of a preparation step. The agent then did what that issue said, where a look at the decision behind it, one migration earlier, would have closed it in minutes.
3. **A doubt stated first is cheap.** Farhan began the conversation about #640 with "I don't think there's anywork for this issue", and the agent listed its choices about the grammar for review. Both episodes were short for that reason.
4. **The mistakes in files were found by checks that say what to expect.** A number of deletions, the shape of a model, the answers of two routes. None of the three was found by a test, and none took more than four minutes.
5. **The local build and CI's build are two builds.** The one mistake that left the dev machine did so because every local build starts clean and CI's does not.
6. **Waiting for the human is still a cost and still not counted.** Inside the sittings the agent waited sixteen times for more than ten minutes, and the longest wait was 26 minutes. The preparation was spread over three days because the sittings were.

[The recipe, reviewed](recipe-review) turns these into changes to the recipe.

[607]: https://github.com/farhan5248/sheep-dog-main/issues/607
[640]: https://github.com/farhan5248/sheep-dog-main/issues/640
