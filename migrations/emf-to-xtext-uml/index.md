---
title: EMF UML to Markdown UML Migration
---

Between 13 and 17 December 2026 the two models in the middle of the sheep-dog tools were moved from EMF UML, which stores a model as XMI, to Markdown files with a grammar of their own.
The State Machine is the graph model: a tree of every path through a set of specs, edited in a graph viewer in VS Code. The Interaction model is what every spec file is converted to before the Cucumber tests are generated from it.

The work covered an old defect in the way a step is stored, a file format designed on samples of the real models, a new Xtext grammar project, a second implementation of both models built beside the first one with 67 twin specs, new REST endpoints and Maven goals, a switched model file, scripts, skills, plugins and graph viewer, four releases to the QA environment, and at the end the deletion of everything that used the Eclipse UML library.

An AI agent (Claude Code) did the work. Farhan decided what to do, designed the format with the agent on samples, reviewed the results and typed 117 prompts.

This is the third report of its kind. The first one, on the [Markdown migration][0], ended with a [recipe][00] of 29 steps that was written for this migration. The [GraphML migration][g] came in between, and its report [reviewed the recipe][r2] and proposed sixteen changes to it. This report [reviews the recipe again][8]: step by step, with the recipe's forecast of this migration beside what happened, and with a scorecard that has all three migrations side by side.

The report was written by Claude at Farhan's request on 17 December, the day of the last release. The sources are the session transcripts, the git history of the seven repositories and the GitHub issues. [How the numbers were collected][9] explains each number and says which are approximate. It also says what is new about this report: the session that wrote it had planned the migration.

| Measure | Value |
|---|---|
| Calendar time | 5 days, Sunday 13 December 17:32 to Thursday 17 December 10:47. The format was designed, green was built for both models and blue was deleted in the last 38 hours |
| Session time | 20.4 hours in 9 sittings. The agent was running tools for 11.8 of them |
| Human input | 117 prompts, 3,569 words, one answer to a multiple-choice question and two comments on GitHub. No Java, TypeScript, grammar or build code written by hand |
| Agent activity | 2,515 tool calls, 54 commits across 7 repositories |
| Size of the change | 76,088 lines added and 47,421 removed in 1,586 files, counted as whole files. 40,341 of the added lines are green files that are copies of blue files, and blue was deleted. Another 17,145 are a generated parser. With copies paired it is 41,734 added and 13,067 removed. The code base went from about 247,000 lines to 276,000 |
| Feedback | 61 local test runs with a median of 24 seconds, 60 CI runs, 4 release cycles deployed to QA |
| Issues | 7 closed as done, 2 closed as not planned, 7 opened. The umbrella issue stays open for the work that follows |
| Waste | About 2.6 of the 20.4 session hours went into waiting, retries and rework. The largest episode was a conversation about an issue that had no work in it |
| The recipe | 20 of the 29 steps followed, 7 partly, none left out, and 2 did not apply |

1. [The week in numbers][1]: The short version, organised around the same five things as the first two reports: how little the human had to do, how smoothly it went, how much was written, how much was wasted and how long it took.
2. [Timeline][2]: What happened on each day and for each issue, with times.
3. [What the human did][3]: The prompts, the two designs, the decisions, the course corrections, and what Farhan did not have to do.
4. [How the tests carried the migration][4]: A baseline before anything changed, real files through the grammar before the code, twin specs, red before green, and old and new compared in one process.
5. [Environments, CI and releases][5]: Six releases, four of them to QA, 60 CI runs of which one was red, and thirteen suggestions that were not written down.
6. [Lines of specs and code][6]: What was written, copied, generated and deleted, by kind of file, by repository and by day.
7. [Waste and rework][7]: Every episode of trial and error that the transcripts show, what it cost and what stopped it.
8. [The recipe, reviewed][8]: Each of the 29 steps marked with one line of evidence, the recipe's forecast beside the week, what became of the sixteen proposals of the second review, the scorecard with three migrations side by side, and eighteen proposed changes.
9. [How the numbers were collected][9]: Sources, method, caveats, and what is different from the second report.

[0]: ../adoc-to-md-markup/index
[00]: ../adoc-to-md-markup/recipe
[g]: ../graphml-to-uml-model/index
[r2]: ../graphml-to-uml-model/recipe-review
[1]: at-a-glance
[2]: timeline
[3]: human-input
[4]: test-feedback
[5]: environments-and-releases
[6]: lines-written
[7]: waste-and-rework
[8]: recipe-review
[9]: method
