---
title: Markdown Migration
---

Between 2 and 7 December 2026 the specification language of every sheep-dog project was changed from AsciiDoc to Markdown.
The work covered a new Xtext grammar, new converters, new REST endpoints and Maven goals, a switched VS Code extension, 240 converted spec files, regenerated tests in eleven projects, seven releases to the QA environment, and at the end the deletion of everything AsciiDoc.

An AI agent (Claude Code) did the work. Farhan decided what to do, reviewed the results and typed 366 short prompts.
The existing tests told the agent whether each step had worked, and most of them ran locally in under a minute.

This report records what that week looked like, so that the next migration can be compared against it.
It was written by Claude, the agent that did the work, at Farhan's request. The sources are the session transcripts, the git history of the seven repositories and the GitHub issues. [How the numbers were collected][9] explains each one and says which are approximate.

| Measure | Value |
|---|---|
| Calendar time | 6 days, Wednesday 2 December 16:09 to Monday 7 December 23:21. Three days of preparation, then three days of migration |
| Session time | 38 hours between the first and last prompt of each day. The agent was running tools for 16.3 of them |
| Human input | 366 prompts, 9,412 words. No Java, grammar or build code written by hand |
| Agent activity | 2,800 tool calls, 137 commits across 7 repositories |
| Size of the change | 100,305 lines added and 103,150 removed in 2,231 files, in a code base of about 270,000 lines |
| Feedback | 236 local test runs with a median of 29 seconds, 101 CI runs, 7 release cycles deployed to QA |
| Issues | 21 closed in the Markdown Migration milestone, nine of them opened during the week. One more was opened and is still open |
| Waste | About 8 of the 38 session hours went into waiting, retries and rework, half of it on one evening |

1. [The week in numbers][1]: The short version, organised around the five things Farhan wanted recorded: how little the human had to do, how smoothly it went, how much was written, how much was wasted and how long it took.
2. [Timeline][2]: What happened on each day and for each issue, with times.
3. [What the human did][3]: The prompts, the decisions, the course corrections, and what Farhan did not have to do.
4. [How the tests carried the migration][4]: The feedback loops that were used, from 21-second lexer tests to a full round trip of every spec, and the one area that had no tests.
5. [Environments, CI and releases][5]: How changes moved through the dev, int and qa environments, and every CI run that was not green on the first attempt.
6. [Lines of specs and code][6]: What was written, converted, generated and deleted, by kind of file, by repository and by day.
7. [Waste and rework][7]: Every episode of trial and error that the transcripts show, what it cost and what stopped it.
8. [The recipe][8]: How to do this again, written for the next migration (a Markdown-based Xtext grammar for the UML model, replacing the EMF UML libraries), with a scorecard to review that migration against.
9. [How the numbers were collected][9]: Sources, method and caveats.

[1]: at-a-glance
[2]: timeline
[3]: human-input
[4]: test-feedback
[5]: environments-and-releases
[6]: lines-written
[7]: waste-and-rework
[8]: recipe
[9]: method
