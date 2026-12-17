---
title: EMF UML to Markdown UML Migration - The Recipe, Reviewed
---

* TOC
{:toc}

---

# How to read this page

The first report ended with a [recipe][recipe]: 29 steps for the next migration, which it named. It was to be the replacement of the EMF UML libraries with a model written as Markdown that has its own Xtext grammar. That is this migration. Another one came first, and [the second report][review2] reviewed the recipe against it, found sixteen differences and proposed sixteen changes.

This page marks the 29 steps a second time, sets the recipe's forecast of this migration beside what happened, and says what became of the sixteen proposals.

1. **The answers are Claude's,** given from the transcripts on the day the work ended. The agent that did the work was Claude too.
2. **This review is less independent than the last one.** The session that writes it is the session that planned the migration on Sunday night: it read the recipe and the review, surveyed the code and wrote the eleven issues. Where that plan was wrong the page says so, and a reader should still assume that it is kinder to the plan than a stranger would be.
3. **A step counts as followed when what it asks for was done,** even if late or after a reminder from Farhan. "Partly" is used for a step whose sentence has two halves, of which one was done.
4. **The recipe page has still not been changed.** The proposals of the second review reached this migration by another road, through the issues. [The last section](#what-to-change-in-the-recipe) proposes changes again.

In this report blue is the EMF UML implementation and green is the Markdown implementation that replaced it.

---

# How the recipe was used

| What the recipe asks | What happened |
|---|---|
| Give the page to the agent at the start, together with the goal | Farhan gave the recipe and the review together on Sunday at 22:51, with the order of the work and before any planning. Three of the four sessions opened the recipe. The fourth fixed one old defect and did not need it |
| Paste the checklist into the umbrella issue | Not done, as the review had proposed. The umbrella issue links both pages, and each step issue named the recipe's steps for its phase from the moment it was created |
| Have the agent write the same report and fill in the scorecard | This report |

Five of Farhan's 117 prompts name the recipe. The agent named it in 27 of its messages, 14 of them with a step number. The session that built green went back to the page on each of its three days: before the copy, before the search for odd characters, before each cutover and before the second deletion.

> Installed (57 tests green). Now the scripted copy of the pit-api classes (recipe step 9): 25 main classes and 20 test impls, renamed.

> Two green goal interfaces have fewer methods than blue, meaning some blue specs using those goal steps have no twin yet. Finding them (recipe step 21 wants a twin for every blue spec).

Two things about the recipe matter for everything below.

1. **It was written for this migration.** Its section [Applying it to the UML model][applying] is a forecast, made on 7 December, of the work that was done between 13 and 17 December. [A section below](#the-forecast-and-the-week) sets the two side by side.
2. **The starting point had moved.** On 7 December only the Interaction model was held in EMF UML. The second migration then moved the State Machine there as well. So this migration replaced two models where the forecast describes one, and the one it does not describe went first each time, as the pilot.

---

# The 29 steps

| Answer | Steps | Which |
|---|---|---|
| Followed | 20 | 1, 2, 4, 5, 8 to 13, 16, 17, 19, 21 to 25, 27, 28 |
| Partly followed | 7 | 7, 14, 15, 18, 20, 26, 29 |
| Not followed | 0 | |
| Did not apply | 2 | 3, 6 |

The middle column of each table below shortens the step. The full wording is in [the recipe's checklist][checklist].

## Before starting

| Step | The recipe says | Answer | Evidence |
|---|---|---|---|
| 1 | Open one umbrella issue that describes the goal, not the plan | Followed | [#639][639] was created on Sunday at 23:43 with the goal, Farhan's two reasons, what must not change, and the four phases that Farhan had named. What each step involves is in the step issues |
| 2 | Have the agent survey how the old thing is used and which open issues touch it, and turn the result into one issue per step | Followed | The code was read first this time, from 22:55, and 109 open issues after it. Six issues were created and five rewritten 48 minutes later. Three numbers of the survey were wrong, and one of the issues turned out to have no work in it |
| 3 | Run one full release to QA before changing anything | Did not apply | QA was running the last release of the second migration, and the code had not changed since. The baseline began with a look at what QA was running, which is what the review had proposed for this case |
| 4 | Run the equivalence check on the old system alone and fix what it finds, each fix with its own small test | Followed | Monday 10:02 to 10:31, in a session of its own, before any change. Both diffs were empty and no defect was found. Two differences that a later comparison would meet were written into the umbrella issue. The check covered one direction of the pipeline |
| 5 | Close the backlog issues that the migration would trip over | Followed | Two issues were closed as not planned and five were rewritten. [#607][607], a defect from July in the way a step is stored, was fixed in blue first, specs before code, so that green would copy the settled code |

## Prepare the tests

| Step | The recipe says | Answer | Evidence |
|---|---|---|---|
| 6 | Find the tests written in terms of the thing being replaced and rewrite them in neutral terms, with a dump of the model before and after | Did not apply | The survey looked and found none: every spec builds and checks the model through tables. The umbrella issue says "there is nothing to uncouple (recipe step 6)". This goes by the wording that the review proposed. By the recipe's own wording the answer would be "not followed", because blue's specs kept their words and were not touched |
| 7 | Prove that the tests can fail: break the old implementation on purpose in two or three places | Partly | Every new test was seen red before its code existed. Where tests passed on their first run, in the grammar project on Tuesday night, the agent broke the new code on purpose four times, until each of them had failed. Blue was never broken on purpose. Farhan dropped that for the twins |

## Build the new beside the old

| Step | The recipe says | Answer | Evidence |
|---|---|---|---|
| 8 | Show the human three to five real samples in the new format before writing code, and decide the names at the same time | Followed | Two hours and 22 prompts on Tuesday, on samples that a script rendered from the real models. The file ending, the project and the grammar were named in the same sitting. The marker in the names of everything else that is green had been fixed a migration earlier, and is now being removed |
| 9 | Create the new project as a scripted copy of the old one and accept the duplication | Followed | The grammar project began as a scripted copy of the Cucumber grammar project. Green's classes were copied from blue's by script, for both models. Eleven classes that had sat directly on the UML library were written again. Git pairs 508 green files with a deleted blue one |
| 10 | Write twin specs: the same test cases, changed only where the format shows | Followed | 22 twins for the State Machine and 45 for the Interaction, by script. They differ from the originals in the names of the suite, the goal and the model file |
| 11 | See the twins fail for the expected reason, then make them pass | Followed | Red before green in seven of the eight pieces, each announced and checked: "43/43 twin tests fail only because the two new goals aren't bound". The services of the State Machine were compiled against their twins and not run until the code was complete |
| 12 | Add the service endpoints and plugin goals for the new format and keep the old ones | Followed | Five new routes and eight new Maven goals beside the old ones. During the overlap the modules had 1,239 tests, against 862 before and 921 after |

## Prove equivalence

| Step | The recipe says | Answer | Evidence |
|---|---|---|---|
| 13 | Write a throwaway program that runs old and new over every real input in one process | Followed | One for each model, and a third that put 672 real files through the grammar. The first found five lines that 140 passing tests had not. The second compared 256 documents and found no difference |
| 14 | Commit harmless differences on their own, so that later comparisons show only real ones | Partly | Monday's change in the order of five test cases went into a commit with the model that caused it, after a check that the lines were the same. A second copy of that file was left behind and turned up in a comparison on Wednesday. And one difference that was taken to be harmless was not: the order of the transitions |
| 15 | For every difference, write the smallest test that shows it before touching the code | Partly | The five lines got a test case that was red at 17:48 and green at 17:50. The heading levels were changed in 17 tests before the lexer. The order of the transitions got no test. It was put right in a script that was thrown away the same evening |
| 16 | Before changing a rule, search the real inputs for every shape it applies to and put the odd ones in a test | Followed | The models and the specs were searched for the characters that could confuse the lexer, four minutes after its first draft and before its 25 tests, which use the text that was found. It was repeated on Wednesday, when green for the State Machine was compared with blue |
| 17 | Run the comparison on the cluster once, at the end | Followed | The tests of all nine projects were regenerated through green on dev on Wednesday at 20:25, and again on QA on Thursday at 08:31 before the consumers were switched. Neither run changed a file |

## Switch the consumers

| Step | The recipe says | Answer | Evidence |
|---|---|---|---|
| 18 | Switch one consumer at a time, each under its own issue: specs first, then red, then green | Partly | One line for each consumer in the two cutover issues, as the review had proposed, and no issue of its own. Red and then green for the one consumer that has specs: Darmok's were changed first, and 81 of its 105 tests failed before its code was switched |
| 19 | After each switch regenerate everything downstream. State the expected diff first, then read the actual one | Followed | Every regeneration and every deletion was preceded by what git should show. "The diff matches the prediction exactly: 12 features plus the steps class and interface." |
| 20 | Have the human use anything that has no automated test | Partly | Farhan tested the viewer by hand four times on Monday and once after the first cutover, and read the diff of the model in git. For the second cutover Farhan waived the hand test in favour of a script run without a diff |

## Decommission

| Step | The recipe says | Answer | Evidence |
|---|---|---|---|
| 21 | Check that every old test has a twin before deleting it | Followed | The test-case names of the 22 pairs and of the 45 pairs of specs were compared before each deletion, the second time in order. While green was being built, the generated code had already shown that four blue specs had no twin. The check looks at specs: six unit tests of one service went without a counterpart |
| 22 | Phase A: move every remaining consumer and push. The gate is green CI in every repository | Followed | Both cutovers stopped at the gate. Farhan's prompt on Thursday reads "start phase B once CI is green" |
| 23 | Phase B: delete the old thing. Nothing should notice | Followed | About 23,600 lines went from six repositories in eight minutes on Wednesday, and about 24,800 from five repositories in 33 minutes on Thursday. Every local build passed. One CI run noticed |
| 24 | Search every repository for the old name, and check on QA that the old route is gone and the new one answers | Followed | Both times, with the exceptions listed in the issue: one after the first deletion and nine after the second. On QA the old routes returned 404 and the new ones 200 |

## All the way through

| Step | The recipe says | Answer | Evidence |
|---|---|---|---|
| 25 | One commit per issue per repository, amended until pushed. Push in build order and wait for one green CI at a time, with no exceptions | Followed | Every push to a repository with CI was one commit. 59 of the 60 CI runs were green on the first attempt and no two ran in the shared environment at once. The chart was pushed before the services twice, for a stated reason. #607 has four commits in one repository, and each cutover issue has one for each phase |
| 26 | Release and deploy to QA after each step that leaves the system working | Partly | Four of the six releases were deployed to QA and smoke-tested. Monday's release of #607 was not deployed, and the viewer was not released after its cutover |
| 27 | Before any run against a cluster, spend ten seconds checking what the cluster is running | Followed | 17 times by name from Wednesday on, and without the name on Monday. No run went against an environment in the wrong state |
| 28 | Say how long each background job should take. Report when it has taken twice that. Stop a run that is known to be doomed | Followed | Durations were stated, and the agent stopped the one run that could not succeed after five minutes. The look at every job once a minute came back only after Farhan asked for it on Wednesday |
| 29 | When a rule turns out to be wrong or missing, change the documentation the same day | Partly | One rule was written into the process documentation on the day it was found, and pages that named the old model file were corrected with the cutover. Then Farhan stopped it, and 13 suggestions stayed in the conversation |

---

# The forecast and the week

The recipe's section on this migration ends with nine numbered points. They were written before the second migration and ten days before this one ended.

| No. | The recipe said | What happened |
|---|---|---|
| 1 | Step 4 is cheap here and worth doing first: regenerate every project's tests, and git must show no diff | Done first. Ten and a half minutes for nine projects, and no file changed |
| 2 | Step 6 is the main preparation. The 38 specs that assert on the `.uml` file are this migration's version of the issue that prepared the specs of the first. Decide whether their vocabulary stays, and change the specs while the old model is still underneath | Not done and not needed. The specs assert through tables, and none holds a whole model file. Their words stayed, because the new format is a shorthand for UML and uses the same words. The twins took the new file names |
| 3 | Step 8 needs more care than it did. A grammar for the model is a new design. Render real models in the proposed syntax, and settle how the stored model relates to the spec files | Done, and it took more of Farhan's words than any other piece of work: 1,345 of the 3,569. The five kinds of sample that the recipe lists were found among 672 real files on Wednesday. The relation to the spec files was settled narrowly: one model file for each spec file, at the same path |
| 4 | Step 9 has a ready source: a copy of the `UML*` classes, or a copy of the Markdown grammar project's implementation | The first. The classes were copied, and the eleven that had sat on the UML library were written again |
| 5 | Steps 10 to 12 are twins of the 38 specs, differing in the name of the model file and in nothing else | 45 twins, because seven specs of another folder use the same goals. They differ in names. A directory stands where blue named one file, because the model is now one file for each class |
| 6 | Step 13 is a dump comparison in one JVM that runs in minutes and should be the daily check | A dump comparison in one process: 13 minutes for ten sets of specs. It ran once for the Interaction and twice for the State Machine. There was no daily check, because green for each model was built in one evening |
| 7 | Step 16 applies to escaping. Search the specs for each odd character and put one of each in the twin specs before writing the lexer | The search came four minutes after the lexer's first draft. The characters went into the lexer's own tests and into three real model files that the grammar's tests read and write back. The twin specs still say "hello". One case was missed: a line that holds only spaces |
| 8 | Step 20 covers the two reasons for the migration. Someone has to read a model diff in git and judge whether it is reviewable, and something written in TypeScript has to read the model | Both were tried on the samples on Tuesday, by the agent, and both on the real thing on Wednesday: the viewer's new parser, and Farhan, who "saw the diff in git" |
| 9 | Steps 22 and 23 end with the EMF dependencies gone from the build files, the `.uml` file name gone from the specs and the search for `org.eclipse.uml2` returning nothing | The UML library is in no build file and no import. Nine exceptions to the search for the old names are listed in the issue. The modelling core under the UML library stays, because Xtext is built on it as well |

1. **The forecast was right about the shape and wrong about the weight.** It put the weight on the specs (point 2). The weight was in the design of the format (point 3) and, before that, in an old defect of the other model.
2. **Its wrong point still cost time.** On Tuesday a subagent summarised the recipe for the session that was about to build green, and the summary came back with "The main prep is the issue 44 equivalent". The umbrella issue had said two days earlier that there was nothing to uncouple. [Waste and rework][7] has the 44 minutes that followed.
3. **Point 8 was moved forward, and its result was not passed on.** The planning session proposed on Sunday to try both reasons on the samples, before any code. On Tuesday at 22:51 the agent changed one sentence in a copy of the real model: one line of about 900 characters in the XMI file, and one line of about 165 in the Markdown file. It also widened one cell of a table: one line in XMI and five in Markdown, because the whole table is padded again. A parser of 65 lines of TypeScript read all 327 states. Farhan got one clause of this, "the git-diff and TypeScript checks", in a list of finished tasks.
4. **The migration ends with tests of the kind that step 6 removes.** One test case of the State Machine and two new suites of the Interaction give and check whole `.uml.md` files as text blocks. That was done on purpose, to pin the layout of a file, which a table cannot show. The next change to this format will start with a step 6 that this one did not need.

---

# What became of the sixteen proposals

The second review proposed one change for each of its sixteen differences. None was made to the recipe page. The planning session read the review on Sunday and wrote most of them into the issues.

| No. | The proposal, shortened | This time |
|---|---|---|
| 1 | A defect in code that will be deleted is fixed only if green would copy it. Otherwise it is written down | Applied. #607 was fixed first because green would copy it. Two old defects that Thursday's comparison found in blue and green alike were written into the issue |
| 2 | One line for each consumer in the cutover issue, and an issue of its own only for a consumer that needs more than one sitting | Applied, in those words, in both cutover issues |
| 3 | The umbrella links the recipe and each step issue carries its steps | Applied |
| 4 | Read the code, then write the issues, as the actions the earlier migration took, and name the earlier issue | Partly. The code was read first and every issue names its counterpart. One issue was written as a goal, "Define the seam", and had no work in it |
| 5 | When a comparison shows a difference, the next action is a spec that fails | Partly. In the text of both green issues. Done for the five lines, not for the order of the transitions |
| 6 | A stated duration for every command, and anything longer than a minute in the background | Partly. 48 commands ran in the background. 24 commands still ran in the foreground for a minute and a half or more, and one of them reached the ten-minute limit of the tool, without loss |
| 7 | At each close the agent lists what the documentation does not say, and the human answers each item | Partly. The agent listed. Farhan answered once for all items: list them at the end |
| 8 | If a full release has just run, look at what QA is running | Applied |
| 9 | Step 6 means: turn whole documents in test inputs into tables, and do not rename the old tests | Applied as a check, which found nothing to turn |
| 10 | A harmless difference needs a commit of its own only when it is pushed before the real change | Applied without being named, on Monday |
| 11 | The agent fills in the table of what is replaced, and the human reviews it before an issue is written | Partly. The table is in the umbrella issue, for both models. It was written in the same minutes as the issues, and nobody reviewed it first |
| 12 | Delete from the old implementation what the new one should not carry, before the copy | Partly. Done for the State Machine: the code that read the old shape of a step went on Monday. Dropped for the Interaction, where nobody looked for unused code before the classes were copied |
| 13 | The client that runs the smoke test is released before the deploy | Applied, as a checkbox in both cutover issues, in all four cycles |
| 14 | The check before a run also looks at the client | Applied. No run met a wrong environment. The check also found that the smoke test runs an older plugin than the one just released, and that was left |
| 15 | A deliberate break that stays green is a missing test | Did not come up. Every deliberate break went red |
| 16 | Count the old specs first, and close the green issue only when every one has a twin | Applied, with one count that was wrong: 38 where there were 45 |

Nine were applied, six partly, and one did not come up.

The second review also named four things for the project's documentation.

| Lesson of the second migration | This time |
|---|---|
| The order of a release | In the checkboxes of two issues. The release procedure is still in no document, and the agent had to find it again three times |
| A push that changes only the chart starts no CI | Written into the process documentation on Wednesday at 21:14 |
| A rename across two repositories needs an artefact published by hand first | Did not come up. The next issue, [#646][646], is a rename across the repositories |
| Watch a background job once a minute | Not written down, and lost. Farhan had to ask for it again |

---

# The differences

There are eighteen differences between the recipe and the week. They are listed by cause, and the numbers are used again in the last section.

## Farhan decided otherwise

| No. | Step | The difference | Why, and what it cost |
|---|---|---|---|
| 1 | 7 | Blue was to be broken on purpose in two or three places. It was not | Farhan, Tuesday: "if we generate the test automation and they pass, that's suspicious, so new need for mutation for the new clone". A twin is generated before its code exists. What step 7 also looks for, behaviour that no spec checks, was left to the comparison of blue and green. No cost was seen |
| 2 | 20 | The human was to use whatever has no automated test. For the second cutover Farhan did not | "I didn't test but if you ran the scripts and there's no diff it's fine". The agent ran one script as written before it pushed. No cost was seen in the hours since |
| 3 | 29 | The documentation was to change on the day a gap was found. After one rule it did not | Farhan, Wednesday: "don't commit any process review changes, just list your suggestions in the end". Thirteen suggestions are in the conversation and in no issue. One of them was already named in the second migration |

## The agent did not do what it had read

| No. | Step | The difference | Why, and what it cost |
|---|---|---|---|
| 4 | 2 | The survey was to say how the old thing is used. Three of its numbers were wrong: 20 casts where there were five, 38 specs to twin where there were 45, and 108 test cases where there were 111 | The casts were the reason [#640][640] existed. It was closed after 44 minutes of conversation, without a commit. The agent's first pass twinned 41 specs. The generated code showed that four more were needed, and they were added within minutes |
| 5 | 13 and 14 | A comparison was to show every real difference. The check of the converted model file sorted both sides before it compared them | It hid the one defect of the first cutover. The cost was three minutes, because a comparison of real requests was already planned for the same hour |
| 6 | 15 | A failing test was to come before each fix. The order of the transitions got none | The fix was in a script that no longer exists. The order of the transitions in the file now decides the ids of the states after an edit, and no test says so |
| 7 | 21 | Every old test was to have a twin before it was deleted. Six unit tests of the Interaction service had none | The check compares spec files, and these tests were written by hand. Five of them tested how the blue controller reports an exception. The transcripts have no discussion of them |
| 8 | 26 | Every step that leaves the system working was to reach QA. Monday's release was not deployed, and the viewer was not released after its cutover | Nobody asked, and the agent did not propose it. QA got the changes of #607 two days late. The last released viewer reads the old file and calls routes that QA stopped serving on Wednesday night |

## The recipe's own text

| No. | Step | The difference | Why, and what it cost |
|---|---|---|---|
| 9 | The page | The review's changes were to go into the recipe. The page is unchanged | A session that reads the recipe gets the wording of 7 December. Tuesday's summary of it reopened a question that the umbrella issue had closed. It is part of the 44 minutes under number 4 |
| 10 | 14 | "Harmless differences (whitespace, ordering)" | The two real differences that this migration's comparisons found were one of each: five lines of spaces, and the order of the transitions. Neither was harmless. The first loses characters of a text block and the second changes ids |
| 11 | 4 | The baseline regenerates the tests from the specs | The other direction, from Cucumber files back to specs, was first run on Thursday, as a comparison of blue and green. It met two old defects that both share. One of them sent a run into a loop of retries: six minutes, of which four were lost |
| 12 | 22 and 23 | The gate is green CI, and nothing should notice the deletion | CI builds without the clean step and every local build has it. The one red run of the migration came from that: 19 minutes, of which 13 were lost |
| 13 | 25 | "One commit per issue per repository" | It cannot hold for an issue with two phases and a gate between them, or for one that is pushed in stages while its design is tested by hand. Each push was one commit, which is what the rule protects. No cost |
| 14 | 28 | "Report when it has taken twice that" | On Wednesday the agent offered exactly this for a ten-minute build. Farhan: "I'd check every 60 s to see if it's stuck". It is the correction of the second migration, made again. No cost, because nothing was stuck |
| 15 | 26 and 27 | A smoke test after each deploy | The smoke test runs the plugin version that the specs project pins. Twice that was an older version than the one just released, and the agent said so and went on |

## Things the recipe has no step for

| No. | Step | The difference | Why, and what it cost |
|---|---|---|---|
| 16 | New, after 8 | Every real file through the new format before the code that uses it | Step 8 asks for three to five samples. On Wednesday 672 real files were written in the new format, parsed and saved back before the first green class of that model existed. Farhan's next prompt released 89 minutes of work: "with the step 8 work done, it's unlikely we'll run into failing tests that need a decision from me" |
| 17 | New | A list of the agent's own choices at the end of a piece of work | The agent ended its report on the grammar with four items headed "My choices, for review". Farhan's first prompt of the next morning took up the second, and the grammar was changed in 23 minutes, before anything was built on it |
| 18 | 8 and 24 | The names of green once blue is gone | The marker that told green from blue is in 168 classes, eight goals, five routes, three queues and 69 spec names. With blue gone it tells nothing. [#646][646], created an hour after the last release, removes it everywhere |

[Waste and rework][7] has the episodes behind numbers 4, 5, 11 and 12, with times and quotes. [How the tests carried the migration][4] has number 10 under "The lesson of Wednesday night".

---

# Who kept to the recipe

As in the second migration, both of them are on both sides.

| When | Who proposed leaving the recipe | Who held to it | Outcome |
|---|---|---|---|
| Sun 23:20 | The agent: take one model at a time through all four phases | Farhan: "We should stick with the recipe and follow the phases" | The grammar held both models before either was switched, and the format was settled once |
| Mon 12:27 | Farhan: no spec for a new field in the editor's requests | The agent had proposed the spec first | The field went in without a test case. The editor is tested by hand |
| Tue 20:17 | The agent: change blue's test code now, so that green can use it | Farhan, eight minutes after agreeing, in the sense of steps 9 and 10: "I think we just cloned all the specs" | Blue was not touched |
| Tue 20:34 | Farhan: no deliberate breaks for the twins | The agent had kept step 7 as the one task left in the issue, and then agreed | Dropped |
| Wed 19:55 | The agent's first pass had left four blue specs without a twin | The agent: "The 3-spec choice was mine, not a rule; recipe step 21 wants every blue spec twinned" | 45 twins |
| Wed 22:51 | Farhan: no changes to the process documentation | The agent had written one rule that evening | Thirteen suggestions in the conversation |
| Thu 09:00 | Farhan: no hand test | The agent ran one script as written before pushing | No diff |

1. Three of Farhan's four decisions to do less put a check that already existed in the place of a step: the hand test of the editor, red before green, and a script without a diff.
2. In the first row the agent had read Farhan's own order of the issues, "first 480, next 633", as an order of work. Its answer to the correction: "Your reading is the better plan and is what the recipe says".
3. The first migration was again a better guide than the recipe's summary of it. Tuesday's conversation ended when Farhan remembered what had been done then. On Wednesday Farhan made it a rule for the session: "remember to compare it to the adoc to md migration if the recipe doens't fill in the blanks".

---

# The scorecard

The recipe's [scorecard][scorecard] left one column open. The second report filled it and restated the first migration by its own definitions. This is the same table with a fourth column. [The method page][9] has the definitions.

| Measure | Markdown migration, restated | GraphML migration | This migration |
|---|---|---|---|
| Calendar days, of which preparation | 6, of which 3 | 5, of which 3.5 | 5, of which 2.5 |
| Session hours, in sittings | 34.9 | 20.5 | 20.4 |
| Hours the agent was running tools | 16.3 | 11.7 | 11.8 |
| Prompts and words typed | 397 and 10,108 | 131 and 3,346 | 117 and 3,569 |
| Median prompt | 15 words | 11 words | 21 words |
| Course corrections by the human | about 15 | about 10 | about 8 |
| Longest stretch without a prompt | 54 minutes | 102 minutes, with two answers to the agent's questions in it. 61 minutes without any input | 89 minutes, without any input |
| Issues closed | 21 | 7: the umbrella, its five steps and one superseded | 9: seven steps as done and two as not planned. The umbrella stays open |
| Lines added and removed, whole files | 100,305 and 103,150 | 47,226 and 70,561 | 76,088 and 47,421 |
| Share of added lines that were generated | 61% | 25% | 44% |
| Hand-written main code, net change | +462 lines | −2,218 lines | +2,359 lines |
| Local test runs, and their median | 202, 30 seconds | 65, 27 seconds | 61, 24 seconds |
| Foreground local runs that finished within a minute | 81% | 97% | 98% |
| CI runs green on the first attempt | 91 of 101 | 74 of 74 | 59 of 60 |
| CI collisions from parallel pushes | 3 | 0 | 0 |
| Release cycles, and QA smoke tests passed | 7 and 7 | 6 and 6, one of them after three timeouts | 4 and 4. Two more releases were not deployed |
| Regressions that reached a release | 1 | 0 found | 0 found so far |
| Hours inside waste episodes | 7.8 of 34.9 | 3.7 of 20.5 | 2.6 of 20.4 |
| Episodes ended by the human asking about time | 5 | 1 | 0 |
| Runs against an environment in the wrong state | 6 | 4 | 0 |
| Process rules corrected | 4 | 0 | 1 |
| Cost at API list prices | about 249 US dollars | about 213 US dollars | about 235 US dollars |

1. Preparation ended on Tuesday at 20:41, 44 minutes into that evening's sitting. It took 7.4 of the 20.4 session hours. In the second migration it took 13.1 of 20.5.
2. More than half of the lines added this week are green files that git pairs with a deleted blue file. [Lines of specs and code][6] takes the whole-file count apart.
3. The baseline of this migration regenerated every test from the released code of the second, a day and a half after its last release, and no file changed. It did find one trace of the second migration's conversion: five states that the model file stored twice. They changed no generated file.
4. "Found so far" means within hours. This report was written on the day of the last release.
5. One rule was written on the day its gap was found. Thirteen more gaps were named and no rule was written for them.

---

# The five numbers the recipe was meant to move

The recipe ended with a prediction:

> A second migration that follows steps 4, 13, 15, 16, 25, 27 and 28 should bring four of them to zero and the hours well below a fifth of the total.

| Number | Markdown migration | GraphML migration | This migration | The steps behind it | Followed this time |
|---|---|---|---|---|---|
| CI collisions from parallel pushes | 3 | 0 | 0 | 25 | Yes |
| Regressions that reached a release | 1 | 0 found | 0 found so far | 15, 16 | 16 yes, 15 partly |
| Episodes ended by the human asking about time | 5 | 1 | 0 | 28 | Yes, after a reminder |
| Runs against an environment in the wrong state | 6 | 4 | 0 | 27 | Yes |
| Hours inside waste episodes | 7.8 of 34.9, or 22% | 3.7 of 20.5, or 18% | 2.6 of 20.4, or 13% | 4, 13, 15 | 4 and 13 yes, 15 partly |

The pairing of steps and numbers is the second review's.

1. **All four are at zero,** one migration later than the recipe predicted.
2. **The share of time in episodes fell from 22% to 18% to 13%.** That is below a fifth. Whether two thirds of a fifth is "well below" is for the reader to say.
3. **Half of what is left is conversation again.** The scope of one issue and one explanation took 72 of the 156 minutes. The larger of the two began with an issue that restated the review, and with a summary of the unchanged recipe.
4. **Waiting on machines is down to 25 minutes,** in one red CI run and one loop of retries. Both are in the list of differences, as numbers 11 and 12, and both come from a check that covered less than it seemed to.
5. **Farhan did ask about time once,** on Wednesday at 18:12, and nothing was stuck. All 54 watch jobs of the migration were started after that prompt.

## What cannot be concluded

The three migrations are not the same experiment. This one had a new grammar to design and two models to move, and most of its new code was again a copy of code that already had tests. The same person and the same agent did all three within sixteen days, each time with the reports of the earlier ones to read. The numbers fell from the first migration to the second and from the second to the third, and practice explains that as well as the recipe does.

The session that marked the steps also wrote the plan they are marked against.

## What the transcripts do show

In these cases the agent named the step as it acted, or the result can be set beside the same situation in an earlier migration.

1. **The baseline (step 4).** It ran before anything changed. The two things it wrote down were in the agent's list of tasks when the first comparison of blue and green was planned, two days and one session later.
2. **Samples and real files (step 8).** Tuesday's 22 prompts changed samples. After the grammar existed it was changed once, in 23 minutes. The 89 minutes without a prompt followed the check of 672 files.
3. **The comparison in one process (step 13).** It was started two minutes after green's first passing run, and found the five lines of spaces that 140 tests had not.
4. **One green CI at a time (step 25).** 59 of 60 runs, and no collision in two migrations.
5. **The check before a run (step 27).** Seventeen times by name, and no run against a wrong environment, where there had been six and four.
6. **The twins check (step 21).** The agent named the step when it added the four missing twins, without a prompt.
7. **The order of a release (the review's proposal 13).** A checkbox in two issues, and all four cycles went in that order. In the second migration the wrong order had cost 22 minutes.

---

# What to change in the recipe

One proposal for each difference. The number in the first column is the number of the difference above.

| No. | Step | Proposed change |
|---|---|---|
| 1 | 7 | Replace "break the old implementation" with what was done: every new test is seen red before it is green, and code is broken on purpose only where a test passes on its first run |
| 2 | 20 | Add: a hand test can be replaced by a run of the thing as the human would run it, the script and not the commands inside it, with the expected diff stated first. The issue says which of the two it was |
| 3 | 29 | Let the answer wait, and not the list. The agent adds each gap to one issue as it finds it, and the human answers the items after the last release |
| 4 | 2 | Add: every number in an issue comes with the search that produced it, and the first task of the issue is to run that search again |
| 5 | 13 | Add: compare records in the order the files have them. A comparison that sorts or normalises says so in its output |
| 6 | 15 | Add: when the fix goes into a file or into a script that will be thrown away, the test goes to the rule that the file broke. Here it is a test case that moves an edge and compares the ids |
| 7 | 21 | Say tests, and not specs. List the test classes that are not generated from a spec and will be deleted, and give each a counterpart or a line in the issue |
| 8 | 26 | Add: a release that is not deployed is named in the issue, with the reason. A consumer that was switched is released with the others, or the issue says which release will carry it |
| 9 | How to use | Change the page. Until then: read the latest review together with the recipe, and where they differ the review counts |
| 10 | 14 | Drop the two examples. Add: a difference is harmless only for the readers it was checked against. Before calling one harmless, list what reads the file: the grammar, the converters, the service, the editor |
| 11 | 4 | Add: the baseline covers every direction that the migration will switch, also the ones that are seldom run |
| 12 | 22 | Add to the gate: before a push that deletes files, run the build the way CI runs it |
| 13 | 25 | Replace "one commit per issue per repository" with "one commit per push": one for each phase of a cutover, and one for each stage of an issue that is tested by hand between pushes |
| 14 | 28 | Replace "report when it has taken twice that" with what Farhan has now asked for in two migrations: look at every background job once a minute, and say what it is doing |
| 15 | 27 | Give the check of the client an expected answer: the smoke test runs the plugin that was just released. If the specs project pins an older one, move the pin first |
| 16 | 8 | Add a second half: after the samples, render every real input in the new format by script and put it through the parser before any code depends on the format. Keep the largest real file as a test file of the grammar |
| 17 | What the human does | Add: the agent ends each piece of work with a short list of the choices it made that nobody asked for, and the human reads it before the next piece is built on them |
| 18 | 24 | Add a last step to the decommission: give green the plain names that the deletion of blue has freed. Count it in the umbrella issue from the start |

Four more things follow from the week and are not differences.

1. **Farhan's own hindsight is about the order of the larger plan.** On Wednesday night Farhan sorted the remaining work into three kinds, and the third was the transform from one model to the other, "which in hindsight should have been part of the prep work". The transcripts do not say more. It is [#478][478], and the recipe's step 5 is the place where such a question belongs: what, besides old defects, should be out of the way before green is built.
2. **Writing every issue on the first night worked better than last time and still cost one conversation.** The planning session had advised to break the work down "only one step ahead". Farhan asked for the whole table, and of the seven step issues one was closed without work, one was widened, and the counts in three had to be corrected.
3. **The lesson about renames is about to be needed.** The second migration learned that a rename across repositories needs an artefact published by hand first. It is in the second report and in no document that a session reads when it starts.
4. **The session that plans should not be the session that reviews.** This report could not avoid it. The next one can.

[recipe]: ../adoc-to-md-markup/recipe
[checklist]: ../adoc-to-md-markup/recipe#the-checklist
[applying]: ../adoc-to-md-markup/recipe#applying-it-to-the-uml-model
[scorecard]: ../adoc-to-md-markup/recipe#the-scorecard
[review2]: ../graphml-to-uml-model/recipe-review
[4]: test-feedback#the-lesson-of-wednesday-night
[6]: lines-written
[7]: waste-and-rework
[9]: method#definitions
[478]: https://github.com/farhan5248/sheep-dog-main/issues/478
[607]: https://github.com/farhan5248/sheep-dog-main/issues/607
[639]: https://github.com/farhan5248/sheep-dog-main/issues/639
[640]: https://github.com/farhan5248/sheep-dog-main/issues/640
[646]: https://github.com/farhan5248/sheep-dog-main/issues/646
