---
title: GraphML to UML Migration - Timeline
---

* TOC
{:toc}

---

# When the work happened

All times are Eastern Standard Time. The work was done in evening sittings, with a morning on Thursday and afternoons on Friday and Saturday.

<img src="images/when-the-work-happened.svg" alt="Five rows, one per day from 8 to 12 December. Blue bars show when the agent was running tools and orange ticks show each human prompt" style="width:100%;height:auto">

The Markdown migration ended on Monday 7 December at 23:21. This migration started 22 hours later. Its umbrella issue, [#484][484], had been open since June 2026.

The seven repositories are `sheep-dog-main` (skills and top-level docs), `sheep-dog-specs` (the specs and the documentation site), `sheep-dog-core` (grammars and libraries), `sheep-dog-svc` (REST services), `sheep-dog-cli` (Maven plugins), `sheep-dog-ide` (editor extensions) and `sheep-dog-ops` (charts, workflows and deploy scripts).

Four words are used on every page of this report.

1. **The graph model** is a tree of every path through a set of specs. A vertex is a step and an edge leads to the step that follows it. It is edited in a graph viewer in VS Code, and the spec files of a project can be generated from it.
2. **Blue** is the old implementation, which stored the graph model as a graphml file. **Green** is the new one, which stores it as a UML State Machine in a `.uml` file.
3. **Twin specs** are copies of the blue test suites that run against green. They differ from the originals only in the names that have to differ.
4. **The recipe** is the list of [29 steps][recipe] that the first migration ended with.

---

# Preparation: Tuesday to Friday

Farhan's plan had four chunks, stated in the second prompt of the week: prepare, make blue ready for green, build green, cut over and decommission. The first two took until Friday evening.

## Tuesday 8 December, 21:19 to 23:02

1. **21:19 to 22:38, the backlog.** Farhan and the agent went through the thirteen open issues that mention graphml. #484 was rewritten as the umbrella issue and its old comments were deleted. [#472][472] and [#478][478] were separated and retitled, [#480][480] was rewritten as the later move of the State Machine from EMF to Markdown, [#633][633] was created as its counterpart for the other model, and [#550][550] was closed as superseded.
2. **22:50, four issues.** The agent created [#634][634], [#635][635], [#636][636] and [#637][637], one for each chunk of the plan.
3. **22:58, the recipe.** Farhan sent the agent back to the recipe: "no, now read the recipe … and tell me what you think needs to be updated in the four new issues you created". Each issue got the recipe's steps for its phase, starting with a baseline on the old system.

## Wednesday 9 December, 18:34 to 01:02

All of it was [#634][634]: one graphml model instead of two. Until then the model that is edited was converted by a separate service into a second model, and the paths were walked on the second one.

1. **18:34, the first question.** Farhan asked which analysis would come first. The agent's answer was the recipe's step 4: a baseline on the old system. The work started at 22:46.
2. **22:46 to 23:12, the baseline.** Before changing anything the agent ran the old system against itself. The graph library's 74 tests passed in 27 seconds. A throwaway program converted the specs to the graph model and back in one process, in nine seconds per run. The forward direction had no diff. The round trip differed in one file, where the columns of a step table came back in another order. Farhan chose to normalise the order, the specs were fixed, and the regenerated tests showed what the agent had said they would: "The diff is exactly as predicted."
3. **23:14 to 23:24, a fix that was dropped.** The baseline had also found a stack overflow on long descriptions. The agent started on it and Farhan stopped it, because graphml was about to be deleted. The throwaway program got a larger stack.
4. **23:25 to 23:50, the comparison.** The two models had the same 529 vertices, and the second one only lost information. The agent also listed the odd shapes in the real model: two pairs of duplicate edges, an edge whose target is not below its source, a multi-line description. Farhan's decision: "keep orig, drop gen". Three questions later the service and the library that produced the second model were added to the list of things to delete.
5. **23:50 to 00:13, old against new.** A second throwaway program ran the old and the new code path over every real input in one process. 153 of 154 results were identical after one minute. The one failure was an old defect. A rerun without those inputs ran into a ten-minute limit, and the 20 minutes that followed are the first episode in [waste and rework][7].
6. **00:08 to 00:29, the change.** 17 test cases in six suites were edited by a script. The tests were red with 17 of 74 failing, "Red for the right reason" in the agent's words, and green a minute later. The service's integration tests and the Maven plugin's followed.
7. **23:43 to 00:13, second session.** Farhan asked whether the vision document described the end state of this migration and the next. It did not, and the agent updated it.
8. **00:48 to 01:02.** Pushed in build order: core, svc, cli, each after the previous CI was green.

## Thursday 10 December, 09:03 to 00:06

1. **09:03 to 09:30, release cycle 1.** The agent's check of QA before the release timed out. The cluster on the server had been killed for lack of memory seven minutes earlier, which took QA, the CI environment and the artefact repository down together. Farhan approved a restart by the documented procedure, and eleven minutes later the release started. Core, svc, ops and cli were released in 13 minutes and deployed to QA.
2. **09:32 to 09:47.** The equivalence check on QA: the graph model regenerated the same spec files, and regenerating the tests of all eleven projects gave an empty diff.
3. **09:47 to 10:00, phase B, unattended.** The second model, its Maven goal and one test suite were deleted, a test case for the duplicate edges was added, and four modules were built and tested. Committed at 10:00.
4. **17:20 to 18:03.** Pushed in build order, release cycle 2, QA deploy, and the same two equivalence checks with the same empty diff.
5. **18:03 to 18:19, one service and one library fewer.** The service and the library that had produced the second model were removed from core, svc, ops and cli, about fifty files. Farhan's instruction at 17:26 had been "keep going until you need a decision from me". The 53 minutes and 114 tool calls that followed it were the longest stretch of the week in which the agent worked without a pause and without a prompt.
6. **19:17 to 19:51.** Pushed, release cycle 3, QA deploy. The removed service's pod was gone and the last equivalence check was empty again.
7. **21:57 to 22:47, closing.** An analysis of the `.orig` suffix in file names found 1,703 references, and Farhan left it alone. Farhan then tested the graph viewer by hand. The first attempt returned a 503, because the viewer pointed at the dev environment, which the integration tests had scaled to zero. With the viewer pointed at QA the walk through the model worked. #634 closed at 22:22.
8. **22:55 to 22:58, second session.** #484 was restructured by phase, and [#638][638] was created for building green.
9. **22:58 to 00:06, the scope of [#635][635].** The issue had been written on Tuesday as "rewrite the specs written in graphml terms". Sixty-eight minutes and ten prompts later it meant three things: rename two libraries and two services, turn the raw graphml in six specs into tables, and prove that the tests can fail. [Waste and rework][7] has the conversation.

## Friday 11 December, 16:10 to 21:24

1. **16:10 to 17:14, the renames.** `graphml-api` became `pit-api` and `uml-api` became `pst-api`, as libraries and as services: about 340 files in seven repositories, by script. The tests of six projects were regenerated against QA with no drift, and four services were built and tested on dev. Before pushing, the agent saw that the service build downloads a chart which the ops repository only publishes after the service build. It proposed publishing the renamed chart by hand first, and Farhan agreed. All five CI runs were green by 17:14.
2. **17:37 to 18:02, test inputs as tables.** Six specs fed the graph library 39 blocks of raw graphml XML. The agent dumped the model each test built, converted one test by hand and the other 38 by script, and compared the dumps: "0 unexpected differences". Twenty-five minutes.
3. **18:07 to 18:25, the mapping.** A table of twenty rows from graphml elements to UML State Machine elements, saved to [#636][636].
4. **18:10 to 18:38, second session, the scope of #636.** Farhan asked where one part of the plan had come from. The agent's answer: "The recipe doesn't say it. I extrapolated it." Farhan then wrote down what each of the four steps is for.
5. **18:32 to 18:39, samples and breaks.** Five samples of the new format were rendered from the real model with the real UML library. The whole model came to 262 KB against 820 KB as graphml. Three deliberate breaks in the old code turned four tests red. #635 closed at 19:30.
6. **19:34 to 20:05, [#636][636].** Farhan went through the mapping table row by row and marked what would not be carried forward. Flags for stale and reversed elements, labels, drawing coordinates and legend colours were deleted from the model class, sixteen specs, the service and the graph viewer. The model file of the Issues project shrank from 820 KB to 305 KB with, in the agent's words, "all 529 vertices, 619 edges and 15 suites unchanged".
7. **20:06 to 20:17, a hand test.** Farhan installed the viewer and saw one node of the panel in red. The agent's cleanup had removed a legend entry that 34 vertices still pointed to. Every automated test had passed. Fixed in six minutes, before anything was pushed.
8. **20:17, the seam.** The existing interfaces were judged good enough: "yes, skip the refactor and push core".
9. **20:18 to 21:15.** Pushed, release cycle 4, QA deploy, plugin versions moved up. The deploy ran before the Maven plugin was released, which cost 22 minutes. #636 closed at 21:24.

---

# Migration: Friday night and Saturday

## Friday 11 December, 21:23 to 00:22

[#638][638], the half of green that the build pipeline uses.

1. **21:26, the order of work.** Farhan: "for the testing, you'd duplicate the graphml one with the new goal names, forward engineer, verify it fails first for compile and then for incomplete implementation, then you add the main code".
2. **21:56 to 22:19, the library.** Sixteen twin specs were produced by a script. Their generated tests failed at runtime with 31 errors, then at compile time once the test code referred to classes that did not exist, then with 13 failures on a plain copy of the blue classes. At 22:19 all 98 tests passed: 67 blue and 31 green.
3. **22:20 to 22:49, old against new.** A throwaway program converted all 149 spec files with both implementations in one process, in 52 runs. It found two defects in green, which were fixed, and confirmed two old ones in blue. Blue was about to be deleted, so its defects were written up in the issue and not fixed.
4. **22:50 to 23:32, service and plugin.** The service's data classes, controllers and message consumer were generated from the blue sources, and two routes were added to the chart. 93 integration tests passed at 23:14. The Maven plugin got two new goals and passed its 12 tests at 23:32.
5. **23:37 to 23:58, a missing test.** Farhan asked what the two green defects had been. Both had been fixed without a test. For the one that mattered the agent wrote the test, removed the fix to see it fail, and restored it.
6. **00:02 to 00:20.** Pushed in build order. The push to ops did not start its CI, because the workflow ignores changes that touch only the chart, and the agent started it by hand.
7. **00:21.** Farhan asked for the issue to be closed and released, then interrupted: "what did you mean by editor-API twins?" Six blue specs for the endpoints that the graph viewer uses had no twins yet. The release waited until Saturday.

## Saturday 12 December, 13:00 to 20:17

1. **13:00 to 13:42, the editor half of green.** One prompt, "build them under #638 first", and 145 tool calls. Six twin specs, a compile error, then exactly the 36 new tests failing, then 135 passing. In the service 38 of 39 new integration tests failed first. The 39th passed although the code it tests did not exist yet, because it only checked something the operation does not change. The agent added an assertion that pins it. 133 integration tests passed at 13:42.
2. **14:48 to 15:26.** Pushed, #638 closed at 14:58, release cycle 5, QA deploy, plugin versions moved up.
3. **15:29 to 15:44, the plan for [#637][637].** The issue said to file one issue per consumer. Farhan: "DOn't file additional issues, I think ths one is good enough". The agent's analysis listed five items for phase A and nine for phase B, and the list went into the issue as a checklist.
4. **15:45 to 15:51, the model file.** The real model was converted to a `.uml` file. Regenerating the specs from it on QA produced no diff.
5. **16:32 to 16:52, skills and viewer.** Four skills and one design document were reworded. The graph viewer was rewritten to read the `.uml` file and call the new endpoints, and its TypeScript parser was compared with the Java model on the real file, vertex by vertex.
6. **16:54 to 17:18, a hand test.** Farhan tested the viewer for 24 minutes: "manual testing done, it looks good".
7. **17:20 to 17:46, phase B, unattended.** The viewer was pushed and released. The agent compared the test-case names of all 22 pairs of twins and then deleted blue: 22 specs, the classes, the endpoints, the goals and the routes, 268 files in five repositories. Every regeneration was preceded by the number of deletions the agent expected.
8. **18:09 to 18:23.** Farhan approved, and the pushes went through CI one at a time.
9. **19:29 to 19:47, release cycle 6.** On QA the old routes returned 404 and the new ones 200, and the smoke test passed in 45 seconds.
10. **20:00 and 20:16.** #637 and #484 closed.

---

# Issue by issue

Lines are counted per commit with git allowed to pair renamed files. "Generated" means tests generated from specs and specs generated from the graph model. No parser code was regenerated this week.

| Issue | What | Worked on | Commits | Repos | Written lines + / − | Generated lines + / − |
|---|---|---|---|---|---|---|
| [#484][484] | The umbrella issue and the backlog around it | Tue, 1 h 43 min | 0 | 0 | 0 | 0 |
| [#634][634] | One graphml model instead of two. A service and a library removed | Wed and Thu, 5 h 38 min | 15 | 7 | 338 / 5,867 | 151 / 1,456 |
| [#635][635] | Two libraries and two services renamed. Test inputs built from tables | Thu and Fri, 3 h 41 min | 10 | 7 | 1,439 / 1,657 | 1,626 / 2,666 |
| [#636][636] | Flags, labels, graphics and colours deleted from the model | Fri, 1 h 50 min | 5 | 5 | 443 / 12,643 | 233 / 634 |
| [#638][638] | Green built beside blue: classes, endpoints, goals, 22 twin specs | Fri and Sat, 4 h 20 min | 8 | 5 | 13,004 / 23 | 6,610 / 0 |
| [#637][637] | Cutover, then blue deleted | Sat, 2 h 46 min | 11 | 7 | 4,127 / 19,839 | 0 / 6,532 |
| No issue | The vision document, and plugin versions moved up after three releases | Wed, Fri, Sat | 19 | 7 | 103 / 92 | 0 |

1. The renames of #635 moved 321 files. With renames paired they add almost nothing to its line counts.
2. 11,268 of the lines removed under #636 are the graph model file losing its drawing information.
3. Under #638 the agent wrote 6,339 lines of main code in 57 files, 3,138 lines of test code, 3,100 lines of twin specs and 386 lines of step objects. Most of the main code is a copy of a blue class with the names changed.
4. Besides these 68 commits, the release workflows made 193 automated commits that only change version numbers.
5. Two more things happened on GitHub without a commit: [#550][550] was closed as superseded, and six issues were opened ([#633][633] to #638).

[472]: https://github.com/farhan5248/sheep-dog-main/issues/472
[478]: https://github.com/farhan5248/sheep-dog-main/issues/478
[480]: https://github.com/farhan5248/sheep-dog-main/issues/480
[484]: https://github.com/farhan5248/sheep-dog-main/issues/484
[550]: https://github.com/farhan5248/sheep-dog-main/issues/550
[633]: https://github.com/farhan5248/sheep-dog-main/issues/633
[634]: https://github.com/farhan5248/sheep-dog-main/issues/634
[635]: https://github.com/farhan5248/sheep-dog-main/issues/635
[636]: https://github.com/farhan5248/sheep-dog-main/issues/636
[637]: https://github.com/farhan5248/sheep-dog-main/issues/637
[638]: https://github.com/farhan5248/sheep-dog-main/issues/638
[7]: waste-and-rework
[recipe]: ../adoc-to-md-markup/recipe#the-checklist
