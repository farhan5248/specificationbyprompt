---
title: Markdown Migration - What the Human Did
---

* TOC
{:toc}

---

# The numbers

Everything Farhan contributed to the migration went through a prompt, so the transcripts are a complete record of the human side of the work. Prompts are quoted on this page exactly as typed, typos included.

| Measure | Value |
|---|---|
| Sessions | 14, with two to four in use on each day |
| Prompts | 366 |
| Words | 9,412 |
| Median prompt | 14 words (79 characters) |
| Longest prompt | 210 words |
| Interruptions of the agent | 19 |
| Estimated time at the keyboard | 16 to 20 hours over six days |

| Prompt length | Prompts | Share of all words typed |
|---|---|---|
| 1 to 3 words | 28 | 1% |
| 4 to 10 words | 119 | 9% |
| 11 to 25 words | 102 | 18% |
| 26 to 50 words | 68 | 26% |
| 51 to 100 words | 37 | 27% |
| More than 100 words | 12 | 20% |

Two thirds of the prompts were 25 words or shorter. Almost half of all the words went into the 49 prompts longer than 50 words, which is where the goals and the design decisions are.

| Piece of work | Prompts | Words |
|---|---|---|
| Reviving the workspace (Wed) | 28 | 451 |
| Web-page grammar and first release, #623 (Thu) | 47 | 1,541 |
| Milestone triage (Thu) | 21 | 493 |
| Cucumber grammar consistency, #98 (Thu) | 13 | 196 |
| State types and program output, #147, #294, #295 (Thu, Fri) | 37 | 1,095 |
| Line endings, #57 (Fri) | 7 | 133 |
| Old round-trip bugs, #598, #591, #321 (Fri) | 13 | 230 |
| Planning and closing the umbrella issue, #64 (Sat, Mon) | 13 | 861 |
| Grammar, converters, spec swap, graph library: #624, #482, #627, #626 (Sat, Sun) | 125 | 2,605 |
| Test inputs from tables, #44 (Sat) | 19 | 447 |
| VS Code extension, #625, #628, #629 (Sat, Sun) | 18 | 666 |
| Darmok on Markdown, #630 (Sun) | 5 | 189 |
| Decommission, #632 (Mon) | 14 | 401 |
| Overview pages, #631 (Mon) | 6 | 104 |

The decommission of AsciiDoc across seven repositories took 14 prompts and 401 words. Moving Darmok to the Markdown API took five prompts.

---

# What the prompts were for

## Pointing at the next piece of work

Most pieces of work started with one line that named an issue.

1. "let's work on gh 147"
2. "read gh 57 / Basically both \n and \r\n should be accepted, I think this is just an xtext grammar change / then we regen stuff and nothing should break, at most we'll make some additional unit tests for the parsing etc"
3. "Let's work on #627"

## Saying yes

108 prompts begin with an approval. The agent proposed the next step and Farhan released it.

1. "yes"
2. "yes, close it"
3. "if they pass, commit and push in build order"
4. "627 is done / commit and push / then run the release process on everything (core, ide, svc, ops, cli) and then do a deploy to qa"

## Asking where things stand

91 prompts contain a question. Many are checks on the agent's state rather than requests for work.

1. "how's the loop going?"
2. "if you changed code, which repo was it and has its CI passed?"
3. "status plz"
4. "what's left?"

## Stating the goal

The longest prompts set a goal and left the plan to the agent. This is how the migration itself started on Saturday:

> we're going to work on gh 64
> that issue doesn't have much so we'll use it as an overarching issue
> let's go over the set of work, then we'll find stories that already cover the set or make new ones with links to them in this issue
>
> 1.So the basic idea is to add markdown as an alternate source to asciidoctor. This means a new grammar project and an api service as well integration tests

When the agent answered with a long plan, the reply was:

> I don't expect you to make a giant plan up front, just understand the goal, the existing asciidoctor usage, survey the gh issues, then we'll create any additional ones and work on one issue at a time.

## Stating the order of work

Farhan repeatedly described the same test-first sequence and the agent followed it. On Thursday:

> then let's start, I assume we update the asciidoc specs first, I'll review them, then you run the a2u, u2c, watch tests fail, then do green to fix it

On Monday at 00:32, for Darmok:

> you can start your changes now, I assume you'll start by updating the specs, then forward engineering, then run the tests to verify it's failing for markdown reasons, then swap the asciidoctor with markdown, and keep editing till the tests pass

("a2u" and "u2c" were the conversions from AsciiDoc specs to the UML model and from the UML model to Cucumber tests.)

---

# The decisions only Farhan could make

These are the points where the agent asked or guessed and Farhan's answer shaped the result. None of them needed code.

