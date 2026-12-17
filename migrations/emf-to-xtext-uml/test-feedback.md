---
title: EMF UML to Markdown UML Migration - How the Tests Carried the Migration
---

* TOC
{:toc}

---

# The claim

In the first two migrations the tests told the agent within half a minute whether a change was right. That was true a third time: the median local test run took 24 seconds, and 41 of the 42 runs in the foreground finished within a minute.

The habit of the second migration held as well. Before each change the agent ran something that was known to pass and said what it expected the change to do. Of the 61 local test runs, 20 were red, and 15 of those were red on purpose.

This migration added a third habit. The new file format and its grammar were tried on the real models before the code that uses them was written. The grammar's own tests read the whole State Machine of one project and write it back, and 672 more files went through the parser before the first green class for the second model existed.

---

# How the tests are built

The [first report](../adoc-to-md-markup/test-feedback#how-the-tests-are-built) describes the design: each test suite is a spec file, the tool chain generates Cucumber tests from it, and the same spec runs once against a library and once against the deployed service.

This is one of the 22 twin specs written for the green State Machine. The second report showed the same spec one migration earlier. It tests that a text block in a Markdown spec becomes one state of the model:

```markdown
# Test-Suite: MarkdownDocstringToPitXtx

@pit-api @pit-api-svc

## Test-Case: Docstring rides on its step's vertex

@GH607

### Given: The spec-prj project src-gen/test/resources/md/specs/ScopeA/Red.md file Feature section is created as follows
| Name | Statements |
| ---- | ---------- |
| Red  | @main      |

### And: The spec-prj project src-gen/test/resources/md/specs/ScopeA/Red.md file Scenarios Steps section is created as follows
| Name | Step                                                         |
| ---- | ------------------------------------------------------------ |
| Walk | Given: The blah application Login page is created as follows |

### And: The spec-prj project src-gen/test/resources/md/specs/ScopeA/Red.md file Scenarios Steps Doc String section is created as follows
| Name | Step                                                         | Content |
| ---- | ------------------------------------------------------------ | ------- |
| Walk | Given: The blah application Login page is created as follows | hello   |

### When: The maven plugin markdown-to-pit-xtx goal is executed with
| Tags |
| ---- |
| main |

### Then: The spec-prj project src/test/resources/uml/pit.main.uml.md file will be present

### And: The spec-prj project src/test/resources/uml/pit.main.uml.md file Vertex section will be created as follows
| Id      | Name                                                  | Content |
| ------- | ----------------------------------------------------- | ------- |
| Start.0 | The blah application Login page is created as follows | hello   |

### And: The spec-prj project src/test/resources/uml/pit.main.uml.md file Edge section will be created as follows
| Source | Target  |
| ------ | ------- |
| Start  | Start.0 |
```

The blue original is the same file with five lines different: the name of the suite, the name of the goal (`markdown-to-pit-emf`), and the name of the model file in three places (`pit.main.orig.uml`). The assertions still say Vertex and Edge, and nothing in them says how the file is written. The two descriptive paragraphs of the spec are left out here.

The test case itself changed on Monday, under #607. A week ago its vertex was named with a checksum of the text block. Now the vertex has the plain name of the step and carries the text.

This is what the file under test looks like. The excerpt is from the model of the Issues project, which has 327 states and 415 transitions in 4,197 lines:

```markdown
# StateMachine: Issues

## Pseudostate: Start Start

## State: Start.0.0.0 The spec-prj project src/test/resources/md/specs/ProcessIssues.md file testStepContainerList/1/testStepList node is created as follows

### EAnnotation: dataTable

| key | value                                        |
| --- | -------------------------------------------- |
| 0   | Test Step Full Name \|                       |
| 1   | The daily batchjob Output file is present \| |
| 2   | The daily batchjob \|                        |

## FinalState: End End

## Transition: Start -> Start.0
## Transition: Start.0 -> Start.0.0
```

| Module | Level | Tests on 12 December | While blue and green both existed | Tests on 17 December |
|---|---|---|---|---|
| sheep-dog-grammar | library | 186 | 186 | 186 |
| sheepdogmarkdown (Xtext grammar) | library | 142 | 142 | 142 |
| sheepdogcucumber (Xtext grammar) | library | 109 | 109 | 109 |
| sheepdogumlmark (Xtext grammar, new) | library | none | 57 | 57 |
| sheep-dog-pit-api | library | 68 | 141 | 71 |
| sheep-dog-cucumber-gen | library | 72 | 144 | 72 |
| sheep-dog-pst-api | library | 40 | 83 | 43 |
| sheep-dog-pit-api-svc | service, against a cluster | 67 | 138 | 69 |
| sheep-dog-pst-api-svc | service, against a cluster, and unit tests | 46 | 86 | 40 |
| sheep-dog-cucumber-gen-svc | service, against a cluster | 10 | 20 | 10 |
| darmok-maven-plugin | Maven plugin, with fakes | 105 | 105 | 105 |
| sheep-dog-svc-maven-plugin | Maven plugin, against a cluster | 11 | 22 | 11 |
| sheep-dog-mgmt-maven-plugin | Maven plugin | 6 | 6 | 6 |
| **Total** | | **862** | **1,239** | **921** |

1. The middle column is the CI run of Wednesday at 20:42, after green had been pushed for both models and before any of blue was deleted.
2. The 59 tests that the migration added are the 57 of the new grammar, two test cases of #607 in the library and in the service, one for text blocks in the State Machine, and three that compare a whole model file in the Interaction library. Six unit tests of the Interaction service were deleted with blue.
3. Those six are the only tests that were removed without a green counterpart. Five of them checked how the blue controller reports an exception, with a mocked service behind it. The transcripts have no discussion of them.

---

# The feedback loops, fastest first

| Loop | What it answers | Time per run | Used for |
|---|---|---|---|
| Ten-second check of a cluster | Is the environment in the state the next run assumes? | 1 to 4 seconds | Before each regeneration, dev run and deploy, 17 times by name |
| One library module | Does the model or converter still behave as specified? | 24 seconds at the median | Every code change, red and then green |
| The grammar's own tests | Does the parser read the real model files and write them back unchanged? | 22 to 29 seconds | Every change to the grammar, the lexer and the formatter |
| The same requests sent to two routes | Do blue and green answer an editor request the same way? | Seconds | Fifteen requests before the first cutover |
| Throwaway program in one process | Do old and new give the same result for every real input? | 20 seconds to 15 minutes | The State Machine, the Interaction, and the grammar on 672 files |
| Regenerate one project's tests and diff | Did this spec change produce exactly the generated tests that were expected? | One and a half to 2 minutes | Every set of twin specs, every deletion |
| One service module with integration tests | Do the endpoint, the ingress route and the messaging work? | 2.4 to 3.9 minutes, in the background | Endpoints and plugin goals |
| Regenerate the tests of all nine projects and diff | Does the whole pipeline still produce the same tests? | Ten and a half minutes | The baseline, after green for the Interaction, before the second cutover |
| CI for one repository | Does a build from a fresh checkout pass, with integration tests in the int environment? | 0.7 to 6.4 minutes at the median | Every push, 38 runs |
| Release, QA deploy, smoke test | Do the released versions work together? | 10 to 15 minutes | 4 times |
| A person using the graph viewer | Does the viewer load, show and edit the real model? | 8 minutes to an hour and a half | 5 times |

Of the 61 local Maven runs that executed tests, 42 ran in the foreground. Their median was 24 seconds and the slowest took three minutes. The other 19 were started in the background and, from Wednesday evening on, checked once a minute.

| Day | Local test runs | Green | Red | Red on purpose |
|---|---|---|---|---|
| Sun 13 Dec | 0 | 0 | 0 | 0 |
| Mon 14 Dec | 12 | 10 | 2 | 2 |
| Tue 15 Dec | 9 | 4 | 5 | 3 |
| Wed 16 Dec | 34 | 22 | 12 | 9 |
| Thu 17 Dec | 6 | 5 | 1 | 1 |
| **Total** | **61** | **41** | **20** | **15** |

The agent also ran 20 compile-only checks.

The five red runs that were not meant to be red were short. Two were the first runs of the new grammar's tests on Tuesday night. One followed a simplification of the formatter on Wednesday morning. One was a build in which a library was missing from the class path, and one was a build of the viewer after the old parser was deleted. The longest took four and a half minutes to turn green.

There was one run for every 20 minutes of session time, as in the second migration. Most of the new code was again a copy of code that already had tests.

---

# Seven ways the tests were used

## 1. A baseline before the first change

The recipe's step 4 was the first thing done on Monday, in a session of its own, before the defect that was known to be there was touched.

1. The State Machine of the Issues project was converted to its fifteen spec files and back. The diff was empty.
2. The tests of all nine projects were regenerated on QA in ten and a half minutes. No file changed.
3. The agent compared the model built from the spec files with the model in git. The spec files were the same, and the models were not: 524 states against 529. In three places the file in git had two sibling states with the same content, and the conversion merges them.

Item 3 is the kind of finding a baseline is for. It did not need a fix, and the agent wrote it into the umbrella issue with the two ways a later comparison could deal with it.

The same habit showed before each step. The library's tests were run and counted before #607 (68 of 68), before green for the State Machine (70 of 70) and before green for the Interaction (40 of 40).

## 2. Real files before the grammar

Recipe step 8 says to review samples of the new format before writing code. On Tuesday the samples were not written by hand. The agent wrote a script that renders the real model, and Farhan reviewed its output for two hours. What came out of the review was a format and a set of files to test it with.

1. **Golden masters.** Three files went into the grammar project as test data: the whole State Machine of the Issues project, 4,135 lines, and two classes of the Interaction model. The grammar's tests parse each one and write it back, and the result has to be the same file.
2. **Real text for the lexer.** The lexer is written by hand, after the one of the older Markdown grammar, and reads a line at a time. Twenty-five of the first 54 tests are for it. Before writing them the agent searched the models and the specs for the characters that could confuse it, so that the tests use text that occurs.
3. **All of the second model.** On Wednesday, before any green code for the Interaction, the models of all nine projects and of the whole spec set were built, written as Markdown and split into one file per class. All 672 files parsed without an error and were saved back unchanged.

The third check found something. Saved from a fresh copy, 63 text blocks of one line came back as table rows. It was the case that green for the State Machine had met two hours earlier, and the class that solves it was copied.

## 3. Twin specs, red and then green

| Work | Twin specs | Red | Green |
|---|---|---|---|
| State Machine, library | 22 specs by script, Wed 16:32 | 16:35, the 70 new tests fail because nothing is bound to the new goals | 16:45, 140 pass |
| State Machine, one new test case | Written at 17:45 | 17:48, 1 of 141 fails | 17:50, 141 pass |
| State Machine, service and plugin | The same twins | Compiled, and not run until the code was complete | 18:15 and 18:19 on dev, 138 and 12 pass |
| Interaction, first library | 45 specs by script, Wed 19:41 to 19:55 | 19:51, 43 of 43 new tests fail | 19:52, and 83 pass at 19:53 |
| Interaction, second library | The same twins | 19:58, 72 of 72 fail | 19:59, and 144 pass at 20:00 |
| Interaction, first service | 20 integration-test suites | 20:08, 40 of 40 fail | 20:12 on dev, 80 pass |
| Interaction, second service | 10 integration tests | 20:12, 10 of 10 fail | 20:17 on dev, 20 pass |
| Interaction, Maven plugin | 6 suites | 20:17, 10 of 10 fail | 20:21 on dev, 22 pass |

Each red was announced before it was run, and the reason was checked afterwards:

> Red confirmed: 43/43 twin tests fail only because the two new goals aren't bound (24 markdown-to-pst-xtx, 19 pst-xtx-to-markdown).

On Wednesday afternoon the services of the State Machine were not seen red. By the evening the agent had a cheaper way to get a red run from a service: it set the two goal classes aside, ran the integration tests without deploying anything, and put the classes back.

The generated code did one more check on the twins. After the first 41 twin specs the generated interfaces for green had fewer methods than the ones for blue. Four blue specs had no twin yet:

> The 3-spec choice was mine, not a rule; recipe step 21 wants every blue spec twinned, so I'm adding the 4 missing Usage twins

## 4. Old and new compared in one process

| When | What it compared | Time | What it found |
|---|---|---|---|
| Mon 10:06 | The State Machine converted to spec files and back, on the old code | 20 seconds | No difference in the spec files. Five states fewer in the model |
| Wed 16:47 | Blue and green State Machine code over the model file and over the spec files, with no tag and with each of 30 tags | 161 seconds for the first pass, 5 minutes for the tags in four processes | 16 differences with one cause: five lines that hold only spaces |
| Wed 19:02 | The grammar against the Interaction models of every project | 5 minutes to build ten models | 672 files pass. 63 one-line text blocks need the class from the State Machine |
| Wed 19:37 | Blue and green Interaction code over all ten sets of specs | 13 minutes, most of it for the whole spec set | All equivalent. 256 documents for the whole spec set, none differ |
| Wed 22:04 | Fifteen editor requests, sent to the blue and to the green route on QA | Seconds | One answer differs after an edge is moved |
| Thu 08:43 | Cucumber files converted back to specs through blue and through green, on QA | 5 minutes | One project identical in 55 files. Another identical in 46 of 47, and both fail on the 47th |

The cluster was used at the end, as the recipe says: the tests of all nine projects were regenerated through green on dev on Wednesday at 20:25 and on QA on Thursday at 08:31. Neither run changed a file.

## 5. Say what the diff will be, then read it

Every regeneration and every deletion was preceded by a statement of what should come out.

1. Monday: "Runners are intact now: 12 expected changes, no deletions."
2. Wednesday 17:48: "I expect 141 tests with one failure: the new case, because the docstring is still written as a table row"
3. Wednesday 23:20: "The smoke test passed with 180 files. That is the previous 202 less the 22 deleted specs."
4. Thursday 08:54: "The diff matches the prediction exactly: 12 features plus the steps class and interface."

The first one is the end of a slip. The first regeneration on Monday had replaced 21 integration-test runners with unit-test runners, because the script for that project leaves out an argument. The agent saw deletions where it expected none and ran it again.

## 6. Proving that a test can fail

The recipe's step 7 asks for the old implementation to be broken on purpose. Farhan dropped it for the twins on Tuesday: "if we generate the test automation and they pass, that's suspicious". A twin is generated before its code exists, so it is seen red anyway.

The step was still used where a test passed the first time. On Tuesday night the grammar's tests for the Interaction model passed on their first run, because the lexer written for the State Machine already did what they need. The agent took keywords out of the lexer until every one of them had failed.

| When | What was broken | Result |
|---|---|---|
| Tue 23:23 | The formatter and the escaping, in a run of six tests | All six failed |
| Tue 23:28 | The keyword for a message, removed from the lexer | Nine tests failed |
| Tue 23:29 | The keywords for a class and for an interaction, one after the other | The other three failed |
| Thu 08:54 | Nothing. The specs of Darmok were changed before its code | 81 of 105 failed |

After the fourth one the agent did not stop at the count. Darmok's tests run against a fake that plays back recorded commands, and a fake can fail for reasons of its own. The agent read the fake's log to confirm that the command it had not expected was the old goal name.

## 7. A hand test with a script behind it

The graph viewer has no automated tests, and both migrations before this one found a defect in it by hand. This time the agent built two checks around the hand test.

1. On Monday it wrote a throwaway program that drives the viewer's own code against the service on dev. It grew from 18 checks to 71 as the design changed during the afternoon.
2. On Wednesday, before asking Farhan to test the cutover, it sent the fifteen requests the viewer can make to both routes and compared the answers. That found the one defect of the cutover, three minutes before the hand test would have.

Farhan's five hand tests found no defect. They did change the design four times on Monday.

---

# What the tests and checks caught before anything was pushed

1. The baseline found that the model file in git and the model built from the specs differ in five states, before any code had changed.
2. A statement of the expected diff exposed a regeneration that had replaced 21 test runners.
3. The model conversion on dev on Monday produced nothing, because the agent had deleted the folder it reads from. The check on the result showed the old shape, and the folder came back from git.
4. The comparison of blue and green found five lines of spaces that 140 passing tests had not.
5. The grammar check on 672 real files found the one-line text blocks before the code for them was written.
6. The generated interfaces showed that four blue specs had no twin.
7. The comparison of two routes found that the converted model file listed its transitions in another order.
8. A build of the viewer failed on three log lines after the old parser was deleted.

One thing reached CI. [Environments, CI and releases](environments-and-releases#the-one-red-run) has it: a build that only fails when it does not start with a clean step.

---

# What the tests did not catch

1. **The graph viewer.** It still has no automated tests. The throwaway program of Monday was not kept.
2. **Code that went in without a spec.** On Monday the agent proposed a test case for a new field in the editor's requests. Farhan's answer was that the editor is tested by hand, and the 27 lines in the library and the change in the service went in without one.
3. **A build that CI runs differently.** Every local build includes the clean step. CI's does not, and one plugin behaves differently in that case.
4. **Tests that were deleted with blue.** Six unit tests of the Interaction service have no green counterpart.
5. **Old defects that both sides share.** Converting one spec file back from Cucumber fails in blue and in green. Asking a service for a step object that does not exist returns a server error on both. Green copied both, and neither has an issue.
6. **The copy of a generated file.** One spec file exists twice in the specs repository, and the copy has been behind since Monday.

Items 1 to 4 are the finding of the first two reports in new places: what is not in a test is found by a person, by a comparison on real input, or by CI, in that order of cost. Item 5 is the price of the rule that green must behave like blue.

---

# The lesson of Wednesday night

On Tuesday at 21:36 the agent told Farhan that its rendering script lists states and transitions in the order of their ids, and not in the order of the XMI file. Farhan answered that this was fine. At 22:14 the agent named the order again, as something the two samples did differently, and Farhan answered: "the grammar doesn't care about the order, so this isn't an issue".

That is true of the grammar. It is not true of the editor. When an edge is moved, the service numbers the states again, and it does so in the order of the transitions. On Wednesday at 22:04 the same request gave different state ids on the two routes.

The agent's own check of the conversion had passed an hour earlier. It compared the records of the old file and the new file after sorting both:

> Compare twins in order, not as sets. My conversion check sorted both sides, so it hid the transition-order bug.

The cost was three minutes, because a second check with real requests was already planned. The lesson is in how the first check was written. A comparison that normalises both sides can only find what the normalisation leaves in, and the decision that order did not matter had been made about the grammar, a day before anyone asked what else reads the file.

No test was written for it. The fix was in a conversion script that was thrown away the same evening, and the file in git now has the right order. A test case that moves an edge and compares the ids would still be worth having. [The recipe, reviewed](recipe-review) takes this up under step 14.
