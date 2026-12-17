---
title: EMF UML to Markdown UML Migration - What the Human Did
---

* TOC
{:toc}

---

# The numbers

Nearly everything Farhan contributed went through a prompt. This time the transcripts are not a complete record of the human side: Farhan also wrote two comments on the umbrella issue on GitHub, 75 words in all, and tested the graph viewer by hand on two days. Prompts are quoted on this page exactly as typed, typos included. Where a prompt contained a file path or a link, it is replaced by "…".

| Measure | Value |
|---|---|
| Sessions | 4. Two of them ran side by side for half an hour on Monday |
| Prompts | 117, of which 4 were typed while the agent was working |
| Words | 3,569 |
| Median prompt | 21 words (114 characters) |
| Longest prompt | 187 words, of which 154 are a pasted excerpt. The longest that was typed in full has 127 |
| Multiple-choice dialogs answered | 1, with 1 question, answered in 71 words of free text |
| Interruptions of the agent | 1 |
| Estimated time at the keyboard | 5.5 to 9 hours over five days |

| Prompt length | Prompts | Share of all words typed |
|---|---|---|
| 1 to 3 words | 3 | under 1% |
| 4 to 10 words | 39 | 8% |
| 11 to 25 words | 26 | 13% |
| 26 to 50 words | 28 | 28% |
| 51 to 100 words | 15 | 29% |
| More than 100 words | 6 | 21% |

Six in ten prompts were 25 words or shorter. Half of all the words went into the 21 prompts longer than 50 words, and 13 of those are about two designs: how a step is stored in the State Machine, and what the new file format looks like. Three of them carry an excerpt of the sample that was under review, 302 words in all, and those words are counted as typed.

The median prompt was 11 words in the second migration and 15 in the first. It is 21 here because there were fewer prompts of the shortest kind, not because the long ones were longer.

| Piece of work | Prompts | Words | Agent tool calls |
|---|---|---|---|
| The plan and the issues, #639 (Sun, and one review on Wed) | 9 | 436 | 114 |
| The baseline (Mon) | 3 | 40 | 71 |
| One state per step, #607 (Mon) | 41 | 1,034 | 507 |
| The seam, #640 (Tue) | 6 | 302 | 24 |
| The grammar, #641 (Tue, Wed) | 28 | 1,345 | 265 |
| Green for the State Machine, #480 (Wed) | 9 | 143 | 357 |
| Green for the Interaction, #633 (Wed) | 6 | 124 | 483 |
| Cutover and deletion, State Machine, #642 (Wed) | 9 | 89 | 242 |
| Cutover and deletion, Interaction, #643 (Thu) | 6 | 56 | 452 |

Two thirds of the words went into two designs. #607 and #641 took 2,379 of the 3,569 words and 31% of the tool calls. Building green for both models took 267 words. Switching to it and deleting blue from seven repositories, twice, took 145. Those four issues together are 12% of the words and 61% of the tool calls.

---

# What the prompts were for

## Pointing at the next piece of work

1. "read #639 and start with the baseline"
2. "start on the specs for #607"
3. "while that runs, let's prep for 633, read it, it should be same approach as what was done for 480"
4. "let's work on gh 643"

## Saying yes

32 prompts begin with an approval. The agent proposed the next step and Farhan released it.

1. "yes, post it and tick the box"
2. "yes, make the heading levels strict and amend"
3. "yes, push phase A in build order"
4. "yes, close 643 and tick it in 639"

## Queuing the steps after the next one

On Monday Farhan released the steps of #607 one at a time, in six prompts that begin with "start on". From Wednesday on, one prompt covered everything up to the next decision.

1. "push and migrate at the end / also update the issue with the progress"
2. "yes, update the issues and then push core / then continue with the other issue tasks and finally run the release for core only"
3. "ok, if the tests pass keep going, don't commit any process review changes, just list your suggestions in the end"
4. "if CI passes keep going, then release to qa"