| When | Decision | In Farhan's words |
|---|---|---|
| Thu 14:40 to 17:08 | How web pages are described in the step grammar: no "from" clause, transition verbs decide what a When step is | "the edge check should only be a transition verb, not object type or verb to keep it simple" |
| Fri 08:50 | Undo a feature that changes nothing downstream | "I don't think the program state needed a grammar change." |
| Fri 09:40 | Pilot a spec change on one file before designing for all of them | "let's make the change to one of the specs and test it out, I don't want to think about problems we don't have yet, we'll see what breaks and then decide how the automation can handle it" |
| Sat 15:09 | The name of the language and its file type | "Then name the language SheepMark (Like FluentMark) and the extension can be .md." |
| Sat 16:43 | Copy first, tidy later | "duplication is fine given we'll be deleting asciidoc files in the end" |
| Sat 17:45 | Who writes the code this week | "we implement the code. UPdate the docs, from now on, we always implement the code, if I want Darmok to do so, I'll explicitly say so" |
| Sat 23:31 | What the round trip is for | "The goal is to make sure that no content is lost when migrating from asciidoc to markdown before we cutover" |
| Mon 21:11 | The order of the decommission | "I think of this as a blue/green deploy. If we've prepped the markdown stuff well enough, then when we go about deleting the asciidoc stuff, nothing should notice." |
| Mon 22:42 | Where the migration stops | The umbrella issue ends once AsciiDoc is replaced. Storing the UML and graph models as Markdown becomes separate work |

---

# The course corrections

About fifteen times Farhan changed what the agent was doing. These are the ones with the largest effect.

| When | Prompt | Effect |
|---|---|---|
| Thu 21:52 | "don't make the changes, sorry, let me be clear / We will do 1-3 and then 6, first show me the current lexers / once I've reviewed them, then we'll update the issue before begining" | The agent had started editing after a list of options. Review came first from then on |
| Fri 16:19 | "you shouldn't push after closing, / we close after CI / CI after push / So you can't push after closing / Update the rule to close after all CI pass" | The documented rule had the order wrong. It was rewritten: commit, push, CI, close |
| Sat 18:46 | "something is wrong, it shoudn't take so long" | The agent had been waiting on a build for 39 minutes. The dev environment had an old chart without the new route |
| Sat 22:45 | "can you not make a simple test program to test out the lexer changes instead of doing minutes long round-trips?" and "I'm concerned you're playing whack-a-mole with the parser and have lost sight of the way it's designed." | The largest correction of the week. It replaced a 20-minute loop with a 21-second one and three patches with one design |
| Sat 23:46 | "This is taking longer than I expected / what is the problem you're trying to solve right now?" | The agent reported that today's specs already converted without loss, and the remaining lexer work was scoped |
| Sun 00:09 | "don't worry about darmok now, we have to do the graphml markdown work and darmok markdown work later / stay focused on the markdown round trip" | A side investigation into 86 failing Darmok tests was parked |
| Sun 22:17 | "let's take small steps, first just move the conversion for asciidoctor out, run whatever tests we have, no need for forward engineer round trip though dev" | A regression fix was verified with unit-level tests before anything was deployed |
| Sun 23:41 | "why pull rebase? we're the only ones working on these repos, just push" | An unnecessary step was dropped |
| Mon 22:32 | "status plz" | The agent found that the CI run it was waiting for had been queued for 27 minutes and restarted it |

The agent's reply to the Saturday 22:45 prompt is worth recording because it names the failure plainly:

> No on both counts. I hadn't read the design comment in `mTokens()` until just now, so it wasn't constraining me, and it should have been. I also wrote a seconds-long grammar test earlier in this session and then went back to round trips anyway.

Not every instruction from Farhan helped. Twice Farhan told the agent to push the plugin version bumps to all repositories at once ("none of these changes will break a build"), and both times two CI runs collided in the shared int environment. After the second time the rule was written down.

---

# What Farhan did by hand

1. Read and approved sample files in the new syntax before the grammar was changed, and read the new spec test cases before code was written.
2. Edited spec files directly on three occasions: twice on Friday while designing the program-output steps, to show the agent the intended shape, and once on Saturday.
3. Tested the VS Code extension by hand on Sunday: installing it, opening files, breaking a file to see whether an error appeared. This found three problems that no automated test covers.
4. Read diffs of regenerated tests. This found the `{ }` regression on Sunday.
5. Switched on the two servers on Wednesday, changed the visibility of seven packages in the GitHub settings on Thursday, pushed two repositories on Thursday, re-ran two failed CI jobs, scaled the dev environment down once and restarted VS Code once.

---

# What Farhan did not have to do

1. Write or edit Java, Xtext, TypeScript, YAML, Maven or shell. Every code change was made by the agent.
2. Convert specs. The agent used the tool chain's own converters to convert its own specs, and scripts for the rest.
3. Run builds or tests. The agent ran 236 local Maven test runs.
4. Deploy. The agent deployed to dev before integration tests and to QA after every release.
5. Release. The agent started 35 release workflow runs in dependency order and waited for each.
6. Write commit messages, issue comments or closing summaries. The agent wrote all of them, and the issue titles served as commit messages.
7. Remember the process. The rules for build order, pushing, closing issues and deploying are written in the project's documentation, and the agent read them at the start of each session. Corrections went back into those documents the same day.

---

# What this says about the human's role

1. **The human supplied intent and judgement, in small pieces.** Goals, names, scope and order came from Farhan. Mechanism came from the agent.
2. **The human was present.** The longest stretch without a prompt was 76 minutes. Most of the time Farhan was reading what the agent reported and answering within a few minutes. The saving was in effort, not in attendance.
3. **The human was the check on the things the tests could not see.** The slow loop on Saturday, the editor on Sunday and the regenerated feature file on Sunday were all caught by a person noticing that something looked wrong or took too long.
4. **Review happened on readable artefacts.** Farhan reviewed specs, sample files and diffs of generated tests. Nobody reviewed the Java.

[Waste and rework](waste-and-rework) covers the episodes behind the course corrections, and [the recipe](recipe) turns them into rules for the next migration.
