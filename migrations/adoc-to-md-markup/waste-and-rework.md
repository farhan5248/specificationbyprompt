---
title: Markdown Migration - Waste and Rework
---

* TOC
{:toc}

---

# The short version

1. **A little under 8 of the 38 session hours were spent inside episodes of waiting, retrying or redoing.** About 6.5 of those hours could have been avoided.
2. **Half of it was Saturday.** Three episodes in a row that evening had one cause: the agent ran long jobs against a shared cluster without first checking what the cluster was running, and then kept using the cluster for a problem that a local test could show.
3. **Almost none of it was wrong code.** One feature was built and reverted the next morning (34 minutes). One regression got through the tests and a release, and cost about an hour a day later. Nearly everything else was waiting.
4. **Farhan ended most of the long episodes, not the agent.** Each time it was a short question about how long something was taking.

---

# How the waste was measured

Git cannot answer this question. Adding up every commit of the week gives more than twice the net change, but most of that is the cutover method (add the new thing beside the old, delete the old later) and not rework. And the rework that did happen is mostly invisible in git, because a commit that has not been pushed is amended or replaced, not followed by a second commit.

So the measure here is time, read from the transcripts.

1. An episode starts when the agent begins something that later turns out to be a wait on a broken setup, a retry or a redo. It ends when the work is back where it would have been.
2. "Elapsed" is the length of the episode. Other useful work sometimes went on in parallel.
3. "Lost" is an estimate of how much sooner the day would have ended without the episode. It is the elapsed time minus the part that was needed anyway.

---

# Every episode

| When | What happened | Elapsed | Lost | What ended it |
|---|---|---|---|---|
| Thu 21:16 to 21:39 | The svc release failed twice at the image push. The agent first suspected an expired credential | 23 min | 20 min | Farhan: "I think I've hit the space limit". The release stopped pushing images to that registry |
| Fri 00:06 to 00:29 and 08:50 to 09:00 | #294, an enum for program states, was specified, built, pushed and closed, then reverted in the morning | 34 min | 34 min | Farhan overnight: it changed no decision anywhere in the tools |
| Fri 10:43 to 14:08 | A scripted conversion of 37 Darmok specs stopped three times. Two stops were defects in the script or its test glue | 15 min | 15 min | The script stops at the first failing file by design |
| Sat 18:07 to 18:52 | A local service build waited out a 60-second timeout per test, because dev had been deployed from a chart without the new `/markdown` route | 45 min | 40 min | Farhan: "something is wrong, it shoudn't take so long" |
| Sat 18:55 to 19:41 | Three failed starts of the first spec conversion: a service not enabled on dev, a missing parameter that caused a null pointer, and dev scaled to zero under the run | 46 min | 45 min | The third needed Farhan's confirmation that no other session was using dev, which took 22 minutes to arrive |
| Sat 20:46 to 22:45 | Parser and converter fixes checked one at a time with full round trips on dev. Four round trips, one of them against a pod that had not restarted | 2 h | 1 h 35 min | Farhan: "can you not make a simple test program to test out the lexer changes instead of doing minutes long round-trips?" |
| Sun 00:06 to 00:36 | 86 of 105 Darmok tests failed after a grammar change. Two wrong guesses, then the right cause, then a fix proposed in the wrong place | 30 min | 10 min | Farhan: "is this just because of how the files were created? can we just fix the source files?" |
| Sun 22:09 to 23:16 | The `{ }` and `< >` mapping regression. First diagnosis wrong, then the fix, regenerated specs and a second regeneration of every project's tests | 67 min | 1 h | Farhan found it reading one regenerated feature file |
| Mon 01:27 to 01:34 and 23:08 to 23:16 | Conversions waited five minutes per goal for services on dev, which an earlier build had scaled to zero | 15 min | 15 min | Farhan: "it shouldn't take so long to forward engineer" and "why is the dev deploy taking as long? is it stuck?" |
| Mon 01:56 to 02:05 and 23:03 to 23:17 | Two CI runs collided in the shared int environment, twice | 23 min | 15 min | Re-running the jobs one at a time. The second time Farhan asked first: "Why is the CLI one taking so long?" |
| Mon 22:05 to 22:32 | A CI run sat in the queue while the runner was idle, and the agent kept waiting for it | 27 min | 25 min | Farhan: "status plz" |
| All week | Small slips, a few minutes each, listed below | 25 min | 20 min | The next test run or the agent's own check |
| **Total** | | **7.8 h** | **6.5 h** | |

| Day | Session hours | Elapsed in episodes |
|---|---|---|
| Wed 2 Dec | 1.2 | 0.0 |
| Thu 3 Dec | 9.8 | 0.8 |
| Fri 4 Dec | 8.1 | 0.5 |
| Sat 5 Dec | 11.1 | 4.1 |
| Sun 6 Dec | 5.4 | 1.6 |
| Mon 7 Dec | 2.4 | 0.8 |

