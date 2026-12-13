---
title: GraphML to UML Migration - What the Human Did
---

* TOC
{:toc}

---

# The numbers

Everything Farhan contributed went through a prompt or through an answer to a question from the agent, so the transcripts are a complete record of the human side of the work. Prompts are quoted on this page exactly as typed, typos included. Where a prompt contained a file path, the path is replaced by "…".

| Measure | Value |
|---|---|
| Sessions | 4, used one after the other |
| Prompts | 131, of which 15 were typed while the agent was working |
| Words | 3,346 |
| Median prompt | 11 words (55 characters) |
| Longest prompt | 156 words |
| Multiple-choice dialogs answered | 3, with 6 questions |
| Interruptions of the agent | 4 |
| Estimated time at the keyboard | 5 to 7.5 hours over five days |

| Prompt length | Prompts | Share of all words typed |
|---|---|---|
| 1 to 3 words | 7 | 1% |
| 4 to 10 words | 55 | 12% |
| 11 to 25 words | 30 | 15% |
| 26 to 50 words | 20 | 22% |
| 51 to 100 words | 15 | 35% |
| More than 100 words | 4 | 15% |

Seven in ten prompts were 25 words or shorter. Half of all the words went into the 19 prompts longer than 50 words, and most of those are about what an issue should contain.

| Piece of work | Prompts | Words | Agent tool calls |
|---|---|---|---|
| The umbrella issue and the backlog, #484 (Tue, and three later check-ins) | 33 | 1,276 | 70 |
| One graphml model instead of two, #634 (Wed, Thu) | 36 | 555 | 707 |
| Renames and test inputs as tables, #635 (Thu, Fri) | 21 | 752 | 348 |
| Cleaning up the seam, #636 (Fri) | 10 | 353 | 244 |
| Building green, #638 (Fri, Sat) | 17 | 272 | 503 |
| Cutover and deletion, #637 (Sat) | 14 | 138 | 397 |

The words went into deciding what to do, not into doing it. 38% of them were typed about the issues themselves, and they caused 3% of the tool calls. Building the new implementation took 272 words. Switching to it and deleting the old one from seven repositories took 138.

---

# What the prompts were for

## Pointing at the next piece of work

1. "Read gh 634 and tell me what analysis you'll start with."
2. "Read #635 and tell me what it's about"
3. "yes, then let's start 638"
4. "let's start 637"

## Saying yes

40 prompts begin with an approval. The agent proposed the next step and Farhan released it.

1. "yes, push in build order"
2. "yes, restart it using the procedure"
3. "yes, publish the renamed chart first"
4. "yes to all three, delete the master and push"

## Queuing the steps after the next one

This kind of prompt was rare in the first migration and common in this one. It names two or three steps at once, so that the agent does not stop between them.

1. "once that's done, start phase B"
2. "keep going until you need a decision from me"
3. "yes, keep going, after CI, run the release, then deploy to qa and run skill to update to latest plugin versions"
4. "ok, then renumber it now, then push and release the plugin, then continue onto phase B"

## Asking where things stand

32 prompts contain a question. Fifteen prompts were typed while the agent was still working. They asked about progress or added an instruction without stopping it.

1. "what's left for this issue?"
2. "How's it going? what's left for the issue?"
3. "what are you working on and what's still left?"
4. "what's the status?"

## Stating the goal

The migration started with a goal and a way of finding the work:

> Let's work on the graphml migration
> The overall GH milestone is a Markdown migration
> The first one was asciidoctor to markdown
> Next is going to be graphml to uml and uml to markdown
> we need to review all open graphml issues in GH, whether they're in the milestone or not
> Then we'll identify the critical ones that need to be done for the markdown migration
> then we'll create an umbrella issue unless there's already one
> I can then review that issue in detail

Nine minutes later came the shape of it, and the recipe:

> Also read …
> We're going to try and follow that blue/green approach, I see 4 chunks of work
> 1. prep work, like consolidating graphml to one model
> 2. updating the existing blue code to support a green version, the uml fsm version.
> 3. build the fsm version, the green version
> 4. cutover and decomission the grpahml stuff

## Stating the order of work

As in the first migration, Farhan described the test-first sequence and the agent followed it. On Friday at 21:26, for the new implementation:

> for the testing, you'd duplicate the graphml one with the new goal names, forward engineer, verify it fails first for compile and then for incomplete implementation, then you add the main code

