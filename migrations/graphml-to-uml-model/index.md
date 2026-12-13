---
title: GraphML to UML Migration
---

Between 8 and 12 December 2026 the graph model of the sheep-dog tools was moved from a graphml file to a UML State Machine.
The graph model is a tree of every path through a set of specs. It is edited in a graph viewer in VS Code, and the spec files of one project are generated from it.

The work covered merging two graphml models into one, removing a service and a library that only converted between the two, renaming two libraries and two services, a second implementation of the model built beside the first one with 22 twin specs, new REST endpoints and Maven goals, a switched model file, scripts, skills and graph viewer, six releases to the QA environment, and at the end the deletion of everything graphml.

An AI agent (Claude Code) did the work. Farhan decided what to do, reviewed the results and typed 131 short prompts.

This is the second report of its kind. The first one, on the [Markdown migration][0] of the week before, ended with a [recipe][00] of 29 steps for the next migration. This migration was run from that recipe, so this report has one page the first did not have: a [review of the recipe][8], step by step, with the differences between what the recipe says and what was done.

The report was written by Claude at Farhan's request on the evening of 12 December, straight after the last push. The sources are the session transcripts, the git history of the seven repositories and the GitHub issues. [How the numbers were collected][9] explains each number, says which are approximate, and corrects five numbers of the first report that were found to be wrong while repeating its method.

| Measure | Value |
|---|---|
| Calendar time | 5 days, Tuesday 8 December 21:19 to Saturday 12 December 20:17. The new implementation was built and the old one deleted in the last 23 hours |
| Session time | 20.5 hours in 13 sittings. The agent was running tools for 11.7 of them |
| Human input | 131 prompts, 3,346 words, and six answers to multiple-choice questions. No Java, TypeScript or build code written by hand |
| Agent activity | 2,269 tool calls, 68 commits across 7 repositories |
| Size of the change | 47,226 lines added and 70,561 removed in 1,495 files, counted as whole files. About 22,500 lines on each side are files that moved to a renamed project, nearly all of them unchanged. With moved and copied files paired it is 14,873 added and 38,208 removed. The code base went from about 271,000 lines to 247,000 |
| Feedback | 65 local test runs with a median of 27 seconds, 74 CI runs, 6 release cycles deployed to QA |
| Issues | 6 closed as done (the umbrella issue and its five steps), 1 closed as superseded, 6 opened |
| Waste | About 3.7 of the 20.5 session hours went into waiting, retries and rework. The two largest episodes were conversations about what an issue meant |
| The recipe | 20 of the 29 steps followed, 6 partly, 2 not, and 1 did not apply |

1. [The week in numbers][1]: The short version, organised around the same five things as the first report: how little the human had to do, how smoothly it went, how much was written, how much was wasted and how long it took.
2. [Timeline][2]: What happened on each day and for each issue, with times.
3. [What the human did][3]: The prompts, the decisions, the course corrections, and what Farhan did not have to do.
4. [How the tests carried the migration][4]: A baseline before anything changed, twin specs, red before green, and four throwaway programs that compared old and new in one process.
5. [Environments, CI and releases][5]: Six release cycles, 74 CI runs that were all green, and the one release that tripped over its own order.
6. [Lines of specs and code][6]: What was written, copied, generated and deleted, by kind of file, by repository and by day.
7. [Waste and rework][7]: Every episode of trial and error that the transcripts show, what it cost and what stopped it.
8. [The recipe, reviewed][8]: Each of the 29 steps marked as followed or not with one line of evidence, the scorecard with both migrations side by side, and the changes the recipe needs before the next migration.
9. [How the numbers were collected][9]: Sources, method, caveats, and the corrections to the first report.

[0]: ../adoc-to-md-markup/index
[00]: ../adoc-to-md-markup/recipe
[1]: at-a-glance
[2]: timeline
[3]: human-input
[4]: test-feedback
[5]: environments-and-releases
[6]: lines-written
[7]: waste-and-rework
[8]: recipe-review
[9]: method
