---
title: Migrations
---

Each report here records one migration of the sheep-dog tools. An AI agent (Claude Code) did the work, Farhan decided what to do and reviewed the results, and the tests told the agent whether each step had worked.

The reports were written by Claude at Farhan's request, each one straight after its migration, from the session transcripts, the git history of the seven repositories and the GitHub issues. The second report repeats the measurements of the first, so that the two can be compared.

1. [Markdown Migration][1]: 2 to 7 December 2026. The specification language of every sheep-dog project was changed from AsciiDoc to Markdown. The report includes a [recipe][3] of 29 steps for the next migration.
2. [GraphML to UML Migration][2]: 8 to 12 December 2026. The graph model was moved from a graphml file to a UML State Machine. The migration was run from that recipe, and the report [reviews the recipe][4] step by step and has a [scorecard][5] with both migrations side by side.

[1]: adoc-to-md-markup/index
[2]: graphml-to-uml-model/index
[3]: adoc-to-md-markup/recipe
[4]: graphml-to-uml-model/recipe-review
[5]: graphml-to-uml-model/recipe-review#the-scorecard