And a minute later, in two prompts:

> Start with the spec changes, then the core, then the svc

> finally cli

## Pointing at the recipe

Five prompts sent the agent to the recipe or to the first report. The first is quoted above. These are the other four.

1. Tuesday 22:58: "no, now read the recipe … and tell me what you think needs to be updated in the four new issues you created"
2. Wednesday 18:34: "if it helps, read the recipe here to get some context …"
3. Thursday 23:13: "perhaps you should get an agent to read this to get a summary of how we did it for asciidoctor to markdown …"
4. Saturday 15:31: "The recipe is here … / Do your analysis first, if it looks good we'll execute"

Two more asked where something had come from.

1. Friday 00:03: "I don't get the point of the breaking? where was this done with the adoc to md conversion?"
2. Friday 18:13: "why are we looking at code that bypasses the GraphMl\* seam? from where in the report/recipe did that come?"

---

# The decisions only Farhan could make

These are the points where the agent asked or guessed and Farhan's answer shaped the result. None of them needed code. Three were given as answers to a multiple-choice question, and in two of those Farhan picked the option the agent had not recommended.

| When | Decision | In Farhan's words |
|---|---|---|
| Tue 22:05 | What the migration must not change | "For this umbrella issue, our focus is to keep same behaviour, just with a different file type or few steps" |
| Wed 23:01 | How to settle the one difference the baseline found | "yes go with option 1" |
| Wed 23:21 | Do not fix a defect in code that is about to be deleted | "given we'll be dropping the graphml format, I don't think this is worth it" |
| Wed 23:37 | Which of the two models survives | "keep orig, drop gen, post the comparison" |
| Wed 23:47 | A service and a library go as well | "remove mbt-svc and sheep-dog-mbt in 634 after the gen drop" |
| Thu 23:36 | How Maven goals are named from now until the end of the next migration | "I think we should name it to markdown-to-pit-emf and later we'll make markdown-to-pit-xtx" |
| Thu 23:58 | The new names of two services, and where green lives | "they both can't be uml api. I'd name one pit-api and one pst-api" |
| Fri 18:24 | What is not carried forward | "we'll remove state and reversed, they don't exist for the existing uml round-trip engineering process so this one shouldn't need it either" |
| Fri 19:40 | The model does not store how it is drawn | "uml models shouldn't store presentation info so delete it" |
| Fri 20:17 | No new abstraction between blue and green | "yes, skip the refactor and push core" |
| Fri 21:53 | Build the half that the pipeline needs first | Chose "Pipeline first", the recommended option |
| Fri 22:08 | Green is a full copy of blue, not a layer on top of it | Chose "Full copy". The agent had recommended a smaller converter that kept the blue classes |
| Fri 23:34 | Blue's old defects stay | Chose "Leave blue, document". The agent had recommended fixing them with tests |
| Fri 23:52 | Which of green's two differences from blue is a defect | "the trim is fine / for a, fix hte bug so that the wrong suite isn't reported" |
| Sat 15:31 | One issue for the whole cutover | "DOn't file additional issues, I think ths one is good enough" |

The naming pattern from Thursday night, as Farhan typed it:

```
(language|framework)-to-(pit|pst)-(language|framework)
```

PIT is the graph model and PST is the model that the tests are generated from. The new goals of this week are `markdown-to-pit-emf` and `pit-emf-to-markdown`.

---

# The course corrections

About ten times Farhan changed what the agent was doing.

| When | Prompt | Effect |
|---|---|---|
| Tue 22:58 | "no, now read the recipe … and tell me what you think needs to be updated in the four new issues you created" | The four issues had been written from the plan alone. Each one got the recipe's steps for its phase |
| Wed 23:21 | "I don't remember running into this issue when I last ran these transforms" | A fix for an old defect was dropped eight minutes after it was started |
| Thu 00:06 | "the run shouldn't take 10 minutes, I don't remember any run taking that long so I'd check every minute to see if it's done" | The agent stopped the run five minutes later. From then on it checked every background job once a minute |
| Thu 23:13 | "OK, I think either the recipe captured it incorrectly or the issue was created incorrectly. / We're doing the same thing as the asciidoctor to markdown. / So we can't expect to replace graphml everywhere." | A plan to reword every spec was dropped |
| Thu 23:45 | "We don't need to rename the existing graphml goals just as we didn't have to rename the asciidoctor ones / we can just create the new ones" | A proposal to rename the old goals was dropped |
| Thu 23:58 | "Nothing that you've listed indicates that we have anything to do for this issue with the one exception being the service name itself" | A list of seven differences became one rename |
| Fri 18:13 | "why are we looking at code that bypasses the GraphMl\* seam? from where in the report/recipe did that come?" | The agent found that the idea was its own. Farhan then defined what each of the four steps is for |
| Fri 19:26 | "read 484 to understand the scope of 635 / then tell me if you think this sample work belongs here" | The samples moved to the issue for building green |
| Fri 23:37 | "The next step is to decomission so there's no value in adding blue tests" | New tests were written for green only |
| Sat 15:31 | "DOn't file additional issues, I think ths one is good enough" | The agent had been about to file one issue per consumer, as the issue and the recipe said |

