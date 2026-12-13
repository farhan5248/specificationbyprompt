---
title: GraphML to UML Migration - How the Tests Carried the Migration
---

* TOC
{:toc}

---

# The claim

In the first migration the tests told the agent within half a minute whether a change was right. That was true again: the median local test run took 27 seconds.

This migration added a second habit, taken from the recipe. Before each change the agent ran something that was known to pass, and wrote down what it expected the change to do to it. A difference after the change could then only come from the change. Of the 65 local test runs only one was red without being meant to be.

---

# How the tests are built

The [first report](../adoc-to-md-markup/test-feedback#how-the-tests-are-built) describes the design: each test suite is a spec file, the tool chain generates Cucumber tests from it, and the same spec runs once against a library and once against the deployed service.

This is one of the 22 twin specs written for the new implementation. It tests that a text block in a Markdown spec becomes one vertex of the graph model:

```markdown
# Test-Suite: MarkdownDocstringToPitEmf

@pit-api @pit-api-svc

## Test-Case: Docstring collapses to a single SHA1 cell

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

### When: The maven plugin markdown-to-pit-emf goal is executed with
| Tags |
| ---- |
| main |

### Then: The spec-prj project src/test/resources/uml/pit.main.orig.uml file will be present

### And: The spec-prj project src/test/resources/uml/pit.main.orig.uml file Edge section will be created as follows
| Source | Target                                                                                                   |
| ------ | -------------------------------------------------------------------------------------------------------- |
| Start  | The blah application Login page is created as follows [Content=aaf4c61ddcc5e8a2dabede0f3b482cd9aea9434d] |
```

The blue original is the same file with five lines different: the name of the suite, the name of the goal (`markdown-to-graphml`), and the name of the model file in three places (`graphml/pit.main.orig.graphml`). The assertions still say Vertex and Edge. The two descriptive paragraphs and one assertion of the spec are left out here.

That is what the second preparation step came down to. The specs were not rewritten in neutral words. They were made cheap to copy.

| Module | Level | Tests on 7 December | While blue and green both existed | Tests on 12 December |
|---|---|---|---|---|
| sheep-dog-grammar | library | 186 | 186 | 186 |
| sheepdogmarkdown (Xtext grammar) | library | 142 | 142 | 142 |
| sheepdogcucumber (Xtext grammar) | library | 109 | 109 | 109 |
| sheep-dog-pit-api, before Friday sheep-dog-graphml-api | library | 74 | 135 | 68 |
| sheep-dog-cucumber-gen | library | 72 | 72 | 72 |
| sheep-dog-pst-api, before Friday sheep-dog-uml-api | library | 40 | 40 | 40 |
| sheep-dog-mbt | library | 6 | removed | removed |
| sheep-dog-pit-api-svc | service, against a cluster | 68 | 133 | 67 |
| sheep-dog-pst-api-svc | service, against a cluster, and unit tests | 46 | 46 | 46 |
| sheep-dog-cucumber-gen-svc | service, against a cluster | 10 | 10 | 10 |
| sheep-dog-mbt-svc | service, against a cluster | 6 | removed | removed |
| darmok-maven-plugin | Maven plugin, with fakes | 105 | 105 | 105 |
| sheep-dog-svc-maven-plugin | Maven plugin, against a cluster | 11 | 12 | 11 |
| sheep-dog-mgmt-maven-plugin | Maven plugin | 6 | 6 | 6 |
| **Total** | | **881** | **996** | **862** |

The first report gave 864 for 7 December. [The method page](method#corrections-to-the-first-report) explains the difference.

The graph library ended with 68 tests where it started with 74. Eight tests went with the second model and the flags, and two were added: one for duplicate edges and one for a step shared by two suites.

---

# The feedback loops, fastest first

| Loop | What it answers | Time per run | Used for |
|---|---|---|---|
| Ten-second check of a cluster | Is the environment in the state the next run assumes? | 10 to 15 seconds | Before each regeneration, release and deploy |
| One library module | Does the model or converter still behave as specified? | 27 seconds at the median | Every code change, red and then green |
| Model dump before and after | Did changing a test's input change the model it builds? | A few seconds more | 39 inputs in six specs, #635 |
| Throwaway program in one process | Do old and new give the same result for every real input? | 9 seconds to 6.5 minutes | The baseline, the merge of the models, blue against green |
| Regenerate one project's tests and diff | Did this spec change produce exactly the generated tests that were expected? | Half a minute to 4 minutes | Every set of twin specs, every deletion |
| One service module with integration tests | Do the endpoint, the ingress route and the messaging work? | 2.3 to 4.6 minutes, in the background | Endpoints and plugin goals |
| Regenerate the tests of six to eleven projects and diff | Does the whole pipeline still produce the same tests? | 8 to 13 minutes | After each step of #634 and after the renames, five times |
| CI for one repository | Does a clean build pass, with integration tests in the int environment? | 0.7 to 6.1 minutes at the median | Every push, 47 runs |
| Release, QA deploy, smoke test | Do the released versions work together? | 9 to 15 minutes, and 35 once | 6 times |
| A person using the graph viewer | Does the viewer load, walk and edit the real model? | 5 to 24 minutes | 3 times |

Of the 65 local Maven runs that executed tests, 35 ran in the foreground. Their median was 27 seconds and 34 of them finished within a minute. The other 30 were started in the background and checked once a minute.

| Day | Local test runs | Green | Red | Red on purpose |
|---|---|---|---|---|
| Tue 8 Dec | 0 | 0 | 0 | 0 |
| Wed 9 Dec | 10 | 8 | 2 | 1 |
| Thu 10 Dec | 8 | 8 | 0 | 0 |
| Fri 11 Dec | 35 | 28 | 7 | 7 |
| Sat 12 Dec | 12 | 9 | 3 | 3 |
| **Total** | **65** | **53** | **12** | **11** |

The agent also ran 19 compile-only checks, four of them to see a compile error it expected.

Thursday, the day of three releases and of deleting a model, a service and a library, had no red run. Neither did Saturday after 13:33, when the model file was switched and blue was deleted.

There were far fewer runs than last time: one for every 19 minutes of session time, against one for every 10. Most of the new code was a copy of code that already had tests, and there was little to find out by trial.

---

# Six ways the tests were used

## 1. A baseline before the first change

The recipe's largest lesson from the first migration was to run the equivalence check on the old system before changing it. On Wednesday the agent did that first.

1. The graph library's 74 tests passed in 27 seconds.
2. A throwaway program ran the round trip from specs to graph model and back in one process, in nine seconds.
3. The tests of all eleven projects were regenerated against QA in eleven minutes, with no diff.

The round trip was not clean. One spec file came back with the columns of a step table in another order, and a long description overflowed the stack. Both were old. Farhan decided what to do with each before the merge of the two models began: normalise the column order, and leave the overflow because graphml was going away.

On Friday the same habit showed in a smaller form. Before deleting the flags the agent ran the library's 68 tests and the service's 66 integration tests and recorded the counts, and it compared against them afterwards.

## 2. Model dumps for refactoring test inputs

Six specs fed the graph library 39 blocks of raw graphml XML. They could not have twins as long as their input was written in the old format.

The agent added a temporary hook that dumped the model each test built, ran the tests, converted the inputs to tables of vertices and edges, ran the tests again and compared: 36 dumps in the library and 39 in the service. It converted one test by hand first. Its dump showed two changes the agent had expected and one it had not:

> The dump shows the two expected normalizations, plus one I didn't expect: `putEdge` marks the edge reversed.

Nothing read that mark. It was deleted with the other flags two hours later. The other 38 inputs were converted by a script, with "0 unexpected differences", and the hook was removed before the commit.

## 3. Twin specs, red twice, then green

Farhan's instruction was to see two kinds of red: "verify it fails first for compile and then for incomplete implementation".

| Work | Twin specs | Red | Green |
|---|---|---|---|
| Pipeline half, library | 16 specs by script, Fri 21:56 | 22:01, 31 errors. 22:12, a compile error. 22:13, 13 failures on a plain copy | 22:19, 98 tests pass |
| Pipeline half, service | 13 integration-test classes | 23:00, a compile error. 23:05, one test against a chart without the new routes | 23:14, 93 pass |
| Pipeline half, Maven plugin | 1 integration test | 23:17, the goal is missing. 23:28, a 404 | 23:32, 12 pass |
| Editor half, library | 6 specs by script, Sat 13:08 | 13:15, a compile error. 13:16, 36 of 135 fail | 13:21, 135 pass |
| Editor half, service | 39 integration tests | 13:33, 38 of 39 fail | 13:42, 133 pass |

Each red was announced before it was run, for example:

> Compile fails as expected: the UML library and `PitEmfModel` don't exist yet.

> Runtime red confirmed: exactly the 36 new twins fail (16 vertex, 13 edge, 7 subtree) and the existing 99 still pass.

The second red of the Maven plugin took eleven minutes to arrive, because the plugin retries a failing call sixty times. It is the slowest test run of the week and it was a red the agent had asked for.

## 4. Old and new compared in one process

The recipe asks for a throwaway program that runs old and new over every real input in one process. Four were written, each before it was needed.

| When | What it compared | Time per run | What it found |
|---|---|---|---|
| Wed 22:50 | The specs of one project, converted to the graph model and back, on the old code | 9 seconds | One file with a changed column order. A stack overflow on a long description |
| Wed 23:50 | The old way of walking the model and the new one, on every real input | 1 minute | 153 of 154 results identical. One crash, on an old defect with braces |
| Fri 22:20 | All 149 spec files converted by blue and by green, in 52 runs | 5.5 to 6.5 minutes | Two defects in green and two old ones in blue |
| Sat 16:49 | The viewer's new TypeScript parser against the Java model, on the real model file | Seconds | No difference |

Friday's comparison is the one that mattered. All 98 tests, twins included, had passed at 22:19. Twenty minutes later the comparison showed two things green did differently on real input: a step where the test cases of two suites end was saved without a suite, and a text block kept a trailing blank line. The twin specs had neither case.

The cluster was used once at the end, as the recipe says. On Saturday at 15:50 the specs were regenerated from the converted model file on QA and "produced no diff, as predicted".

## 5. Say what the diff will be, then read it

Every regeneration was preceded by a statement of what git should show afterwards. The statements were specific enough to be wrong.

1. Wednesday: "The diff is exactly as predicted."
2. Thursday 00:15: "Six feature files changed as I predicted. One thing I didn't predict: the mbt-to-graphml goal's generated interface and step-defs each lost an overload."
3. Friday 22:01: "Forward-engineering only added files; nothing existing changed."
4. Saturday 17:27: "As expected: 66 deletions, no modifications or additions."
5. Saturday 17:35: "87 deletions as expected, plus one untracked file I didn't expect."

The fifth one caught a mistake. The untracked file meant that the generated suites had landed in the wrong folder, because the command lacked an argument. The run was repeated with the argument and gave "68 deletions, nothing else, as expected". Without the stated number the 87 deletions would have looked plausible.

## 6. Proving that a test can fail

The recipe's step 7 asks for the old implementation to be broken on purpose. Farhan asked what the point was, heard that the first migration had hardly done it, and kept it: "that's basically TDD RGR which we always do". It was done four times, and once the tests did not notice.

| When | What was broken | Result |
|---|---|---|
| Wed 23:09 | The code that puts the shared setup of a suite first | The tests still passed. They do not check where the setup sits |
| Fri 18:38 | Three places in the blue model class | Four tests failed. Restored, 68 of 68 |
| Fri 23:57 | The fix for the step shared by two suites, removed again | The new test failed with the wrong suite name. Restored, 99 of 99 |
| Sat 13:22 | The rules of green's subtree operations | Red, as intended |

The first row is a gap in the tests that was reported and left. The agent's words:

> The 4.1 tests don't check where the Background sits. I moved it last on purpose and they still passed, then reverted.

The red run of Saturday at 13:33 did the same job without a deliberate break. One of the 39 new integration tests passed although the code it was written for did not exist yet:

> Only one scenario passed in red, vacuously: its Then checks only vertex names, which a re-attach doesn't change.

The agent added an assertion on the edge to the green spec. The blue spec had the same weakness and was deleted four hours later.

---

# What the tests and checks caught before anything was pushed

1. The baseline found a column order that did not survive the round trip, before any code had changed.
2. A service build on Thursday at 00:17 failed in four test classes. The test code saved the model file in the wrong step. Fixed and green nine minutes later.
3. The model dump showed that adding an edge also marked it as reversed. Nothing read the mark, and it went with the other flags.
4. The comparison of blue and green found two defects in green that 98 passing tests had not.
5. A red run found a test that could not fail.
6. A stated number of deletions exposed a regeneration into the wrong folder.
7. Before pushing the renames, the agent saw that the service build would download a chart that did not exist under the new name yet, and had it published first.

None of these reached CI. All 74 CI runs of the week were green.

---

# What the tests did not catch

1. **The graph viewer.** The VS Code extension still has no automated tests. On Friday the agent's cleanup removed a legend entry that 34 vertices of the real model pointed to. The library's 67 tests and the service's 66 integration tests passed. Farhan saw a red node in the viewer four minutes after installing it. The agent's answer began: "Your edits to the model didn't cause it. My cleanup did."
2. **Cases the specs do not have.** The two defects in green were in cases that no twin spec covered. The comparison on the real specs found them. One of the two still has no test.
3. **The order of a release.** The smoke test on QA is run by a Maven plugin, and after a rename it needs the newly released plugin. Nothing checks that the plugin has been released before the deploy starts.
4. **The state of the environments.** A cluster that had run out of memory, and a dev environment scaled to zero when Farhan tested by hand. The first was found by the ten-second check and the second by a 503.

Items 1 to 3 are the same finding as last time in a new place: what is not in a test is found by a person, by a comparison on real input, or by a timeout, in that order of cost.

---

# The lesson of Friday night

The recipe's step 15 says: for every difference, write the smallest test that shows it before touching the code. On Friday at 22:41 the agent fixed both differences in green as soon as the comparison showed them, and checked the fixes by running the comparison again, at six minutes a run.

Fifty minutes later the agent raised the step itself, in a multiple-choice question: "Recipe step 15 asks for the smallest test per difference. Which should get a spec test case". By then the fixes were in, and the question described them in terms that Farhan could not follow:

> I don't get this problem. If CI passes, that means the blue had no failing tests. So are you unable to make green pass those same tests?

It took fifteen minutes to explain what had been fixed and why no test had seen it. Six minutes after that the test was written, the fix had been taken out to see the test fail, and it was back in.

The cost was small. The order still matters. A test written first would have been the explanation: one small spec that fails, shown to Farhan, instead of a paragraph about suites and leaves. [The recipe, reviewed](recipe-review) proposes a wording for step 15 that names the moment it applies.