The longest of them, on Wednesday at 19:14, covered 89 minutes of work and gives its own reason:

> start step 9, copy the UML classes
> After that keep going, I think with the step 8 work done, it's unlikely we'll run into failing tests that need a decision from me
> if you agree, then keep making the changes, commit, test against dev, push in sequence waiting for CI, then release to qa

Step 8 is the recipe's step for reviewing samples of the new format before any code. Farhan had just seen 672 real files pass through the grammar.

## Asking where things stand

42 prompts contain a question. Only four prompts were typed while the agent was working, against 15 last time, and only one of them asked about progress.

1. "how's the CI coming long?"
2. "looks like you're doing CI, so I assume stuff has gone well?"
3. "what's your list of tasks for 642 and which one are you working on?"
4. "what's left after the post qa deploy checks?"

## Stating the goal

The migration started with a goal and a doubt about one old defect:

> Let's prepare for the last part of the uml migration, the replacement of emf with a custom xtext uml md grammar
>
> First let's go over what's left in the milestone, I want to remove things not needed
> Start with this …
> Is this still an issue or has it been fixed?

Five hours later came the order of the work and the two pages to plan it from:

> FIrst we should do 480 to pilot what a uml markdown implementation will look like.
> Next comes 633 to replace emf uml with the xtext grammar and we'll expand the grammar here
> Then comes 472; have one src-gen dir for me files
> And 478; md files are a src-gen generated output, no longer the input.
>
> I need you to analyse the following
> 1. look at the recipes and think about how we'll approach this, should we break down the work into more issues?

The two paths that follow in the prompt are the recipe and the review.

## Stating a design

This kind of prompt was new. Twice Farhan wrote down a design, and the agent turned it into a plan or a sample.

On Monday at 10:13, for #607:

> I'm thinking we need to have a vertex represent a single step with a table of values
> When the walk is generated, it can still account for the number of cells in the table
> What all would we have to change?

On Tuesday at 20:46, for the file format:

```
The general idea is that an md file can have several top level elements
which is like saying one md file can have several TestSuite
But just as you have TestSuite/TestSetup|TestCase/TestStep(GIven/WHen/Then)/Table
You can have StateMachine/Vertices|Edges(for a subgraph)/Vertex/Edge/Table which has attributes
For PST it's Class/Interaction/Messages/Table for annotations
What I described above is a rough sketch
Read the uml code in pit and pst and show me a sample file for each, pit and pst.
It can be a rough draft, I'll then edit it
```

And at 22:02, after an hour of samples, the rule that the grammar's annotations follow:

> I want the parser to be consistent when parsing annotations

The prompt goes on to list the four forms an annotation had in the samples and to ask for two: a table with a key and a value column, or one section per entry with a text block when a value has several lines.

## Pointing at the recipe

Five prompts named the recipe.

1. Sunday 22:51: "look at the recipes and think about how we'll approach this, should we break down the work into more issues?"
2. Sunday 23:15: "categorise them by the 4 phases in the recipe"
3. Sunday 23:29: "We should stick with the recipe and follow the phases"
4. Tuesday 19:57: "have an agent read … to see how a similar cutover was done before"
5. Wednesday 16:21: "list the tasks, remember to compare it to the adoc to md migration if the recipe doens't fill in the blanks"

Two more pointed at the first migration without naming the recipe.

1. Sunday 23:36: "yeah, this will be almost like the adoc/md migration, we define a grammar, then apply it and then remove the old adoc usage"
2. Tuesday 20:31: "with the adoc to md migration, we would have been in a simialar situation / I think we just cloned all the specs and had the new goals use the new file names"

The agent named the recipe in 27 of its own messages, 14 of them with a step number. Last time Farhan had to send it there.

---

# The decisions only Farhan could make

These are the points where the agent asked or guessed and Farhan's answer shaped the result. None of them needed code.

