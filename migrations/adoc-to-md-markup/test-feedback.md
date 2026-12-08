---
title: Markdown Migration - How the Tests Carried the Migration
---

* TOC
{:toc}

---

# The claim

The agent could change a hundred thousand lines in three days because after every change something told it, within about half a minute, whether the change was right. That something was the existing test suite, run locally.

There was no large end-to-end suite. At the end of the week there were about 860 automated tests in 13 Maven modules, and the largest module had 186. They were enough because of how they are built.

---

# How the tests are built

Each test suite is a spec file written in the project's own language. The tool chain converts the spec to a UML model and the model to Cucumber feature files and Java step definitions. This is called forward engineering. Hand-written classes behind the generated interfaces do the actual work.

This is one complete spec in the new Markdown syntax. It tests that a text block in a Markdown spec reaches the UML model:

```markdown
# Test-Suite: MarkdownDocStringToUML

@uml-api @uml-api-svc

## Test-Case: One line

### Given: The spec-prj project src/test/resources/md/specs/Process.md file Feature section is created as follows
| Name    |
| ------- |
| Process |

### And: The spec-prj project src/test/resources/md/specs/Process.md file Scenarios Steps section is created as follows
| Name   | Step                                         |
| ------ | -------------------------------------------- |
| Submit | Given: The Object page is created as follows |

### And: The spec-prj project src/test/resources/md/specs/Process.md file Scenarios Steps Doc String section is created as follows
| Name   | Step                                         | Content |
| ------ | -------------------------------------------- | ------- |
| Submit | Given: The Object page is created as follows | text1   |

### When: The maven plugin markdown-to-uml goal is executed

### Then: The spec-prj project uml/pst.default.orig.uml file will be present

### And: The spec-prj project uml/pst.default.orig.uml file Interaction Messages section will be created as follows
| Interaction Name       | Message                               | Argument Name | Annotation Detail |
| ---------------------- | ------------------------------------- | ------------- | ----------------- |
| specs::Process::Submit | The Object page is created as follows | docString     | 0 -> text1        |
```

Three properties of this design mattered for the migration.

1. **The same spec runs at two levels.** The tags `@uml-api` and `@uml-api-svc` generate the test twice: once against the library in a plain unit-test run, and once against the deployed REST service as an integration test. The fast run finds the logic errors and the slow run finds the wiring errors.
2. **The tool chain processes its own specs.** The 240 spec files are both the tests and a corpus of real input for the converters. Converting them is a test of the converters.
3. **Generated tests are a readable diff.** When behaviour changes, the regenerated feature files and step definitions change, and git shows exactly where.

| Module | Level | Tests at the end of the week |
|---|---|---|
| sheep-dog-grammar | library | 186 |
| sheepdogmarkdown (Xtext grammar) | library | 142 |
| sheepdogcucumber (Xtext grammar) | library | 104 |
| sheep-dog-graphml-api | library | 74 |
| sheep-dog-cucumber-gen | library | 72 |
| sheep-dog-uml-api | library | 40 |
| sheep-dog-mbt | library | 6 |
| sheep-dog-graphml-api-svc | service, against a cluster | 68 |
| sheep-dog-uml-api-svc | service, against a cluster | 40 |
| sheep-dog-cucumber-gen-svc | service, against a cluster | 10 |
| sheep-dog-mbt-svc | service, against a cluster | 6 |
| darmok-maven-plugin | Maven plugin, with fakes | 105 |
| sheep-dog-svc-maven-plugin | Maven plugin, against a cluster | 11 |
| **Total** | | **864** |

While both formats were supported the total was 1,136, because every converter test existed twice.

---

# The feedback loops, fastest first

