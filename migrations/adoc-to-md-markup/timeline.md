---
title: Markdown Migration - Timeline
---

* TOC
{:toc}

---

# When the work happened

All times are Eastern Standard Time. The work was done in afternoon and evening sittings, and on three nights it ran past midnight.

<img src="images/when-the-work-happened.svg" alt="Six rows, one per day from 2 to 7 December. Blue bars show when the agent was running tools and orange ticks show each human prompt" style="width:100%;height:auto">

Before this week no repository had a commit since 7 August. The umbrella issue, [#64][64] "Replace asciidoc with markdown for specs", had been open since September 2025.

The seven repositories are `sheep-dog-main` (skills and top-level docs), `sheep-dog-specs` (the specs and the documentation site), `sheep-dog-core` (grammars and libraries), `sheep-dog-svc` (REST services), `sheep-dog-cli` (Maven plugins), `sheep-dog-ide` (editor extensions) and `sheep-dog-ops` (charts, workflows and deploy scripts).

---

# Preparation: Wednesday to Friday

The first three days did not touch Markdown. They revived the workspace and cleared grammar changes and old bugs that would otherwise have had to be done twice, once in each format.

## Wednesday 2 December, 16:09 to 17:23

1. Farhan opened with "I haven't use this workspace in 3 months" and a list: review the environments, build everything locally, run all the pipelines, prepare the projects for public access.
2. The agent audited the clusters, built all fourteen projects locally and ran the five CI pipelines. All were green.
3. An MIT licence was added to the seven repositories at 16:22.
4. The documented build order was corrected at 17:15 (ops builds between svc and cli).

## Thursday 3 December, 14:40 to 00:30

1. **14:40 to 17:08, design.** A long conversation about how the step grammar should describe web pages. The outcome was [#623][623]: a When step is recognised by a transition verb such as "is searched" or "is submitted", and pages gain form, record, menu and breadcrumb parts.
2. **17:09 to 17:34, specs first.** The agent wrote the new test cases in the specs, Farhan reviewed them, the tests were generated and failed, and the grammar library was changed until they passed.
3. **19:39 to 20:57, proof on the whole code base.** The change was pushed in build order. The snapshot services were deployed to the dev environment and the tests of all eleven projects were regenerated. The agent had predicted that four Darmok steps would change classification and nothing else. The diff was exactly those four steps in one file.
4. **21:10 to 21:58, first release.** Core and ide released. The svc release failed twice because the container registry it pushed to had reached its storage limit. The release workflow was changed to stop pushing there, the release was re-run, and the chart was deployed to QA with a passing smoke test. #623 closed at 21:59.
5. **20:19 to 22:31, triage in a second session.** The milestone's issues were reviewed, labels were cleaned up and a skill for deleting unused labels was added. [#41][41] was closed as not planned.
6. **21:45 to 22:38, [#98][98].** The Cucumber grammar was brought in line with the conventions of the spec grammar. One commit, 107 files, most of them regenerated parser code.
7. **22:47 to 23:55, [#147][147].** "has" and "will have" became state types. After the unit-level change, the insertion-order test cases in six spec files were rewritten to use the new words and regenerated against dev as an end-to-end check.
8. **00:05 to 00:29, [#294][294].** A program-state enum was specified, implemented and closed.

## Friday 4 December, 08:50 to 16:57

1. **08:50 to 09:00.** Farhan had reconsidered overnight: "I don't think we should have implemented 294". The enum affected no decision in the tools, so both commits were reverted and the issue was closed as not planned.
2. **09:00 to 14:47, [#295][295].** A `stream` object type for program output. The grammar change took fifteen minutes. The rest of the time went on rewriting 37 Darmok spec files to the new step shape with a scripted loop that converted one file, regenerated the tests and ran that file's tests before moving to the next. Release cycle 2 and a QA deploy followed.
3. **14:09 to 14:24, [#57][57], second session.** Windows line endings in both grammars: a failing parser test first, then the fix.
4. **14:58 to 15:38, [#598][598].** An old bug report could not be reproduced with a local test or with the real pipeline, and was closed.
5. **15:38 to 16:37, [#591][591].** A suite tag was mangled when specs were regenerated from the model. Fixed in two places, verified by regenerating all features against dev, pushed to core, svc and cli with each CI green before the next push.
6. **16:37 to 16:52.** Release cycle 3 and QA deploy.
7. **16:53 to 16:57, [#321][321].** Another old bug that no longer reproduced. Closed.

---

# Migration: Saturday to Monday

## Saturday 5 December, 13:48 to 00:57

1. **13:48 to 14:31, the plan.** Farhan described the goal under #64 and asked for a survey of the existing issues rather than a detailed plan. The result was a checklist of steps, each with its own issue.
2. **14:31 to 15:55, [#624][624], the grammar.** The AsciiDoc grammar project was copied and renamed by a script. Farhan reviewed sample files in the proposed syntax. The grammar was then changed to `#` headings, pipe tables, fenced text blocks and HTML comments, and its 124 tests were converted by script and passed. Opened and closed in 84 minutes.
3. **14:49 to 17:45, [#44][44], second session.** 34 specs that embedded a whole AsciiDoc document as test input were rewritten to build the same input from small tables. A dump of the resulting model was taken before and after for every test case, and all 121 dumps were identical.
4. **16:35 to 17:37, naming.** The project was renamed from `sheepdogsheepmark.parent` to `sheepdogmarkdown.parent` with the file type `.md`, and two spec folders were renamed.
5. **17:46 to 18:28, [#482][482], the converters.** 19 specs with 37 test cases were written at 17:50. The generated tests were red at 17:54 with 39 errors and green at 17:58 with 79 tests passing. The service endpoints under `/markdown`, the ingress route and the two Maven goals followed, and core, ops and svc were green in CI by 18:24.
6. **18:12 to 18:27, [#625][625], third session.** The VS Code extension was switched in place to the Markdown language server.
7. **18:31 to 00:41, the round trip.** Every spec was converted from AsciiDoc to the model, to Markdown, back to the model and back to AsciiDoc on the dev environment, and the result was compared with git. This found four real defects: non-ASCII characters replaced by `?`, paragraph breaks lost, text after a `#` dropped and `<=` turned into `{=`. It also cost more time than anything else in the week. At 22:45 Farhan stopped the agent and asked for a small local test and a line-based lexer design. From there it took two hours to reach a lossless result with all four repositories pushed and green.
8. **00:42 to 00:57.** #482 closed, release cycle 4, QA deploy.

## Sunday 6 December, 20:54 to 02:18

1. **20:54 to 23:26, the editor.** Farhan tested the VS Code extension by hand. On startup the language server validated every `.md` file in the workspace, about 414 of them, and exceeded the client's 120-second timeout. That became [#628][628] and was fixed by validating only open documents. A content-assist problem became [#629][629], which is still open.
2. **21:49 to 00:36, [#627][627], the swap.** The scripts were switched to Markdown, 277 `.asciidoc` files were deleted and the tests of all eleven projects were regenerated from the Markdown specs. At 22:09 Farhan noticed a wrong placeholder in one regenerated feature file. The cause was a rule from #482 about mapping `{ }` to `< >`. The fix, a regeneration of the Markdown specs (206 lines in 48 files) and a second regeneration of all tests took until 23:16. All local builds had passed by 23:34 and the repositories were pushed in build order. A formatter fix for tables with only a header row followed, and the issue closed at 00:36.
3. **23:20 to 00:56, [#630][630], second session.** Darmok still read AsciiDoc. The issue was created at 23:23 and waited for the swap. Work started at 00:32: fixtures in 35 specs converted, tests red at 00:34 with 88 of 105 failing, green at 00:36. Release cycle 5 and QA deploy.
4. **00:57 to 02:18, [#626][626], the graph library.** 13 specs, red with 26 failures, green with 100 tests, 94 integration tests green in the service, two new Maven goals, and 757 path entries in the graph model updated. Release cycle 6, QA deploy, and a regeneration from the graph against QA that produced no diff.

## Monday 7 December, 20:54 to 23:21

1. **20:54 to 21:16, scope.** The agent's analysis of [#632][632] found more AsciiDoc consumers than the issue listed. Farhan framed the order: "I think of this as a blue/green deploy." First move every consumer to Markdown, then delete, then update the docs.
2. **21:16 to 22:32, unattended.** For 76 minutes the agent worked without input. Phase A moved the remaining consumers in specs, core, ide, svc, ops and cli, each built and tested locally and pushed after the previous repository's CI was green. Phase B, the deletions, was built and committed locally in every repository while those CI runs finished.
3. **22:05 to 22:36, a stuck run.** The first phase B push sat in the CI queue for 27 minutes with an idle runner. Farhan asked for status at 22:32, the agent cancelled and re-ran it, and it passed in three minutes.
4. **22:36 to 22:48.** The other phase B pushes went green. The docs and skills were updated.
5. **22:47 to 22:57, [#631][631], second session.** Four overview pages and fourteen images were moved to Markdown in ten minutes.
6. **22:48 to 23:05.** Release cycle 7 and the QA deploy. On QA `/asciidoctor` returned 404 and `/markdown` returned 200.
7. **23:16 and 23:21.** #64 and #632 closed.

---

# Issue by issue

Lines are counted per commit with git allowed to pair renamed files. "Generated" means parser code generated by Xtext, tests generated from specs and specs generated from the graph model.

| Issue | What | Worked on | Commits | Repos | Written lines + / − | Generated lines + / − |
|---|---|---|---|---|---|---|
| [#623][623] | Web-page steps in the grammar | Thu, 7 h including design | 4 | 4 | 406 / 11 | 319 / 8 |
| [#98][98] | Cucumber grammar consistent with the spec grammar | Thu, 53 min | 1 | 1 | 662 / 520 | 5,884 / 3,282 |
| [#147][147] | "has" and "will have" state types | Thu, 68 min | 4 | 2 | 132 / 29 | 163 / 52 |
| [#294][294] | Program-state enum, reverted | Thu and Fri, 34 min | 4 | 2 | 139 / 139 | 41 / 41 |
| [#295][295] | Program output as a `stream` object | Fri, 5 h 47 min | 5 | 3 | 936 / 361 | 3,167 / 2,502 |
| [#57][57] | Windows line endings | Fri, 15 min | 2 | 2 | 176 / 23 | 1,107 / 990 |
| [#591][591] | Suite tag mangled on regeneration | Fri, 59 min | 5 | 4 | 86 / 5 | 50 / 0 |
| [#44][44] | Test inputs built from tables, not embedded documents | Sat, 2 h 56 min | 3 | 3 | 2,740 / 1,177 | 1,830 / 1,628 |
| [#624][624] | Markdown grammar project | Sat, 84 min, plus the rename | 9 | 3 | 8,531 / 729 | 40,685 / 2,321 |
| [#482][482] | Markdown converters, endpoints, goals, round trip | Sat, 6 h 56 min | 18 | 5 | 29,253 / 3,058 | 4,258 / 312 |
| [#625][625] | VS Code extension on the Markdown server | Sat 15 min, Sun with #628 | 2 | 2 | 503 / 668 | 0 |
| [#628][628] | Language server startup timeout | Sun, 87 min | 1 | 1 | 74 / 9 | 0 |
| [#627][627] | Swap the specs and regenerate all tests | Sun, 2 h 47 min | 12 | 6 | 1,748 / 24,581 | 1,053 / 1,050 |
| [#630][630] | Darmok on the Markdown API | Sun, 24 min | 3 | 3 | 283 / 283 | 244 / 244 |
| [#626][626] | Markdown in the graph library | Sun, 81 min | 13 | 5 | 4,649 / 1,133 | 7,318 / 315 |
| [#632][632] | Decommission AsciiDoc | Mon, 2 h 27 min | 16 | 7 | 1,319 / 26,131 | 1,176 / 49,626 |
| [#631][631] | Overview pages and images | Mon, 10 min | 1 | 1 | 212 / 229 | 0 |
| No issue | Licence, build-order docs, process rules, plugin version bumps | all week | 34 | 7 | 337 / 869 | 0 |

1. Four more issues were closed without a commit: [#41][41] as not planned, [#598][598] and [#321][321] as not reproducible, and the umbrella [#64][64] when its nine steps were done.
2. The 20,100 lines of Markdown specs produced by the converters on Saturday are counted under #482, and the deletion of the AsciiDoc originals under #627.
3. Besides these 137 commits, the release workflows made 258 automated commits that only change version numbers.

[41]: https://github.com/farhan5248/sheep-dog-main/issues/41
[44]: https://github.com/farhan5248/sheep-dog-main/issues/44
[57]: https://github.com/farhan5248/sheep-dog-main/issues/57
[64]: https://github.com/farhan5248/sheep-dog-main/issues/64
[98]: https://github.com/farhan5248/sheep-dog-main/issues/98
[147]: https://github.com/farhan5248/sheep-dog-main/issues/147
[294]: https://github.com/farhan5248/sheep-dog-main/issues/294
[295]: https://github.com/farhan5248/sheep-dog-main/issues/295
[321]: https://github.com/farhan5248/sheep-dog-main/issues/321
[482]: https://github.com/farhan5248/sheep-dog-main/issues/482
[591]: https://github.com/farhan5248/sheep-dog-main/issues/591
[598]: https://github.com/farhan5248/sheep-dog-main/issues/598
[623]: https://github.com/farhan5248/sheep-dog-main/issues/623
[624]: https://github.com/farhan5248/sheep-dog-main/issues/624
[625]: https://github.com/farhan5248/sheep-dog-main/issues/625
[626]: https://github.com/farhan5248/sheep-dog-main/issues/626
[627]: https://github.com/farhan5248/sheep-dog-main/issues/627
[628]: https://github.com/farhan5248/sheep-dog-main/issues/628
[629]: https://github.com/farhan5248/sheep-dog-main/issues/629
[630]: https://github.com/farhan5248/sheep-dog-main/issues/630
[631]: https://github.com/farhan5248/sheep-dog-main/issues/631
[632]: https://github.com/farhan5248/sheep-dog-main/issues/632