| When | Decision | In Farhan's words |
|---|---|---|
| Sun 23:15 | Which old issues belong to this migration | "2.5 let's address 607 only" |
| Sun 23:29 | The order of work | "We should stick with the recipe and follow the phases" |
| Mon 10:13 | How a step with a table is stored | "I'm thinking we need to have a vertex represent a single step with a table of values" |
| Mon 10:41 | How a step with a text block is stored | "treat the docstring like the way the pst treats it" |
| Mon 11:17 | The editor looks the same as before, whatever the model stores | "I want to keep the editor the same" |
| Mon 15:16 | The ids of the nodes in the editor | "I'd like for it to be the backend trie ID + the table column id and a way to distinguish them." |
| Mon 15:39 | When a new parameter starts a new row | "new parameter will always be add column but if the column is a duplicate name already specified, then that means it's a new row" |
| Tue 20:31 | Green gets its own specs, and blue is not touched | "I think we just cloned all the specs and had the new goals use the new file names" |
| Tue 20:34 | No deliberate breaks for the twins | "if we generate the test automation and they pass, that's suspicious, so new need for mutation for the new clone" |
| Tue 21:06 | The vocabulary of the file format | "we are trying to make a short hand for the EMF UML which means no alternate names but we can drop things like Region" |
| Tue 22:02 | One rule for every annotation | "I want the parser to be consistent when parsing annotations" |
| Tue 22:38 | The names of the file ending, the project and the grammar | ".uml.md is fine." |
| Tue 23:09 | The grammar covers both models from the start | "THe issue's original scope was to just do the state machine but we've also done the interaction so let's do both" |
| Wed 08:44 | A heading at the wrong level is an error | "yes, make the heading levels strict and amend" |
| Wed 16:28 | How the model is split into files | "one file per tag, same as pit-emf" |
| Wed 17:36 | Every text block of a step is written as a text block | "not just one line, but all docstrings, make that change" |
| Wed 22:51 | What happens to the agent's process suggestions | "don't commit any process review changes, just list your suggestions in the end" |
| Thu 09:00 | No hand test for the second cutover | "I didn't test but if you ran the scripts and there's no diff it's fine" |

The agent asked one multiple-choice question in the whole migration, on Monday at 18:56, about what four buttons of the viewer should do once a second set of them existed. It offered three options. Farhan took none of them and described a fourth:

> step parameter only clones the column effectively forcing a new row. clone with dependents clones the column and all others after it. delete removes that column, delete with dependents removes that column and all others after it. Basically the scope of parameter is now just the table.

---

# The course corrections

About eight times Farhan changed what the agent was doing. The count leaves out Tuesday's review of the samples, where each of 22 prompts changed a draft that was written to be changed.

| When | Prompt | Effect |
|---|---|---|
| Sun 23:29 | "I don't understand what you mean by the for column driving the order of work." | A column of the agent's table that suggested its own order of work was dropped |
| Mon 12:27 | "the svc won't be doing the field expansion/contraction so there's no need for those tests" | A spec that the agent had proposed for the editor's requests was not written. The change went in without one, and the viewer does the splitting |
| Mon 15:02 | "when you say vertex, I'm not sure if you're talking about the backend step vertex or frontend parameter vertex" | The explanation was given again with two words for the two things |
| Tue 20:31 | "I think we just cloned all the specs and had the new goals use the new file names" | Two blockers the agent had found for #640 no longer applied. The issue was closed without a commit |
| Wed 08:28 | "why did you not add the heading levels, is that consistent with sheepmark or were you trying to reduce duplication or was it making the parser more complex?" | The grammar got one rule per heading level |
| Wed 17:36 | "not just one line, but all docstrings, make that change" | The agent had said the one-line case needed a grammar change or a hack. It found a third way |
| Wed 18:12 | "I'd check every 60 s to see if it's stuck" | The agent had said it would speak up if a ten-minute build passed twenty. From then on every background job was watched once a minute |
| Wed 22:51 | "don't commit any process review changes, just list your suggestions in the end" | Thirteen suggestions were listed in the conversation and none was written into the documentation |