A day runs to 05:00 the next morning, so Friday 00:06 belongs to Thursday and Sunday 00:06 to Saturday.

---

# The four that mattered

## Saturday 18:07: a build the agent had said would fail

The new `/markdown` endpoints needed a new route in the Helm chart. The agent started a local build of the service at 18:07, which deploys to dev and runs the integration tests. The chart with the route was published by the ops CI eight minutes later. The build had already pulled the old one.

The agent saw this coming. At 18:14 it wrote:

> The local svc build pulled the chart before the route existed, so it will probably fail on the markdown integration tests. If it does, I'll rerun it after the chart is published.

It then let the build run. Every Markdown test called a route that returned 404, retried for 60 seconds and failed, one after another. Asked about progress, the agent answered "still running" four times. At 18:46 Farhan said that something was wrong. The cause was confirmed within a minute and the rebuild passed five minutes later with 79 integration tests.

Stopping the build at 18:15, when the new chart was published, would have saved half an hour.

## Saturday 18:55: three failed starts

The first conversion of all the specs needed dev to be up with the right services. It failed three times before it ran.

1. The Maven plugin waits for a second service that was not enabled on dev. Five minutes of waiting, then a failure.
2. The conversion goals were run without a `-Dtags` parameter, which Maven passed as null. The plugin got a null guard.
3. Something scaled every deployment on dev to zero during the third attempt, most likely the end of one of the agent's own background builds. The agent asked whether another session was using the cluster and waited. The answer came 22 minutes later: "no other session is doing anything, scale dev back up and rerun".

The fourth attempt took 13 minutes and wrote 253 Markdown files.

## Saturday 20:46: the slowest loop for the smallest problem

The first round trip showed that some content did not survive. A second round trip that stayed in AsciiDoc showed that none of the losses came from Markdown: they were old defects in how text is parsed and converted. Farhan decided to fix them anyway.

What followed was a series of fixes, each checked the same way: build the library, build the service image, deploy to dev, convert 240 files four times, compare. Each check took 20 to 26 minutes.

| Round trip | Checked | Result |
|---|---|---|
| 20:51 to 21:11 | Paragraph breaks kept | Worked. 72 files still differed |
| 21:28 to 21:48 | Text after a `#`, and `<=` in a table cell | Nothing. The pod had kept the old image because the tag had not changed |
| 21:49 to 22:11 | The same, after restarting the pod | Both worked. `#287` now lost its `#` on the Markdown side |
| 22:12 to 22:38 | `#` in the Markdown lexer | Still lost. The AsciiDoc lexers needed the same change |

The `#` fixes were patches to hand-written lexers, made without reading the comment in the lexer that explains how it decides what a line is. One of them changed the AsciiDoc comment marker from `#` to `//`, which was later undone.

Farhan interrupted the fifth attempt at 22:39 and asked two questions at 22:45. The agent's answer:

> No on both counts. I hadn't read the design comment in `mTokens()` until just now, so it wasn't constraining me, and it should have been. I also wrote a seconds-long grammar test earlier in this session and then went back to round trips anyway.

After that the work went differently.

1. The agent wrote 18 lexer tests. They ran in 21 seconds and 8 failed.
2. It rewrote the four lexers to read one line at a time, as Farhan had suggested. All 142 tests passed in each grammar twenty minutes after the first red run.
3. A throwaway program compared the tokens of the runtime and content-assist lexers on all 253 Markdown files.
4. Three local commits of patches were replaced by two clean ones. None of the three had been pushed, so git has no trace of them.
5. One round trip on dev confirmed the result.

The `<=` fix was kept. It caused Sunday's regression.

## Sunday 22:09: the regression the tests could not see

In the AsciiDoc specs a `{` in a table cell had always stood for `<`, and the converter swapped every one. The round trip showed a side effect: `B2<=C2` came back as `B2{=C2`. The Saturday patch narrowed the swap to cells that are nothing but a parameter, such as `{Index}`.

Every test passed, because the tests only had cells of that simple kind. The real specs also wrote `Object{Index}` and `0 -} h1`, and those now went into the Markdown specs untranslated. The round trip could not see this either. Nothing was lost: the text came back exactly as it went in. The change was pushed, released and deployed to QA at 00:54 on Sunday.

It was found 21 hours later, when the tests were regenerated from the Markdown specs and Farhan read the diff of one feature file while the job ran:

> Looks like cucumber parameters <> are replaced with {} / why is that?

The agent's first explanation of the cause was wrong, and it said so five minutes later. Farhan then stated the rule (AsciiDoc converts, Markdown passes text through) and the way to get there:

> let's take small steps, first just move the conversion for asciidoctor out, run whatever tests we have, no need for forward engineer round trip though dev

