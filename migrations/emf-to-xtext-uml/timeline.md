---
title: EMF UML to Markdown UML Migration - Timeline
---

* TOC
{:toc}

---

# When the work happened

All times are Eastern Standard Time. The work was done on two evenings, two long days and one morning.

<img src="images/when-the-work-happened.svg" alt="Five rows, one per day from 13 to 17 December. Blue bars show when the agent was running tools and orange ticks show each human prompt" style="width:100%;height:auto">

The GraphML migration ended on Saturday 12 December at 20:17. This migration started 21 hours later with a question about an old defect. Its umbrella issue, [#639][639], was created that night.

The seven repositories are `sheep-dog-main` (skills and top-level docs), `sheep-dog-specs` (the specs and the documentation site), `sheep-dog-core` (grammars and libraries), `sheep-dog-svc` (REST services), `sheep-dog-cli` (Maven plugins), `sheep-dog-ide` (editor extensions) and `sheep-dog-ops` (charts, workflows and deploy scripts).

Four sets of words are used on every page of this report.

1. **The two models.** The State Machine is the graph model: a tree of every path through a set of specs. It is edited in a graph viewer in VS Code, and the spec files of one project are generated from it. The Interaction model is what every spec file is converted to before the Cucumber tests are generated from it. The library `pit-api` holds the first and `pst-api` the second.
2. **Blue** is the old implementation. It held both models with the Eclipse UML library, which the project calls EMF UML, and saved them as XMI in `.uml` files. **Green** is the new one. It writes the same models as Markdown in `.uml.md` files and reads them with a parser that Xtext generates from a new grammar, UmlMark.
3. **Twin specs** are copies of the blue test suites that run against green. They differ from the originals only in the names that have to differ.
4. **The recipe** is the list of [29 steps][recipe] that the first migration ended with. **The review** is the [page of the second report][review] that marked each step and proposed sixteen changes.

---

# Preparation: Sunday to Tuesday

The umbrella issue has four phases, which Farhan named on Sunday night: clean up, prepare for blue and green to live side by side, build green, cut over and decommission blue. The first two took until Tuesday at 20:41.

## Sunday 13 December, 17:32 to 23:53

1. **17:32 to 17:34, an old defect.** Farhan's first prompt named the goal, "the replacement of emf with a custom xtext uml md grammar", and asked whether [#607][607] had been fixed in the meantime. It had not.
2. **22:51 to 23:15, the backlog.** Farhan gave the order of the four issues that were already in the milestone and asked for two things: an approach based on the recipe and the review, and a list of the UML issues outside the milestone. The agent read both pages, the milestone and the open issues, and came back with eight groups of issues. Farhan answered each group in one line. Two issues were closed as not planned ([#387][387] and [#431][431]), #607 became part of the preparation, and the rest were left alone.
3. **23:15 to 23:37, the phases.** Farhan asked for a table of the issues "by the 4 phases in the recipe". The agent's table had a column that suggested another order of work, and Farhan did not take it: "We should stick with the recipe and follow the phases".
4. **23:37 to 23:50, eleven issues.** "OK, update/create issues and set the milestone too". Six were created: the umbrella #639, [#640][640] for the seam, [#641][641] for the grammar, [#642][642] and [#643][643] for the two cutovers, and [#644][644] for work that comes afterwards. Five were rewritten: [#480][480], [#633][633], [#472][472], [#478][478] and #607. Each step issue names the recipe's steps in its checklist, and the umbrella issue has the table of what is replaced by what that the review had asked for.
5. **23:52, one more question.** "before we re-invent the wheel, C4 is a lightweight version of UML isn't it?" Farhan also asked whether it has a Markdown form and whether it covers state machines. The answer was no on all three counts, and the plan stayed.

## Monday 14 December, 10:02 to 19:56

Two sessions ran side by side for the first half hour, one for the baseline and one for #607.

1. **10:02 to 10:31, the baseline.** "read #639 and start with the baseline". This is the recipe's step 4, and it came before any change. The State Machine was converted to spec files and back with an empty diff. The tests of all nine projects were regenerated on QA in ten and a half minutes, and no file changed. No defect was found. The agent wrote down two things that a later comparison of blue and green would run into: the conversion adds a blank line to fifteen suite descriptions by design, and in three places the model file had two sibling states with the same content. Farhan asked how a trie could have duplicates, and the agent showed that the 90 paths through the model were the same either way.
2. **10:04 to 12:07, #607 in the library.** The defect dated from July: a step whose table rows have different numbers of cells lost the extra cells, and two steps with the same name and different columns could not be told apart. Farhan's design came at 10:13 in 101 words. It starts: "I'm thinking we need to have a vertex represent a single step with a table of values". The plan was in the issue at 10:57. Eight spec files were rewritten and committed at 11:18. The regenerated tests were red with 11 of 70 failing at 11:37, six were still failing at 11:46, and all 70 passed at 11:58. The library was pushed at 12:07.
3. **12:12 to 12:33, the service.** Its 69 integration tests passed on dev, twice, in about two and a half minutes each.
4. **12:40 to 13:00, the viewer.** Farhan wanted the editor to look the same, so the viewer got a wrapper that shows each cell of a step's table as its own node. The viewer has no automated tests. The agent wrote a throwaway program that drives the viewer's code against the service on dev: 18 checks at first, 71 by the afternoon.
5. **13:11 to 15:44, hand tests and design.** Farhan asked what two buttons had done before, and the agent answered that it had only proposed them. "I don't understand, I'll have to play around with the system to do so". Farhan tested for an hour and a half and came back with questions. One explanation had to be given twice, because the word "vertex" stood for two things. Out of the conversation came the ids of the nodes, a rule for when a new parameter starts a new row, and a new section in the viewer for a whole step. All three were built before the push.
6. **15:54 to 16:05, the model file.** The service and the viewer were pushed. The model of the Issues project was converted on dev: 529 states became 327, because a step with a table had been one state per cell and is now one state that carries its table. The spec files generated from the new model were the same as before, except that five test cases of one file came out in another order. The code that read the old shape was deleted.
7. **18:46 to 19:24, the last hand test.** Farhan edited the model in the viewer and asked twice for the spec files to be regenerated from it. "looks good". Farhan then asked for four more buttons. The agent asked its only multiple-choice question of the migration, and Farhan answered in 71 words of free text. The buttons were built in twenty minutes.
8. **19:31 to 19:56, a release.** "run the release process and then do step 9". Core, the viewer, the services, the chart and the plugins were released in eleven minutes, the plugin versions were moved up in six repositories, and #607 was closed. This release was not deployed to QA.

## Tuesday 15 December, 19:57 to 20:41

1. **19:57 to 20:41, [#640][640].** The issue asked for the seam of `pst-api` to be defined before green was built. Farhan opened with a doubt: "I don't think there's anywork for this issue". The agent's analysis found two things that would block a plain copy of the code. Both turned out to apply only if green re-used blue's specs, and Farhan pointed to the first migration: "I think we just cloned all the specs and had the new goals use the new file names". The agent agreed, and the issue was closed without a commit. [Waste and rework][7] has the conversation.

---

# Migration: Tuesday night to Thursday

## Tuesday 15 December, 20:46 to 23:33

All of it was [#641][641], the grammar.

1. **20:46 to 22:45, samples before code.** Farhan sketched the shape of a file in 88 words and asked for a sample of each model: "It can be a rough draft, I'll then edit it". Twenty-two prompts followed in two hours. The agent wrote a script that renders the real models, and each prompt changed the samples: the UML names and no others ("we are trying to make a short hand for the EMF UML"), no heading for an element that adds nothing, an id and an optional name for every kind of state, and one rule for every annotation. At the end the whole State Machine of the Issues project was a Markdown file of 3,753 lines.
2. **22:26 to 22:45, names.** The file ending `.uml.md`, the project `sheepdogumlmark.parent` and the grammar name UmlMark were decided. Farhan also saw that the older grammar's names no longer fitted and had a note added to the umbrella issue.
3. **22:45 to 23:33, the grammar.** "I think you have what you need, you can get started". At 23:09, while the agent was working, Farhan widened the issue: "THe issue's original scope was to just do the state machine but we've also done the interaction so let's do both". At 23:33 the project had a grammar, a lexer written by hand, a formatter and 54 passing tests. The Interaction tests had passed on their first run, so the agent removed a keyword and broke the lexer on purpose, and saw tests fail each time.

## Wednesday 16 December, 08:28 to 23:20

1. **08:28 to 09:16, heading levels.** Farhan asked why the grammar did not check the level of a heading. The agent's answer was that it had wanted fewer rules, and that the older grammar does check. "yes, make the heading levels strict and amend". Seventeen tests were changed first and failed, and six minutes after the prompt all 57 passed and the commit was amended. The grammar project was pushed and released, and #641 was closed at 09:11.
2. **16:21 to 17:06, green for the State Machine.** [#480][480]. Farhan answered the one open question, "one file per tag, same as pit-emf", and the agent worked for 37 minutes and 180 tool calls. It copied the blue specs and classes by script, saw all 70 twin tests fail because nothing was bound to them yet, and had 140 of 140 passing at 16:45. A throwaway program then ran blue and green in one process over the real model and over the spec files, once without a tag and once for each of 30 tags. The models and the generated spec files were the same, except for five lines in three files that contain only spaces.
3. **17:32 to 17:56, the five lines.** Farhan asked whether the conversion could write every docstring as a text block, without a change to the grammar. The agent first said that the one-line case needed a grammar change or a hack. Farhan asked for it anyway, and twenty minutes later it was done without either. A new test case was red first, then 141 of 141 passed and the comparison showed no difference.
4. **18:07 to 18:54, to QA.** One commit per repository, the service and plugin tests on dev, five pushes in build order with CI between them, #480 closed at 18:41, and the first release cycle to QA in 13 minutes.
5. **18:45 to 19:13, preparing the Interaction.** While the release ran, Farhan had the agent read [#633][633]. Tuesday's samples of the Interaction model were now checked against all of it: the models of the nine projects and of the whole spec set were written as Markdown, 672 files in all, and each file was parsed, saved and compared.
6. **19:14 to 20:44, green for the Interaction, unattended.** One prompt of 54 words: copy the classes, "After that keep going", commit, test against dev, push in sequence, release to QA. The agent worked for 89 minutes and 353 tool calls without another prompt. Forty-five twin specs, 43 new tests red and then green in one library and 72 in the other, the same in two services and the plugin, and the tests of all nine projects regenerated through green with no changed file.
7. **20:44 to 21:15.** "looks like you're doing CI, so I assume stuff has gone well?" It had. The second release cycle reached QA at 21:09 and #633 was closed at 21:14. The agent wrote one rule into the process documentation on the way.
8. **21:27, a review of the plan.** During the evening Farhan had written two comments on the umbrella issue on GitHub, at 19:07 and at 20:48. Farhan now sorted the remaining work into three kinds and had [#645][645] created from those comments, for the renames and the documentation. The third kind was the transform from one model to the other, "which in hindsight should have been part of the prep work".
9. **21:43 to 22:35, the first cutover.** [#642][642]. The model file was converted to Markdown, the viewer was rewritten to read it and to call the green endpoints, and the scripts and three skills were switched. Before the hand test the agent sent the same fifteen editor requests to blue and to green on QA. One answer differed, because the converted file listed its transitions in another order than the original. The file was converted again in the original order. Farhan tested the viewer for ten minutes: "testing done, it worked, I saw the diff in git and then reset".
10. **22:36 to 22:44, blue deleted from the State Machine.** "start phase B". Eight minutes and 64 tool calls: the test-case names of the 22 pairs of twins were compared, and about 23,600 lines were deleted in six repositories.
11. **22:51 to 23:20.** "ok, if the tests pass keep going". Pushes in build order, the third release cycle in ten minutes, the old routes answering 404 on QA and the new ones 200, and #642 closed at 23:19.

## Thursday 17 December, 08:24 to 10:47

All of it was [#643][643], the second cutover.

1. **08:24 to 08:58, switching the consumers.** "let's work on gh 643", then 33 minutes and 164 tool calls. The tests of all nine projects were regenerated through green on QA and no file changed. The reverse direction, from Cucumber files back to specs, was compared through blue and through green. Darmok, the plugin that runs the project's red-green-refactor workflow, had its specs changed first: 81 of its 105 tests failed, then all passed. The scripts, six skills, the MCP service and the smoke test were switched.
2. **09:00.** Farhan waived the hand test: "I didn't test but if you ran the scripts and there's no diff it's fine". The agent corrected one word of that before going on: it had run the commands inside the scripts and not the scripts, and it now ran one script as well.
3. **09:15 to 09:47, blue deleted from the Interaction.** "start phase B once CI is green". Thirty-three minutes and 141 tool calls: 45 pairs of twins compared, about 24,800 lines deleted in five repositories, and every build green locally.
4. **09:48 to 10:11, the one red CI run.** The service build failed in CI on a folder that the deletion had removed. Local builds start with a clean step and CI does not. The agent reproduced it, changed two settings and had a green run 19 minutes after the push.
5. **10:15 to 10:30, the fourth release cycle.** The routes of blue answered 404 on QA, and the smoke test passed.
6. **10:46.** "yes, close 643 and tick it in 639". The Eclipse UML library was in no build file and no import. The umbrella issue stays open for the work that follows.

---

# Issue by issue

Lines are counted per commit with git allowed to pair renamed and copied files. "Generated" means tests generated from specs, specs generated from the State Machine, and the parser code that Xtext generates from the grammar.

| Issue | What | Worked on | Commits | Repos | Written lines + / − | Generated lines + / − |
|---|---|---|---|---|---|---|
| [#639][639] | The plan, eleven issues, the baseline, and a review of the plan on Wednesday | Sun, Mon, Wed, 1 h 48 min | 0 | 0 | 0 | 0 |
| [#607][607] | One state per step instead of one per table cell, in the library, the service, the viewer and the model file | Mon, 5 h 35 min | 10 | 4 | 4,313 / 2,204 | 576 / 271 |
| [#640][640] | The seam of the Interaction library. Closed with nothing to do | Tue, 49 min | 0 | 0 | 0 | 0 |
| [#641][641] | The grammar project: samples, grammar, lexer, formatter, 57 tests | Tue and Wed, 3 h 36 min | 4 | 4 | 7,260 / 7 | 17,145 / 0 |
| [#480][480] | Green for the State Machine: classes, endpoints, goals, 22 twin specs | Wed, 2 h 24 min | 5 | 5 | 13,699 / 8 | 6,977 / 0 |
| [#633][633] | Green for the Interaction: classes, endpoints, goals, 45 twin specs | Wed, 2 h 42 min | 5 | 5 | 16,017 / 21 | 8,877 / 0 |
| [#642][642] | Cutover of the State Machine, then blue deleted | Wed, 1 h 37 min | 10 | 7 | 4,768 / 16,951 | 0 / 6,915 |
| [#643][643] | Cutover of the Interaction, then blue deleted | Thu, 2 h 23 min | 13 | 6 | 430 / 16,449 | 105 / 8,674 |
| No issue | Plugin versions moved up after Monday's release, and one rule in the process documentation | Mon, Wed | 7 | 6 | 29 / 29 | 0 |

1. The times add up to 27 minutes more than the 20.4 hours of sittings, because two sessions ran side by side on Monday morning.
2. 4,418 of the lines written under #641 are three model files that the grammar's tests read and write back. The parser that Xtext generated is 17,145 lines in 51 files, and the grammar it was generated from is 127 lines.
3. Most of what was written under #480 and #633 is a copy of a blue file with the names changed. [Lines of specs and code][6] separates the copies from the rest.
4. Besides these 54 commits, the release workflows made 149 automated commits that only change version numbers.
5. Four more things happened on GitHub without a commit: two issues were closed as not planned, six were opened on Sunday, #645 was opened on Wednesday, and Farhan wrote two comments.

[387]: https://github.com/farhan5248/sheep-dog-main/issues/387
[431]: https://github.com/farhan5248/sheep-dog-main/issues/431
[472]: https://github.com/farhan5248/sheep-dog-main/issues/472
[478]: https://github.com/farhan5248/sheep-dog-main/issues/478
[480]: https://github.com/farhan5248/sheep-dog-main/issues/480
[607]: https://github.com/farhan5248/sheep-dog-main/issues/607
[633]: https://github.com/farhan5248/sheep-dog-main/issues/633
[639]: https://github.com/farhan5248/sheep-dog-main/issues/639
[640]: https://github.com/farhan5248/sheep-dog-main/issues/640
[641]: https://github.com/farhan5248/sheep-dog-main/issues/641
[642]: https://github.com/farhan5248/sheep-dog-main/issues/642
[643]: https://github.com/farhan5248/sheep-dog-main/issues/643
[644]: https://github.com/farhan5248/sheep-dog-main/issues/644
[645]: https://github.com/farhan5248/sheep-dog-main/issues/645
[6]: lines-written
[7]: waste-and-rework
[recipe]: ../adoc-to-md-markup/recipe#the-checklist
[review]: ../graphml-to-uml-model/recipe-review