Two of the agent's replies are worth recording. On Friday at 18:13, about the plan for the third preparation step:

> The recipe doesn't say it. I extrapolated it.

The part of the recipe it had read as a plan for this week describes the next migration, of a different model.

On Friday at 00:03, asked where the first migration had broken the old code on purpose:

> It comes from recipe step 7, "Prove the tests can fail: break the old implementation on purpose and see red". In the adoc→md migration it was barely done.

Farhan kept the step: "keep it, that's basically TDD RGR which we always do".

One question from Farhan was not a correction and still changed the plan. On Saturday at 00:21 Farhan asked for the issue for green to be closed and released, and a minute later asked: "what did you mean by editor-API twins?" The agent's status report had listed them as still to do. They were the six specs for the endpoints that the graph viewer uses, left for a second pass by Friday's decision to build the pipeline half first. The issue stayed open and they were built the next afternoon.

---

# What Farhan did by hand

1. Read the issues as the agent rewrote them, and moved one issue out of the milestone.
2. Read a table of twenty rows that maps graphml elements to UML elements, and decided for five of the rows what would be deleted.
3. Accepted the ids and the names that the agent proposed with five samples of the model in the new format, before any code was written for it.
4. Tested the graph viewer in VS Code on Thursday, Friday and Saturday. Friday's test found the only defect of the week that every automated test had missed.
5. Changed the viewer's setting so that it pointed at QA, and restarted VS Code twice by accident.

---

# What Farhan did not have to do

1. Write or edit Java, TypeScript, YAML, Maven or shell. Every code change was made by the agent.
2. Convert the model. The agent used the new converter on the real model file and compared the specs generated from it.
3. Run builds or tests. The agent ran 65 local Maven test runs and 19 compile checks.
4. Deploy, release, or restart the cluster. The agent started 27 release workflow runs in dependency order and deployed to QA six times. When the cluster on the server ran out of memory, it restarted it by the documented procedure after one "yes".
5. Write commit messages, issue comments or closing summaries.
6. Push repositories or re-run CI jobs. Last time Farhan did both. This time no CI run needed a second attempt.
7. Ask how long something was taking, with one exception on Wednesday night.

One thing on this list in the first report does not belong here without a caveat. The agent did not have to be told the build order or the commit rules, which are written down. It did have to work out the release procedure, which is not: before the first release it read the first report's page on releases, and before the fifth it searched its own transcript for the commands of the fourth.

---

# What this says about the human's role

1. **The human decided what each step meant.** The two longest conversations of the week were about the scope of an issue. The code inside each issue needed far fewer words than the issue did.
2. **The human was present less.** An estimated 5 to 7.5 hours at the keyboard for 20.5 hours of sessions, against 16 to 20 hours for 35 last time. Prompts that queued several steps made the difference, together with an agent that reported at a stated time instead of waiting.
3. **The human was still the check on what the tests could not see.** A red node in the viewer on Friday, a run that should not take ten minutes on Wednesday, a plan that did not match the first migration on Thursday.
4. **The human chose the simpler option when the agent recommended the more thorough one.** Copy instead of a converter on top of blue, document instead of fixing code that is about to be deleted, one issue instead of four. Each time the choice was the one the recipe makes.
5. **Review happened on readable artefacts.** Farhan reviewed issue texts, a mapping table, samples and lists of what would be switched and deleted. Nobody reviewed the Java.

[Waste and rework](waste-and-rework) covers the episodes behind the course corrections, and [the recipe, reviewed](recipe-review) says what they mean for the recipe.