The fix was 15 lines added and 31 removed in five files, green in four minutes. The cost was everything around it: 206 lines in 48 spec files regenerated, a run that regenerated the tests of all eleven projects thrown away and repeated, and 13 integration tests that failed against the stale output in between.

As far as the transcripts show, this is the only regression of the week that reached a release. It got there because the tests described the simple case and the real specs used the general one.

---

# The small slips

Each of these cost a few minutes and was caught by the next test run or by the agent's own check.

1. A `sed` meant for two grammars also edited the formatter of a third. Found before the commit.
2. Folder renames that were already staged went into a docs commit. The commit was split before it was pushed.
3. A Python slice picked the wrong range and inflated a Java file to 2.9 MB. Regenerated.
4. A regeneration was started from the wrong snapshot of the specs and with a plugin version that might not have been published. Restarted a minute later.
5. The command that watches a CI run exited early twice and was read as a result. Once that led to a push into a running CI.
6. A `pkill` matched its own SSH command and ended the session it was running in.
7. An unnecessary `git pull --rebase`. Farhan: "why pull rebase? we're the only ones working on these repos, just push".
8. A duplicate CI run started by hand because the real one was slow to appear, then cancelled.
9. A new keyword in the Cucumber grammar shifted a generated token number that a hand-written lexer had hard-coded. 33 tests failed a minute later.
10. A build run from the wrong folder.

---

# Counts of trial and error

| Measure | Count |
|---|---|
| Local test runs that ended red | 68 of 236. Work was test-first, so many of these were intended |
| Commit commands that amended an earlier commit | 31 of 103. One commit per issue per repository is the rule, so this is by design |
| Revert commits | 2, both for #294 |
| CI runs not green on the first attempt | 10 of 101, none from a product defect |
| Background jobs that failed or were stopped | 8 of 89 |
| Times Farhan interrupted the agent | 19 |
| Tool calls Farhan rejected | 7 |
| Course corrections by Farhan | about 15 |
| First diagnoses by the agent that were wrong | at least 5: the registry failure, two for the Darmok failures, the brace mapping, and one CI collision |
| Regressions that reached a release | 1 |
| Releases rolled back | 0 |

---

# What git shows

| Trace in git | Size |
|---|---|
| #294 committed and reverted | 2 commits and 2 reverts in two repositories, 180 lines added and removed again |
| The grammar project renamed two and a half hours after it was created | 1 commit, 384 files touched, 58 lines added and 53 removed apart from the moves |
| The brace mapping fix | 1 code commit of 15 added and 31 removed lines, and 206 lines in 48 spec files |
| AsciiDoc specs reformatted and expanded one day before they were deleted | 2 commits: 87 files with whitespace only, 139 files with expanded step names |

1. The rename was a naming decision by Farhan after seeing the first version, not a mistake. It cost about ten minutes because it was scripted.
2. The two commits on the AsciiDoc specs were scaffolding. They made the old specs identical to what a round trip produces, so that every later comparison showed only real differences.
3. What git does not show is larger: the three replaced lexer commits, the comment marker changed and changed back, the test regeneration that was thrown away, and every amended commit.

---

# What went right the first time

The same transcripts show long stretches with no waste at all.

1. **The decommission.** On Monday the agent deleted 76,000 lines across seven repositories in 2 hours 27 minutes, 76 minutes of it without a prompt. No local test run was red.
2. **Darmok on the Markdown API.** Five prompts and 24 minutes, with 88 of 105 tests red for the expected reason and then all green.
3. **Windows line endings.** Fifteen minutes from the first prompt to the commit.
4. **The converters.** 19 specs written, 39 errors, then 79 passing tests four minutes later.
5. **Releases.** Seven cycles, 35 workflow runs, every QA smoke test passed and nothing was rolled back.

---

# What the episodes have in common

1. **Wrong assumptions about an environment surface as timeouts.** Four episodes were a wait for something that was never going to answer. A check of what is deployed takes ten seconds.
2. **The agent did not notice time passing.** It reported "still running" accurately and kept waiting. Five of the twelve rows in the table ended with a question from Farhan about how long something was taking. A person has a feel for how long a build should take, and the agent needs an explicit limit instead.
3. **A defect that a test can see costs minutes.** The six defects listed in [how the tests carried the migration](test-feedback#what-the-tests-caught-before-anything-was-pushed) were each fixed within minutes of appearing. The one regression that no test could see cost a day of delay and an hour of repair.
4. **The slow loop was chosen by habit.** The round trip on the cluster was the tool that had found the problem, so the agent kept using it to check the fixes. Finding a defect and checking a fix are different jobs, and the second one almost always has a faster test.
5. **Waiting for the human is also a cost.** A question from the agent waited 22 minutes on Saturday and 89 minutes on Friday. Neither wait is counted above.

[The recipe](recipe) turns each of these into a step.