Three of the agent's replies are worth recording. On Tuesday at 20:33, after Farhan had pointed to the first migration:

> You're right, and issue 635 already decided this: "green only adds new goals, endpoints and specs".

Issue 635 is from the second migration. The agent had read #640 as written and had not connected it to a decision made five days earlier.

On Wednesday at 17:56, after writing every docstring as a text block:

> I was wrong earlier that this needed a grammar change or a hack.

On Thursday at 09:00, when Farhan had waived the hand test on the condition that the scripts had run without a diff:

> One correction: I didn't run the scripts themselves. I ran the mvn commands they contain, from a runner of my own.

It then ran one of the scripts before pushing.

One correction went the other way. On Tuesday at 21:10 Farhan asked for a heading to be removed from the sample, and at 21:18, after the agent had explained what the heading was for, asked for it back: "so pls put back the ### Ennotation section".

---

# What Farhan did by hand

1. Read the issues that the agent wrote on Sunday night, and the tables it wrote before them.
2. Reviewed samples of both models in the new format for two hours on Tuesday, before any grammar existed.
3. Tested the graph viewer in VS Code four times on Monday and once on Wednesday, and edited the model in it.
4. Staged and discarded the changes of those tests in git.
5. Pointed the viewer at the dev environment on Monday, as the agent had said would be needed, and restarted VS Code on Wednesday to load the new viewer.
6. Wrote two comments on the umbrella issue on GitHub while the agent was working.

---

# What Farhan did not have to do

1. Write or edit Java, TypeScript, Xtext, YAML, Maven or shell. Every code change was made by the agent, including the grammar and its lexer.
2. Convert the model file. It was converted twice, to the new shape on Monday and to Markdown on Wednesday, and both times the spec files generated from it were compared.
3. Run builds or tests. The agent ran 61 local Maven test runs and 20 compile checks.
4. Deploy or release. The agent started 22 release workflow runs in dependency order and deployed to QA four times.
5. Write commit messages, issue comments or closing summaries.
6. Push repositories or re-run CI jobs. The one CI run that failed was diagnosed and fixed by the agent without a prompt.
7. Send the agent to the recipe. The issues carried the step numbers.

The caveat of the second report still holds. The agent did not have to be told the build order or the commit rules, which are written down. It did have to work out the release procedure again, which is not. On Monday it read the workflows to see how a release is started, on Wednesday it read the deploy script, and on Thursday it searched its own transcript three times for the commands of the day before.

---

# What this says about the human's role

1. **The human designed and the agent built.** Two thirds of the words were typed for two designs. In both cases Farhan wrote the idea in about a hundred words and then corrected drafts.
2. **Review moved further ahead of the code.** The file format was agreed on samples rendered from the real models before the grammar existed, and a whole model of 3,753 lines was readable on Tuesday night. Nobody reviewed the Java or the grammar file.
3. **The human was present less once the design was done.** Both greens and both cutovers, from Wednesday afternoon to Thursday morning, took 30 prompts of 412 words. The estimate of time at the keyboard, 5.5 to 9 hours for 20.4 hours of sessions, is about what it was last time, because Monday and Tuesday were conversations.
4. **The human was still the check on what the tests could not see.** How the viewer's buttons should behave, a grammar that accepted headings at any level, five lines of spaces, and a build that would have been left alone for twenty minutes.
5. **The human again chose what the first migration had done.** Twins instead of changes to blue's specs, no deliberate breaks where red before green already shows that a test can fail, and no hand test where a script had shown no diff.

[Waste and rework](waste-and-rework) covers the episodes behind the course corrections, and [the recipe, reviewed](recipe-review) says what they mean for the recipe.