| Loop | What it answers | Time per run | Used for |
|---|---|---|---|
| One parser or lexer test class | Does this line of text produce these tokens? | 21 seconds | The lexer rewrite: 18 tests, 8 red at first |
| One library module | Does the grammar, converter or generator still behave as specified? | 29 seconds at the median | Every code change, red and then green |
| Model dump before and after | Did refactoring a test's input change the model it builds? | A few seconds more | 34 specs in #44, 121 dumps compared |
| Throwaway program on the whole corpus | Does every spec file survive this conversion, or tokenise the same way in two lexers? | 5.5 minutes for a full in-process round trip | The lossless check, the formatter fix |
| One service module with integration tests | Do the endpoint, the ingress route and the messaging work? | Several minutes, run in the background | Endpoints and plugin goals |
| Regenerate every project's tests and diff | Does the whole pipeline produce the same tests from the specs? | 26 to 30 minutes | Proof for #623, the swap in #627 |
| Round trip on the dev cluster | Is any content lost between formats? | 20 to 25 minutes | #482 |
| CI for one repository | Does a clean build pass, with integration tests in the int environment? | 1 to 7 minutes | Every push, 66 runs |
| Release, QA deploy, smoke test | Do the released versions work together? | 7 to 14 minutes | 7 times |
| A person using the editor | Does the extension start, highlight and validate? | Minutes | #625, #628 |

Of the 236 local Maven runs that executed tests, 193 ran in the foreground. Their median was 29 seconds, 82% finished within a minute and 94% within two. The other 43 were the slow ones and were started in the background while the agent did something else.

| Day | Local test runs | Green | Red | Not determinable |
|---|---|---|---|---|
| Wed 2 Dec | 3 | 1 | 0 | 2 |
| Thu 3 Dec | 38 | 25 | 10 | 3 |
| Fri 4 Dec | 51 | 28 | 16 | 6 |
| Sat 5 Dec | 91 | 49 | 24 | 17 |
| Sun 6 Dec | 37 | 18 | 18 | 1 |
| Mon 7 Dec | 16 | 15 | 0 | 1 |

Two things stand out. Saturday, the day the grammar and converters were written, had a local test run every seven minutes. And Monday, the day 76,000 lines were deleted, had no red run at all.

---

# Six ways the tests were used

## 1. Specs first, red before green

Every new behaviour started as a spec that Farhan could read. The generated tests then failed for the expected reason before any code was written.

