---
title: Markdown Migration - The Recipe
---

* TOC
{:toc}

---

# How to use this page

This is the Markdown migration turned into steps, written for the next one: replacing the EMF UML libraries with a Markdown-based model that has its own Xtext grammar.

1. Give this page to the agent at the start of that migration, together with the goal.
2. Paste [the checklist](#the-checklist) into the umbrella issue.
3. At the end, have the agent write the same report from the same three sources and fill in the second column of [the scorecard](#the-scorecard).

Every step below is followed by what happened this week when it was done, or when it was not. The details are in the other pages of this report.

---

# What made this week work

Three things were in place before the first prompt. Without them the recipe does not apply.

1. **Tests that run locally in under a minute and cover the code being replaced.** There were 864 tests in 13 modules, and a local test run took 29 seconds at the median. They were not a large end-to-end suite. They were small specs that run once against the library and once against the deployed service.
2. **A process the agent can read.** Build order, commit rules, how to release and how to deploy are written in the project's documentation. Farhan never had to explain them, and corrected them four times when they were wrong.
3. **Environments the agent can drive.** Local builds deploy to dev, CI deploys to int, and one script deploys a release to QA. The agent ran all of it.

---

# The checklist

| Step | Phase | What to do |
|---|---|---|
| 1 | Before starting | Open one umbrella issue. Describe the goal, not the plan |
| 2 | | Have the agent survey how the old thing is used and which open issues touch it. Turn the result into a list of steps, each with its own issue |
| 3 | | Run one full release to QA before changing anything |
| 4 | | Run the equivalence check on the old system alone and fix what it finds, each fix with its own small test |
| 5 | | Close the backlog issues that the migration would trip over |
| 6 | Prepare the tests | Find the tests that are written in terms of the thing being replaced. Rewrite them in neutral terms, with a dump of the model before and after to show that nothing changed |
| 7 | | Prove that the tests can fail: break the old implementation on purpose in two or three places and see red |
| 8 | Build the new beside the old | Show the human three to five real samples in the new format before writing any code. Decide the names at the same time |
| 9 | | Create the new project as a scripted copy of the old one. Accept the duplication |
| 10 | | Write twin specs for the new implementation: the same test cases, changed only where the format shows |
| 11 | | See the twin specs fail for the expected reason, then make them pass |
| 12 | | Add the service endpoints and plugin goals for the new format. Keep the old ones |
| 13 | Prove equivalence | Write a throwaway program that runs old and new over every real input in one process and compares the results |
| 14 | | Commit harmless differences (whitespace, ordering) on their own, so later comparisons show only real ones |
| 15 | | For every difference, write the smallest test that shows it before touching the code |
| 16 | | Before changing any rule, search the real inputs for every shape the rule applies to and put the odd ones in a test |
| 17 | | Run the comparison on the cluster once, at the end |
| 18 | Switch the consumers | Switch one consumer at a time, each under its own issue: specs first, then red, then green |
| 19 | | After each switch, regenerate everything downstream. State the expected diff first, then read the actual diff |
| 20 | | Have the human use anything that has no automated test |
| 21 | Decommission | Check that every old test has a twin before deleting it |
| 22 | | Phase A: move every remaining consumer off the old thing and push. The gate is green CI in every repository |
| 23 | | Phase B: delete the old thing. Nothing should notice |
| 24 | | Search every repository for the old name. Check the cutover on QA: the old route is gone and the new one answers |
| 25 | All the way through | One commit per issue per repository, amended until it is pushed. Push in build order and wait for one green CI at a time, with no exceptions for "harmless" changes |
| 26 | | Release and deploy to QA after each step that leaves the system working |
| 27 | | Before any run against a cluster, spend ten seconds checking what the cluster is running |
| 28 | | Say how long each background job should take. Report when it has taken twice that. Stop a run that is already known to be doomed |
| 29 | | When a rule turns out to be wrong or missing, change the documentation the same day |

---

# The steps, with this week's evidence

## Before starting

**1. Goal, not plan.** On Saturday the agent answered the goal with a long plan. Farhan's reply set the way of working for the next three days:

> I don't expect you to make a giant plan up front, just understand the goal, the existing asciidoctor usage, survey the gh issues, then we'll create any additional ones and work on one issue at a time.

**2. Survey, then a list of issues.** The umbrella issue #64 became a checklist with one issue per step. Each issue was small: the longest took seven hours of work and the median was about 80 minutes.

**3. A release before anything changes.** The first release cycle on Thursday took 45 minutes, because a container registry had reached its storage limit. The other six took 7 to 14 minutes. It was better to find that on Thursday than in the middle of the cutover.

**4. Run the equivalence check on the old system first.** This is the step that was missing, and it is the largest lesson of the week. The round trip through Markdown showed four losses of content. All four were old defects in the AsciiDoc path: characters replaced by `?`, paragraph breaks dropped, text cut off after a `#`, and `<=` changed in a table cell. They were found on Saturday night in the middle of the migration, mixed with the question of whether Markdown worked, and fixing them cost more time than anything else in the week. An AsciiDoc-only round trip during the preparation days would have found the same four as ordinary bugs.

**5. Clear the path.** Wednesday to Friday closed six issues in the grammar and the converters that the migration would otherwise have carried along. The new grammar was then a copy of a clean one.

## Prepare the tests

**6. Uncouple the tests from the thing being replaced.** 34 specs fed the converters a whole AsciiDoc document inside a text block. #44 rewrote them to build the same input from small tables. For every test case the agent dumped the model built from the old input and from the new input, and compared: 121 dumps, all identical. After that the specs could be converted without changing what they test.

**7. Prove the tests can fail.** When a new assertion passed on its first run, the agent broke it on purpose and saw it fail. The one regression of the week got through for the opposite reason: the tests had only the simple case of a rule, and nobody had checked what they would not catch.

## Build the new beside the old

**8. Samples before code.** Farhan reviewed sample files in the proposed Markdown syntax before the grammar was changed, and the headings, tables and text blocks agreed then held for the rest of the week. The names did not: the project was renamed two and a half hours after it was created, which touched 384 files. Decide names with the samples.

**9. Copy, do not abstract.** The new grammar project was a scripted copy of the old one: 190 files in one commit, and the issue was closed with 124 passing tests 84 minutes after it was opened. Farhan's rule:

> duplication is fine given we'll be deleting asciidoc files in the end

**10 and 11. Twin specs, red before green.** 19 specs with 37 test cases were written as twins of the AsciiDoc converter specs. Four minutes after they were written the tests were red with 39 errors, and four minutes after that 79 tests passed.

**12. Old and new endpoints together.** `/markdown` was added beside `/asciidoctor`. For two days every converter test ran twice, 1,136 tests instead of 864.

## Prove equivalence

**13. Compare in one process.** The round trip on the dev cluster took 20 to 26 minutes per run and depended on what the cluster was running. The throwaway program that ran the same four conversions in one JVM took five and a half minutes and depended on nothing. It was written at 23:04, three hours after it was first needed.

**14. Commit the noise separately.** The old formatter padded tables and expanded short step names. Those differences were committed on their own (87 files of whitespace, 139 files of expanded steps), and from then on a diff meant a real difference.

**15. The smallest test first.** Two hours on Saturday went to checking parser fixes with full round trips. Then 18 lexer tests that ran in 21 seconds showed 8 failures at once, and the rewrite was green twenty minutes later. Finding a defect and checking a fix are different jobs. The big comparison finds. A small test checks.

**16. Test the general case of a rule.** A fix for `<=` narrowed a mapping rule to its simple case. The tests only had the simple case, so they passed. The real specs had 206 lines in 48 files that used the general case. A search of the corpus for braces before changing the rule would have taken seconds.

**17. The cluster once, at the end.** The final round trip on dev confirmed the result and found nothing new.

## Switch the consumers

**18. One consumer per issue.** The spec files (#627), Darmok (#630), the graph library (#626) and the editor (#625, #628) were switched separately. The shortest took 24 minutes and five prompts. Farhan's standing instruction:

> I assume you'll start by updating the specs, then forward engineering, then run the tests to verify it's failing for markdown reasons, then swap the asciidoctor with markdown, and keep editing till the tests pass

**19. Predict the diff, then read it.** For #623 the agent predicted that four steps in one file would change, and exactly those four did. For #627 the prediction was no change, and the diff showed the brace regression. Both times the value was in having said beforehand what the diff should be.

**20. A person for what has no tests.** The VS Code extension has no automated tests. Farhan installed it, opened files and broke one on purpose. That found a startup timeout, missing validation and a content-assist problem.

## Decommission

**21. Check the twins.** Before deleting anything the agent compared the old and new converter specs:

> All 32 asciidoc converter specs have exact markdown twins (same test cases, same tags), so they can go.

**22 and 23. Move, gate, delete.** Farhan's framing of Monday:

> I think of this as a blue/green deploy. If we've prepped the markdown stuff well enough, then when we go about deleting the asciidoc stuff, nothing should notice.

Phase A moved the last consumers and was pushed through CI in every repository. Phase B deleted the old code. Together they removed 76,000 lines. No local test run was red on Monday, and the agent worked for 76 minutes without a prompt.

**24. Audit and check QA.** A final search across the repositories found only the agreed exceptions. On QA `/asciidoctor` returned 404 and `/markdown` returned 200.

## All the way through

**25. One green CI at a time.** 91 of 101 CI runs were green on the first attempt. Five of the other ten came from pushing two repositories whose integration tests share one environment. Two of the three collisions followed Farhan's instruction to push everything at once: "none of these changes will break a build". The rule now has no exceptions.

**26. Release often.** Seven release cycles in six days, none with more than four issues. When the regression was found it was clear which release had carried it, and the fix went out in the next one three hours later.

**27. Ten seconds before a long run.** Six runs this week went against an environment that was not what the agent assumed: an old chart, a service that was not enabled, a namespace scaled to zero (three times) and a pod still running an old image under an unchanged tag. The check is short:

```
helm -n dev list              # which chart is installed, and since when
kubectl -n dev get deploy     # is anything scaled to zero
kubectl -n dev get pods       # how old are the pods
curl -s -o /dev/null -w '%{http_code}\n' https://<dev host>/<new route>
```

**28. A time limit on every wait.** Five episodes ended because Farhan asked how long something was taking. In one of them the agent had already written that the build "will probably fail" and then waited 32 minutes for it to do so. The agent reports state accurately and has no sense of duration, so the limit has to be explicit.

**29. Fix the rule the same day.** The process documentation changed four times during the week, each time on the day the gap was found. The next session read the corrected rule.

---

# What the human does

1. **States the goal and the order of work, and leaves the mechanism to the agent.** 366 prompts with a median of 14 words were enough.
2. **Reviews what can be read:** samples of the format, specs, and diffs of generated tests. Nobody reviewed the Java.
3. **Decides names and scope early.**
4. **Watches the clock.** "something is wrong, it shoudn't take so long" was the most valuable kind of prompt of the week.
5. **Asks what problem is being solved** when the work seems to wander: "what is the problem you're trying to solve right now?"
6. **Tests by hand whatever has no automated test.**
7. **Answers blocking questions quickly, or tells the agent what to do while it waits.** Two questions waited 22 and 89 minutes.
8. **Keeps to the push rule.**

---

# Applying it to the UML model

The next migration replaces the EMF UML model in the middle of the pipeline with a Markdown-based model that has its own Xtext grammar. Farhan's stated reasons are a format that is friendly to git and an API that is friendly to TypeScript. Farhan's plan on 7 December put two changes to the graph model before it, and the same checklist and scorecard apply to each of those.

The size and shape of it, as the code stands on 7 December:

| Question | The Markdown migration | The UML model migration |
|---|---|---|
| What is replaced | The language the specs are written in | The model in the middle. Specs and generated tests must not change |
| Where the old thing is used | Seven repositories | 17 hand-written Java files import `org.eclipse.uml2`: 14 in the main code of `sheep-dog-uml-api` and 3 test classes |
| The seam | The converters between spec text and model | The grammar interfaces (`ITestSuite`, `IStepObject`, `ITestStep` and the rest). 21 `UML*` classes implement them today on top of EMF, in about 2,300 lines |
| Who consumes it | Every project with specs | `sheep-dog-cucumber-gen`, `sheep-dog-graphml-api` and three services, through the `UML*` classes |
| How it is stored | `.asciidoc` files in git | One XMI file per tag (`uml/pst.<tag>.orig.uml`), written by EMF. None is in git |
| Tests written in terms of the old thing | 34 specs with embedded AsciiDoc documents | 38 specs with 87 test cases. 259 of their steps name the `.uml` file, and their assertions use the words Interaction, Message, Class, Annotation and Comment |
| The real inputs | 240 spec files | The same specs, now 227 Markdown files |
| The equivalence check | A round trip through both formats loses nothing | Regenerating the tests of all eleven projects through the new model gives an empty diff |

What that means for each part of the recipe:

1. **Step 4 is cheap here and worth doing first.** The pipeline's input and output do not change, so the check is exact: regenerate every project's tests, and git must show no diff. Run it on the current code before anything changes. If the diff is not empty today, fix that first.
2. **Step 6 is the main preparation.** The 38 specs that assert on the `.uml` file are this migration's version of #44. Half of them are tagged for the UML library and its service, half for the Cucumber generator. Decide whether their vocabulary (Interaction, Message, Class) stays as the description of the model or is replaced by the grammar's own words (Test-Suite, Test-Step, Step-Object). Either way, change the specs while the old model is still underneath, with a dump before and after.
3. **Step 8 needs more care than it did this week.** The Markdown spec grammar was a translation of an existing grammar. A grammar for the model is a new design. Have the agent render real models in the proposed syntax: the smallest suite, the largest, one with a text block, one with a table, one step object with many parameters. One question to settle with those samples is how the stored model relates to the spec files, which are already a Markdown rendering of the same content.
4. **Step 9 has a ready source.** The new implementation of the interfaces can start as a copy of the `UML*` classes with the EMF calls replaced, or as a copy of the Markdown grammar project's implementation of the same interfaces. Both exist and both have tests.
5. **Steps 10 to 12 are twins of the 38 specs,** differing in the name of the model file and in nothing else if step 6 was done well. Old and new model stores run side by side behind the same interfaces until every consumer has moved.
6. **Step 13 is a dump comparison.** Load every suite and step object through the old classes and through the new ones, write both out through the interfaces in one fixed text form, and compare. This runs in one JVM in minutes and should be the daily check.
7. **Step 16 applies to escaping.** A model stored as Markdown has to carry every character that a step, a cell or a text block can contain. Most of this week's defects were of that kind: `#`, `<`, `{`, a missing final newline, characters outside ASCII. Search the specs for each of them and put one of each in the twin specs before writing the grammar's lexer.
8. **Step 20 covers the two reasons for the migration.** Neither is checked by the Java tests. Someone has to read a model diff in git after a small spec change and judge whether it is reviewable, and something written in TypeScript has to read the model.
9. **Steps 22 and 23 end with the EMF dependencies gone from the build files,** the `.uml` file name gone from the specs and the search for `org.eclipse.uml2` returning nothing.

---

# The scorecard

The first column is this week. The second is for the next migration. [How the numbers were collected](method) says how each one is measured, so that the two columns can be compared.

| Measure | Markdown migration | UML model migration |
|---|---|---|
| Calendar days, of which preparation | 6, of which 3 | |
| Session hours | 38 | |
| Hours the agent was running tools | 16.3 | |
| Prompts and words typed | 366 and 9,412 | |
| Median prompt | 14 words | |
| Course corrections by the human | about 15 | |
| Longest stretch without a prompt | 76 minutes | |
| Issues closed | 21 | |
| Lines added and removed, whole files | 100,305 and 103,150 | |
| Share of added lines that were generated | 61% | |
| Hand-written main code, net change | +462 lines | |
| Local test runs, and their median | 236, 29 seconds | |
| Foreground local runs that finished within a minute | 82% | |
| CI runs green on the first attempt | 91 of 101 | |
| CI collisions from parallel pushes | 3 | |
| Release cycles, and QA smoke tests passed | 7 and 7 | |
| Regressions that reached a release | 1 | |
| Hours inside waste episodes | 7.8 of 38 | |
| Episodes ended by the human asking about time | 5 | |
| Runs against an environment in the wrong state | 6 | |
| Process rules corrected | 4 | |
| Cost at API list prices | about 249 US dollars | |

The recipe is meant to move five of these numbers: CI collisions, regressions that reached a release, hours inside waste episodes, episodes ended by the human asking about time, and runs against an environment in the wrong state. A second migration that follows steps 4, 13, 15, 16, 25, 27 and 28 should bring four of them to zero and the hours well below a fifth of the total.

For each of the 29 steps the review should also record one of three answers, with one line of evidence: followed, not followed, or did not apply.
