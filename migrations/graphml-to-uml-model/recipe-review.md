---
title: GraphML to UML Migration - The Recipe, Reviewed
---

* TOC
{:toc}

---

# How to read this page

The first report ended with a [recipe][recipe]: 29 steps for the next migration, each with the evidence of the week it came from. It asked for three things. Give the page to the agent. Paste the checklist into the umbrella issue. At the end, mark every step as followed, not followed or did not apply, with one line of evidence, and fill in the second column of the scorecard.

This page is that review.

1. **The answers are Claude's,** given from the transcripts on the evening the work ended. The agent that did the work was Claude too, in four earlier sessions, so this is not an independent review.
2. **A step counts as followed when what it asks for was done,** even if late or after a reminder from Farhan. The evidence says so where that was the case.
3. **A fourth answer was needed.** "Partly" is used for a step whose sentence has two halves, of which one was done.
4. **The recipe page has not been changed.** [The last section](#what-to-change-in-the-recipe) proposes changes.

In this report blue is the graphml implementation and green is the UML State Machine implementation that replaced it.

---

# How the recipe was used

| What the recipe asks | What happened |
|---|---|
| Give the page to the agent at the start, together with the goal | Done nine minutes after the first prompt. All four sessions opened the page, and the last one read it again before the cutover and before the deletion |
| Paste the checklist into the umbrella issue | Not done. The umbrella issue links the recipe. The four step issues created on Tuesday got the recipe's steps for their phase that night, after Farhan asked |
| Have the agent write the same report and fill in the scorecard | This report |

Six of Farhan's 131 prompts name the recipe. The agent named it in 31 of its messages, and it gave the step number when it acted on one:

> Forward-engineering the three affected projects runs against qa, so first the ten-second cluster check (recipe step 27).

> To make sure that green isn't vacuous (recipe step 7), I'll break `createTestSetup` on purpose so the Background goes last, run only 4.1, then revert.

One thing about the recipe matters for everything below. It was written for a different migration. Its section [Applying it to the UML model][applying] describes the replacement of the model that the tests are generated from. About this week's work it has one sentence: Farhan's plan "put two changes to the graph model before it, and the same checklist and scorecard apply to each of those".

---

# The 29 steps

| Answer | Steps | Which |
|---|---|---|
| Followed | 20 | 1, 5, 7 to 13, 16, 17, 19 to 27 |
| Partly followed | 6 | 2, 4, 6, 14, 18, 28 |
| Not followed | 2 | 15, 29 |
| Did not apply | 1 | 3 |

The middle column of each table below shortens the step. The full wording is in [the recipe's checklist][checklist].

## Before starting

| Step | The recipe says | Answer | Evidence |
|---|---|---|---|
| 1 | Open one umbrella issue that describes the goal, not the plan | Followed | [#484][484], open since June, was rewritten as the umbrella on Tuesday at 21:32: the goal, the reason, what must not change and what is out of scope. The four chunks of work in it are Farhan's, typed nine minutes into the first session |
| 2 | Have the agent survey how the old thing is used and which open issues touch it, and turn the result into one issue per step | Partly | 13 open issues were reviewed on Tuesday and four step issues created. The code was read afterwards, one issue at a time. Two of the four issues were re-scoped in conversation and a fifth was added on Thursday |
| 3 | Run one full release to QA before changing anything | Did not apply | The last release of the first migration had reached QA 22 hours before the first prompt, and the code had not changed since. The agent looked at what QA was running before its first run against it |
| 4 | Run the equivalence check on the old system alone and fix what it finds, each fix with its own small test | Partly | Run on Wednesday before the first change, nine seconds a run. It found a column order that did not survive the round trip, which was normalised in the specs on Farhan's decision, and two old defects, which Farhan left in code that was about to be deleted. None of the three got a test |
| 5 | Close the backlog issues that the migration would trip over | Followed | Of the 13 open issues one was closed as superseded, two were moved out of the milestone and three were rewritten. The first step issue, [#634][634], then removed a second model, a Maven goal, a service and a library before anything was copied |

## Prepare the tests

| Step | The recipe says | Answer | Evidence |
|---|---|---|---|
| 6 | Find the tests written in terms of the thing being replaced and rewrite them in neutral terms, with a dump of the model before and after | Partly | 39 blocks of raw graphml in six specs became tables, with 75 dumps before and after and "0 unexpected differences". The specs were not made neutral. By Farhan's decision they kept their graphml names and green got twins |
| 7 | Prove that the tests can fail: break the old implementation on purpose in two or three places | Followed | Done four times. On Friday at 18:38 three breaks in the blue model class turned four tests red. A break on Wednesday stayed green, which showed a gap in the tests |

## Build the new beside the old

| Step | The recipe says | Answer | Evidence |
|---|---|---|---|
| 8 | Show the human three to five real samples in the new format before writing code, and decide the names at the same time | Followed | Five samples were rendered from the real model on Friday at 18:32. At 21:26, before the first green spec, Farhan accepted the ids and the names: "both are fine". Nothing green was renamed later |
| 9 | Create the new project as a scripted copy of the old one and accept the duplication | Followed | Green's classes were copied from blue's by script on Friday at 22:13, inside the same projects. Farhan chose "Full copy" over the smaller converter the agent had recommended. Git now pairs 131 green files with a deleted blue one |
| 10 | Write twin specs: the same test cases, changed only where the format shows | Followed | 22 twins by script, 16 on Friday and 6 on Saturday. The sample in [this report][4] differs from its blue original in five lines |
| 11 | See the twins fail for the expected reason, then make them pass | Followed | Each of the five pieces of green was red before its code existed, four of them twice: a compile error first, failing tests second. The library's twins went from the compile error at 22:12 to 98 passing tests at 22:19 |
| 12 | Add the service endpoints and plugin goals for the new format and keep the old ones | Followed | Two new routes and two new Maven goals beside the old ones. During the overlap the modules had 996 tests, against 881 before and 862 after. On Thursday Farhan had stopped a proposal to rename the old goals |

## Prove equivalence

| Step | The recipe says | Answer | Evidence |
|---|---|---|---|
| 13 | Write a throwaway program that runs old and new over every real input in one process | Followed | Four were written, each before it was needed. The one for blue against green converted all 149 spec files in about six minutes and found two defects that 98 passing tests had not |
| 14 | Commit harmless differences on their own, so that later comparisons show only real ones | Partly | There were two. The renumbering of the ids in the new model file was a commit of its own. The column order on Wednesday went into the one commit of its issue, as step 25 demands. It was normalised before the comparison it would have disturbed |
| 15 | For every difference, write the smallest test that shows it before touching the code | Not followed | Three defects were fixed before a test showed them: one found by Farhan's hand test and two by the comparison of blue and green. One of the three got a test, more than an hour after its fix, and the agent then took the fix out to see the test fail |
| 16 | Before changing a rule, search the real inputs for every shape it applies to and put the odd ones in a test | Followed | Before the second model was dropped the agent compared both models and found two pairs of duplicate edges that only the old path removed. The comparison covered them that night, and a test case for the shape was added the next morning |
| 17 | Run the comparison on the cluster once, at the end | Followed | For blue against green: once, on Saturday at 15:50, and it "produced no diff, as predicted". During the preparation the tests of all projects were regenerated against QA five times: as the baseline, after each of Thursday's three releases and after the renames |

## Switch the consumers

| Step | The recipe says | Answer | Evidence |
|---|---|---|---|
| 18 | Switch one consumer at a time, each under its own issue: specs first, then red, then green | Partly | The model file with its scripts, the skills and the graph viewer were switched one after the other on Saturday, the first with a red run and a green run. All three stayed under the cutover issue, by Farhan's decision |
| 19 | After each switch regenerate everything downstream. State the expected diff first, then read the actual one | Followed | Every regeneration was preceded by what git should show. One of them, "87 deletions as expected, plus one untracked file I didn't expect", exposed a run into the wrong folder |
| 20 | Have the human use anything that has no automated test | Followed | Farhan tested the graph viewer by hand on three days. Friday's test found a defect that 133 passing tests had not, before anything was pushed |

## Decommission

| Step | The recipe says | Answer | Evidence |
|---|---|---|---|
| 21 | Check that every old test has a twin before deleting it | Followed | By count before the cutover started and by test-case name before the deletion, "for all 22 pairs" |
| 22 | Phase A: move every remaining consumer and push. The gate is green CI in every repository | Followed | Saturday 17:25: "Phase A gate passes: the latest CI is green in every repo." |
| 23 | Phase B: delete the old thing. Nothing should notice | Followed | 268 files went from five repositories in 24 minutes without a prompt. No test run was red and all four CI runs were green |
| 24 | Search every repository for the old name, and check on QA that the old route is gone and the new one answers | Followed | 285 files mentioned graphml before the deletion. Three do now, in seven lines of history. On QA: "The old routes now return 404 and the new ones 200." |

## All the way through

| Step | The recipe says | Answer | Evidence |
|---|---|---|---|
| 25 | One commit per issue per repository, amended until pushed. Push in build order and wait for one green CI at a time, with no exceptions | Followed | Every push to a repository with CI was one commit. All 74 CI runs were green on the first attempt and no two ran in the shared environment at once. The 18 version-bump commits were pushed by a background job that waited for each run |
| 26 | Release and deploy to QA after each step that leaves the system working | Followed | Six release cycles for five step issues, all deployed to QA and smoke-tested. [#634][634] was released three times, once after each of its stages |
| 27 | Before any run against a cluster, spend ten seconds checking what the cluster is running | Followed | Done before every long run. On Thursday morning the check found the cluster on the server down, before the first release had started. The four runs that still met a wrong environment had a healthy cluster and a wrong client |
| 28 | Say how long each background job should take. Report when it has taken twice that. Stop a run that is known to be doomed | Partly | Durations were stated, background jobs were looked at once a minute in 46 watches, and the agent stopped one doomed run itself. It failed twice: a foreground command that ran into its ten-minute limit, and a smoke test that was run three times at five to six minutes a run |
| 29 | When a rule turns out to be wrong or missing, change the documentation the same day | Not followed | The documentation changed only where names changed. Four things were learned and written down nowhere else than in this report |

---

# The differences

There are sixteen differences between the recipe and the week. They are listed by cause, and the numbers are used again in the last section.

## Farhan decided otherwise

| No. | Step | The difference | Why, and what it cost |
|---|---|---|---|
| 1 | 4 | Old defects found by the baseline were to be fixed, each with a test. Two were left in blue and written into the issue | Blue was going to be deleted. Farhan, Wednesday: "given we'll be dropping the graphml format, I don't think this is worth it". On Friday one of the two killed the first run of the comparison after 29 seconds, and the other showed up as three results that had to be explained |
| 2 | 18 | Each consumer was to have its own issue. All three were switched under the one cutover issue | Farhan, Saturday: "DOn't file additional issues, I think ths one is good enough". The three switches took 25 minutes of agent work and 24 minutes of hand testing |

In both cases the agent had proposed the recipe's way. For the first it asked in a multiple-choice question that began "Your recipe (step 4) says to fix old defects in blue", and it recommended the option "Fix in blue + tests".

## The agent did not do what it had read

| No. | Step | The difference | Why, and what it cost |
|---|---|---|---|
| 3 | How to use | The checklist was to be pasted into the umbrella issue. It was only linked | The agent proposed it on Tuesday and left it out: "Point 9, pasting the recipe checklist into #484, isn't done because #484 wasn't one of the four." The transcripts show no cost |
| 4 | 2 | The list of issues was to come out of a survey of how the old thing is used. It was written from the open issues and from Farhan's four chunks, and the code was read afterwards | Two of the four issues had to be re-scoped and a fifth was added. The four were also first written without the recipe, and Farhan sent the agent back to it minutes later |
| 5 | 15 | A failing test was to come before each fix. Three defects were fixed first | The fixes were right. Explaining two of them to Farhan without a failing test to show took 15 minutes. Only one of the three got a test, afterwards |
| 6 | 28 | A job at twice its expected time was to be reported, and a doomed run stopped. Twice neither happened | 42 minutes in the two episodes. In one the command ran in the foreground, where the agent cannot look at it. In the other each retry of the smoke test started a new clock |
| 7 | 29 | The documentation was to change on the day a gap was found. It did not change | Four gaps were found. One of them, the order of a release, had cost 22 minutes on Friday, and a new session can repeat it |

## The recipe's own text

| No. | Step | The difference | Why, and what it cost |
|---|---|---|---|
| 8 | 3 | A full release before anything changes | One had run the night before. The recipe does not say what to do then, so the step was skipped and QA was looked at instead |
| 9 | 6 | "Rewrite them in neutral terms" | The words say more than the first migration did, which was to turn embedded documents into tables. The issue written from those words took 68 minutes of conversation to bring down to three items. Farhan: "We're doing the same thing as the asciidoctor to markdown." |
| 10 | 14 and 25 | Harmless differences in a commit of their own, and one commit per issue per repository | Inside one issue the two cannot both be followed. On Wednesday step 25 won |
| 11 | Applying it | The section on applying the recipe describes the migration after this one | The agent applied its row about the seam to the graph model and rewrote an issue around it. On Friday it answered: "The recipe doesn't say it. I extrapolated it." 28 minutes of conversation, an issue retitled twice, no code |

## Things the recipe has no step for

| No. | Step | The difference | Why, and what it cost |
|---|---|---|---|
| 12 | New | Deleting what will not be carried forward, before the copy | Farhan made it part of the third step issue: "part of 636 is also deleting unnecessary code so that 638 doesn't think it needs to match that". Flags, labels and drawing data went from blue first, 11,268 lines of the model file among them, and green never had to match them |
| 13 | 26 | The order inside a release | The Maven plugin that runs the smoke test has to be released before the deploy to QA. After a rename the fourth cycle did it the other way round and lost 22 minutes |
| 14 | 27 | The client | The check looks at the cluster. All four runs against a wrong environment had a healthy cluster: three with a plugin that knew a service by its old name, and one with a viewer that pointed at an environment scaled to zero |
| 15 | 7 | A break that stays green | Wednesday's deliberate break was not noticed by the tests. The gap was reported and left, and the recipe does not say what should happen to it |
| 16 | 10 and 21 | Counting the twins that are needed | 16 of the 22 twins were written first. Farhan asked for the issue to be closed and released before the other six existed, and only a question about one line of the agent's status report kept it open |

[Waste and rework][7] has the episodes behind numbers 6, 9, 11 and 13, with times and quotes.

---

# Who kept to the recipe

The differences could suggest that the recipe was the agent's to follow and Farhan's to waive. The transcripts show both of them on both sides.

| When | Who proposed leaving the recipe | Who held to it | Outcome |
|---|---|---|---|
| Thu 23:39 | The agent: rename the eight old Maven goals to the new pattern | Farhan, in the sense of step 12: "we can just create the new ones" | The old goals kept their names until they were deleted |
| Fri 22:06 | The agent: a converter of about 500 lines on top of the blue classes | Farhan, in the sense of step 9: "Full copy" | Green did not depend on blue, and the deletion was a pure delete |
| Fri 23:34 | Farhan: leave blue's two old defects | The agent had recommended step 4: fix them, each with a test | Left, and written into the issue |
| Fri 23:52 | Farhan: no test for the trimmed text block | The agent had recommended step 15 for both fixes | One test |
| Sat 15:31 | Farhan: no issue per consumer | The agent was about to file them, as step 18 says | One issue |

1. In the second row the agent knew which option was the recipe's. Its own description of "Full copy" began: "Follows the recipe's 'copy, do not abstract' strictly." It recommended the other option as "Small and quick": about 500 lines, where the full copy would be about 3,500.
2. Farhan questioned one step and kept it. Asked on Friday at 00:03 what the point of breaking the code on purpose was, the agent answered that it came from step 7 and that the first migration had barely done it. Farhan: "keep it, that's basically TDD RGR which we always do".
3. Three of Farhan's corrections on Thursday night were the same sentence in different words: do what the first migration did. In each of them the first migration's practice was a better guide than the recipe's summary of it.

---

# The scorecard

The recipe's [scorecard][scorecard] left a column for this migration. A third column is added here. It restates the first migration by the definitions this report uses, which [the method page][9] explains.

| Measure | Markdown migration, as published | Markdown migration, restated | This migration |
|---|---|---|---|
| Calendar days, of which preparation | 6, of which 3 | unchanged | 5, of which 3.5 |
| Session hours | 38 | 34.9 in sittings | 20.5 in sittings |
| Hours the agent was running tools | 16.3 | unchanged | 11.7 |
| Prompts and words typed | 366 and 9,412 | 397 and 10,108 | 131 and 3,346 |
| Median prompt | 14 words | 15 words | 11 words |
| Course corrections by the human | about 15 | unchanged | about 10 |
| Longest stretch without a prompt | 76 minutes | 54 minutes | 102 minutes, with two answers to the agent's questions in it. 61 minutes without any input |
| Issues closed | 21 | unchanged | 7: the umbrella, its five steps and one superseded |
| Lines added and removed, whole files | 100,305 and 103,150 | unchanged | 47,226 and 70,561 |
| Share of added lines that were generated | 61% | unchanged | 25% |
| Hand-written main code, net change | +462 lines | unchanged | −2,218 lines |
| Local test runs, and their median | 236, 29 seconds | 202, 30 seconds | 65, 27 seconds |
| Foreground local runs that finished within a minute | 82% | 81% | 97% |
| CI runs green on the first attempt | 91 of 101 | unchanged | 74 of 74 |
| CI collisions from parallel pushes | 3 | unchanged | 0 |
| Release cycles, and QA smoke tests passed | 7 and 7 | unchanged | 6 and 6, one of them after three timeouts |
| Regressions that reached a release | 1 | unchanged | 0 found so far |
| Hours inside waste episodes | 7.8 of 38 | 7.8 of 34.9 | 3.7 of 20.5 |
| Episodes ended by the human asking about time | 5 | unchanged | 1 |
| Runs against an environment in the wrong state | 6 | unchanged | 4 |
| Process rules corrected | 4 | unchanged | 0 |
| Cost at API list prices | about 249 US dollars | unchanged | about 213 US dollars |

1. Almost half of the lines added this week are files that moved to a renamed project almost unchanged. [Lines of specs and code][6] takes the whole-file count apart.
2. "Found so far" means within a few hours. This report was written on the evening of the last release.
3. The last but one row is not an improvement. Last time four rules were corrected on the day their gap was found. This time four gaps were found and no rule was written.

---

# The five numbers the recipe was meant to move

The recipe ended with a prediction:

> A second migration that follows steps 4, 13, 15, 16, 25, 27 and 28 should bring four of them to zero and the hours well below a fifth of the total.

| Number | Markdown migration | This migration | The steps behind it | Were they followed |
|---|---|---|---|---|
| CI collisions from parallel pushes | 3 | 0 | 25 | Yes |
| Regressions that reached a release | 1 | 0 found so far | 15, 16 | 16 yes, 15 no |
| Episodes ended by the human asking about time | 5 | 1 | 28 | Partly |
| Runs against an environment in the wrong state | 6 | 4 | 27 | Yes |
| Hours inside waste episodes | 7.8 of 34.9, or 22% | 3.7 of 20.5, or 18% | 4, 13, 15 | 13 yes, 4 partly, 15 no |

The recipe does not say which step moves which number. The pairing in the fourth column is this review's.

1. **Two of the four reached zero.** The other two fell without reaching it.
2. **The hours more than halved and the share did not.** 18% is below a fifth and not well below it.
3. **The recipe is in the remainder.** The two conversations that its own wording started, numbers 9 and 11 above, account for 96 of the 220 minutes. They were not only waste: the naming pattern for the goals and the definition of the four steps came out of them.
4. **The runs against a wrong environment changed in kind.** None of the four met a cluster in the wrong state, which is what step 27 looks for.
5. **The one question about time changed the rest of the week.** "I'd check every minute to see if it's done" on Thursday at 00:06 is where the 46 watches come from.

## What cannot be concluded

The two migrations are not the same experiment. This one was smaller, changed no grammar, and replaced a file format that nobody types. Most of its new code was a copy of code that already had tests. A lower number in the right-hand column does not prove that the recipe produced it.

## What the transcripts do show

In these cases the agent named the step as it acted, or the result can be set beside the same situation in the first migration.

1. **The baseline (step 4).** The two old defects were known on Wednesday, before anything changed. When they came back in Friday's comparison of blue and green they were recognised at once. In the first migration four old defects surfaced in the middle of the work, and fixing them "cost more time than anything else in the week".
2. **The comparison in one process (step 13).** Four programs, each written before it was needed. Last time the program was written three hours after it was first needed.
3. **One green CI at a time (step 25).** 74 of 74 runs, against 91 of 101.
4. **The check before a run (step 27).** Fifteen seconds found the cluster down before a release began.
5. **The stated diff and the twins check (steps 19 and 21).** Blue was deleted in 24 minutes with no red run. The one slip was exposed by a number of deletions that did not match the number announced.
6. **The time limit (step 28).** One question about time, against five.

---

# What to change in the recipe

One proposal for each difference. The number in the first column is the number of the difference above.

| No. | Step | Proposed change |
|---|---|---|
| 1 | 4 | Add: a defect in code that the migration will delete is fixed only if the new implementation would copy it or the comparison cannot run past it. Otherwise it is written into the issue, with the inputs that trigger it |
| 2 | 18 | Replace "each under its own issue" with: its own issue when a consumer needs more than one sitting, otherwise one line each in the cutover issue |
| 3 | How to use | Replace "paste the checklist into the umbrella issue" with what worked: the umbrella issue links the recipe, and each step issue carries the steps that apply to it from the moment it is created |
| 4 | 2 | Say the order: read the code, then write the issues. Write each issue as the actions the earlier migration took (turn embedded inputs into tables, copy, twin, delete) and name the earlier issue it corresponds to |
| 5 | 15 | Name the moment: when a comparison or a hand test shows a difference, the next action is a spec that fails. A fix that was checked only by running the comparison again is not finished. A difference the human accepts gets a line in the issue |
| 6 | 28 | Extend it from background jobs to every command. Anything expected to take more than a minute runs in the background with a stated duration. A timeout is read before it is retried. A duration taken from a run that failed early is not an expectation |
| 7 | 29 | Give it an owner and a moment: when an issue is closed, the agent lists what it learned that the documentation does not say, and the human answers each item with document, file an issue, or drop |
| 8 | 3 | Add: if a full release has run since the last change, look at what QA is running instead |
| 9 | 6 | Reword it to what was done both times: find the tests whose input is a whole document in the old format and build the same input from small tables, with a dump of the model before and after. Do not rename the old tests. The twins get the new names |
| 10 | 14 and 25 | Say which one wins. Proposed: apply harmless differences first and check them with a diff that shows nothing else. They need a commit of their own only when they are pushed before the real change |
| 11 | Applying it | Move the section out of the recipe and into the umbrella issue of the migration it describes. Add to "How to use": for any other migration the agent first fills in the same table (what is replaced, where it is used, the seam, the consumers, the tests written in terms of it, the real inputs, the equivalence check), and the human reviews it before an issue is written |
| 12 | New, after 5 | Delete from the old implementation what the new one should not carry, as an issue of its own, with green tests before and after |
| 13 | 26 | Add the order of a release: build order, and the client that runs the smoke test before the deploy. Until the project's documentation has a page for the release procedure, the cutover issue carries it |
| 14 | 27 | Add the client: which plugin version will run the test, and which environment the editor points at |
| 15 | 7 | Add: a break that stays green is a missing test. Write it, or record in the issue that it is left out and why |
| 16 | 10 and 21 | Count the old specs first and say in the issue how many get twins now and how many later. The issue that builds the new implementation is closed only when the check of step 21 passes |

Three more things follow from the week and are not differences.

1. **The scorecard needs its definitions beside it.** Session hours as sittings, prompts including those typed while the agent is working, and a test run only when tests ran. [The method page][9] has them.
2. **The recipe's list of what the human does is missing a habit.** Farhan named two or three steps at once, so that the agent did not stop between them: "keep going until you need a decision from me" covered 53 minutes and 114 tool calls. Inside the sittings the agent still waited four times for an answer, 15 to 23 minutes each.
3. **Four things belong in the project's documentation whatever happens to the recipe:** the order of a release, pushes that change only the chart, a rename across two repositories, and how to watch a background job. [Environments, CI and releases][5] describes them.

[recipe]: ../adoc-to-md-markup/recipe
[checklist]: ../adoc-to-md-markup/recipe#the-checklist
[applying]: ../adoc-to-md-markup/recipe#applying-it-to-the-uml-model
[scorecard]: ../adoc-to-md-markup/recipe#the-scorecard
[4]: test-feedback
[5]: environments-and-releases#rules-that-did-not-change
[6]: lines-written
[7]: waste-and-rework
[9]: method#corrections-to-the-first-report
[484]: https://github.com/farhan5248/sheep-dog-main/issues/484
[634]: https://github.com/farhan5248/sheep-dog-main/issues/634