| Work | Specs written | Red | Green |
|---|---|---|---|
| Markdown converters in the UML library (#482) | 19 specs, 37 test cases, Sat 17:50 | 17:54, 39 errors | 17:58, 79 tests pass |
| Markdown in the graph library (#626) | 13 specs, Mon 00:59 | 01:06, 26 of 100 fail | 01:11, 100 pass |
| Darmok on the Markdown API (#630) | fixtures in 35 specs, Mon 00:32 | 00:34, 88 of 105 fail | 00:36, 105 pass |
| Windows line endings (#57) | 2 parser tests | 1 fails with "mismatched character" | 15 minutes from first prompt to commit |

The red step is not ceremony. In #630 the agent checked that the tests failed "for markdown reasons", in Farhan's phrase, before swapping the implementation.

## 2. Twin specs for a blue/green cutover

The Markdown converters got their own specs, written as twins of the AsciiDoc converter specs. Until Monday evening both sets ran side by side: 79 tests in the UML library instead of 40, and 100 in the graph library instead of 74.

Before deleting anything on Monday the agent checked the pairing:

> All 32 asciidoc converter specs have exact markdown twins (same test cases, same tags), so they can go.

The old specs, the old converters and the old grammar were then deleted. None of Monday's 16 local test runs was red.

## 3. Model dumps for refactoring test inputs

Many specs fed the converters a whole AsciiDoc document inside a text block. Those inputs had to change before the format could. For each of the 34 specs in #44 the agent captured a dump of the model built from the old input, rewrote the input as small tables, and compared the dump of the model built from the new input. 42, 19 and 60 dumps in three groups matched, and ten generated files matched their old text line for line.

The capture code was throwaway. It was deleted before the commit.

## 4. The corpus as a test

To show that no content would be lost, all 240 spec files were converted AsciiDoc to model to Markdown to model to AsciiDoc and compared with git.

The first comparison showed differences in 72 files. To find out which were caused by Markdown, the agent ran a second round trip that never left AsciiDoc and compared the two results:

> The baseline settles it: markdown itself introduces no new losses.

Almost every difference also appeared in the AsciiDoc-only round trip, so it was older than Markdown. Step names written in a short form were expanded (344 steps in 69 specs), table padding was normalised, and a few real losses had always been there unnoticed: paragraph breaks, text after a `#`, and `<=` in a table cell. The harmless differences were committed separately as whitespace-only and expansion-only changes, so that later comparisons showed only real ones.

## 5. Regenerate everything and read the diff

After a change to the pipeline, regenerating the tests of all eleven projects should produce either no diff or exactly the predicted one.

1. For #623 the agent predicted that four Darmok steps would change from "edge" to "vertex" steps and nothing else. The regeneration produced a diff in one file with exactly those four steps.
2. For #627 the regeneration from Markdown was expected to change nothing. It did change one thing, and Farhan saw it while reading the diff of one feature file: a placeholder written as `Object{Index}` had become something else. That was a regression from #482.
3. The same regeneration put the real `—` back in about a hundred lines of previously generated files that had `?`, and restored a sentence that an old comment-parsing defect had cut off after a `#`. Both were fixes from the round-trip work showing up in files nobody had been looking at.

## 6. Proving that an assertion can fail

When a new kind of assertion passed on its first run, the agent broke it on purpose:

> Every step ran and passed. To be sure the stream assertion can actually fail, I'll change the expected text in the generated feature, rerun, then restore it.

The same idea closed two old bug reports. #598 and #321 were each given a new local test and a run through the real pipeline. Neither failed, and both were closed as not reproducible with the evidence in a comment.

---

# What the tests caught before anything was pushed

1. Adding one keyword to the Cucumber grammar shifted a generated token number and broke tag parsing in a hand-written lexer. 33 of 104 tests failed a minute after the change.
2. A fix for an escaped `@` in the wrong place broke 8 tests that read generated files. The fix was moved to the converter.
3. A change that preserved paragraph breaks made 86 of 105 Darmok tests fail, because the test fixtures wrote files without a final newline.
4. Tables built in code had no separator row, which the new grammar requires. 8 tests failed and one factory method was fixed.
5. After the swap, 117 of 186 grammar tests failed because table cells in the specs still named `.asciidoc` files.
6. 13 service integration tests failed because their generated tests had been produced from specs with the wrong brace mapping.

None of these reached CI.

---

# What the tests did not catch

1. **The editor.** The VS Code extension has no automated tests. Its three problems (startup timeout, no validation, wrong content assist) were found by Farhan using it.
2. **A general rule tested only in its simple case.** The `{ }` mapping regression passed every test, because the tests only had cells that were nothing but a parameter and the real specs also used braces inside longer text. The round trip could not see it either, because the text came back unchanged. It was released, and a person reading generated output found it the next evening.
3. **The state of the environments.** A dev cluster with an old chart, a namespace scaled to zero by a previous build, a pod that kept running old code under the same image tag. Tests fail slowly in these cases, by timing out.
4. **Interference between CI runs.** Two repositories pushed together share one int environment, and their integration tests disturbed each other.

Items 2 to 4 account for about two fifths of the time recorded in [waste and rework](waste-and-rework). Most of the rest is the evening described in the next section.

---

# The lesson of Saturday evening

The slowest loop was used for a problem that belonged to the fastest one.

Between 20:46 and 22:45 on Saturday the agent fixed parsing defects one at a time and checked each fix with a full round trip on the dev cluster. Each check needed a build, an image, a deploy and four conversions of 240 files, 20 to 26 minutes in all. One of the four checks tested nothing because the pod had not restarted.

After Farhan's intervention the agent wrote 18 lexer tests that ran in 21 seconds, saw 8 of them fail, rewrote the four lexers to read one line at a time, and saw all 142 tests pass in each grammar within 20 minutes. It then compared the tokens of the runtime lexer and the content-assist lexer on all 253 Markdown files with a throwaway program, and only after that ran the round trip on the cluster once.

The rule that came out of it is in [the recipe](recipe): find the smallest test that can show the defect, and use the big loop only to confirm.
