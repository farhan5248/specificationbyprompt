---
title: Migrations
---

Each report here records one migration of the sheep-dog tools. An AI agent (Claude Code) did the work, Farhan decided what to do and reviewed the results, and the tests told the agent whether each step had worked.

The reports were written by Claude at Farhan's request, each one straight after its migration, from the session transcripts, the git history of the seven repositories and the GitHub issues. The second and third reports repeat the measurements of the first, so that the three can be compared.

1. [Markdown Migration][1]: 2 to 7 December 2026. The specification language of every sheep-dog project was changed from AsciiDoc to Markdown. The report includes a [recipe][3] of 29 steps for the next migration.
2. [GraphML to UML Migration][2]: 8 to 12 December 2026. The graph model was moved from a graphml file to a UML State Machine. The migration was run from that recipe, and the report [reviews the recipe][4] step by step and has a [scorecard][5] with both migrations side by side.
3. [EMF UML to Markdown UML Migration][6]: 13 to 17 December 2026. The two models in the middle of the pipeline were moved from EMF UML to Markdown files with a grammar of their own. This is the migration the recipe was written for. The report [reviews the recipe again][7], says what became of the changes that the second report proposed, and has a [scorecard][8] with all three migrations side by side.

[1]: adoc-to-md-markup/index
[2]: graphml-to-uml-model/index
[3]: adoc-to-md-markup/recipe
[4]: graphml-to-uml-model/recipe-review
[5]: graphml-to-uml-model/recipe-review#the-scorecard
[6]: emf-to-xtext-uml/index
[7]: emf-to-xtext-uml/recipe-review
[8]: emf-to-xtext-uml/recipe-review#the-scorecard
