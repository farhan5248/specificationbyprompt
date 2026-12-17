---
title: EMF UML to Markdown UML Migration - Environments, CI and Releases
---

* TOC
{:toc}

---

# The path of a change

Four times in five days a step of the migration went all the way to the QA environment, and the agent drove all of it. Two more releases were made and not deployed.

There are three environments, each a namespace on a small home cluster.

| Environment | Who deploys to it | What runs there |
|---|---|---|
| dev | A local Maven build of a service module | Snapshot images and that module's integration tests. Scaled down again when the build ends |
| int | The CI run of a repository | The same integration tests after a build from a fresh checkout. Shared by all repositories |
| qa | A deploy script, after a release | Released versions only, followed by a smoke test |

The repositories depend on each other in a fixed order: core, then ide and svc, then ops, then cli. The specs repository and the root repository have no CI.

The path itself is the one the [first report](../adoc-to-md-markup/environments-and-releases#the-path-of-a-change) describes: spec, red, green, local service build on dev, a commit per repository, push in build order with one green CI at a time, release in the same order, deploy to QA, smoke test. The three habits of the second migration were kept: a look at the cluster before a run against it, an expected duration before a background job, and a check after each deploy of the one fact that the step was about. Two things were new.

1. The step issues said in which order to release. Each cutover issue has a checkbox that reads "with the plugin that runs the smoke test released before the deploy". All four cycles went in that order.
2. The order of two pushes was changed for a reason, and the reason was written down the same day. It is the subject of [a section below](#rules-that-changed-and-rules-that-did-not).

---

# CI in numbers

| Repository | Snapshot runs | Release runs | Median snapshot run | Median release run |
|---|---|---|---|---|
| core | 11 | 6 | 2.7 min | 2.4 min |
| svc | 8 | 5 | 6.4 min | 5.6 min |
| cli | 7 | 5 | 1.9 min | 1.1 min |
| ide | 6 | 1 | 0.9 min | 1.6 min |
| ops | 6 | 5 | 0.7 min | 0.7 min |
| **Total** | **38** | **22** | | |

1. 59 of the 60 runs were green on the first attempt. In the second migration it was 74 of 74 and in the first 91 of 101.
2. All 60 runs together took two and a half hours of runner time on one self-hosted runner.
3. 34 snapshot runs were started by a push and 4 by hand.
4. No two runs that use the int environment overlapped. The ide repository ran beside svc three times on Monday, for about a minute each, which the rule allows because its CI does not touch int.
5. One push started no run at all. The core workflow only looks at certain folders, and a commit on Wednesday at 22:33 deleted one script outside them. The agent said so before pushing the next repository.

| Day | Snapshot runs | Release runs | Not green on the first attempt |
|---|---|---|---|
| Sun 13 Dec | 0 | 0 | 0 |
| Mon 14 Dec | 13 | 5 | 0 |
| Tue 15 Dec | 0 | 0 | 0 |
| Wed 16 Dec | 16 | 13 | 0 |
| Thu 17 Dec | 9 | 4 | 1 |

---

# Six releases, four of them to QA

| Round | When | Repositories released | Time | Chart on QA | Shipped |
|---|---|---|---|---|---|
| 1 | Mon 19:32 to 19:43 | core, ide, svc, ops, cli | 11 min, not deployed | 0.2.75, unchanged | #607: one state per step |
| 2 | Wed 09:11 to 09:16 | core | 5 min, not deployed | 0.2.75, unchanged | #641: the grammar project |
| 3 | Wed 18:42 to 18:55 | core, svc, ops, cli | 13 min | 0.2.77 | #480: the green State Machine beside blue |
| 4 | Wed 20:58 to 21:12 | core, svc, ops, cli | 14 min | 0.2.78 | #633: the green Interaction beside blue |
| 5 | Wed 23:08 to 23:18 | core, svc, ops, cli | 10 min | 0.2.79 | #642: blue deleted from the State Machine |
| 6 | Thu 10:15 to 10:30 | core, svc, ops, cli | 15 min | 0.2.80 | #643: blue deleted from the Interaction |

1. For rounds 3 to 6 the time is from the start of the first release workflow to the passing smoke test on QA. These four are the release cycles that the other pages count.
2. Round 1 released everything and stopped there. Nobody asked for a deploy and the agent did not propose one. QA went from chart 0.2.75 straight to 0.2.77 two days later, so the changes of #607 reached QA together with those of #480.
3. Over the migration the chart went from 0.2.75 to 0.2.80, the Maven plugin from 1.74 to 1.79 and the service of the State Machine from 1.57 to 1.61.
4. Every QA deploy ended with a passing smoke test and no release was rolled back. No regression has been found in a release. This report was written within hours of the last one, so that statement is as weak as it was last time.
5. The graph viewer was released once, in round 1. Its two changes of Wednesday night, the one that reads the Markdown model and the one that deletes the old parser, passed CI and were not released. Farhan's machine has the new viewer, installed by script. The last released viewer reads the old file and calls routes that QA stopped serving in round 5.

After each deploy the agent checked what the release was for.

| Round | Check on QA | Result |
|---|---|---|
| 3 | The new route of the State Machine, and the smoke test | The route answers. The smoke test passed in 80 seconds |
| 4 | The three new routes of the Interaction, the smoke test, and one project's tests regenerated through green with the released plugin | All answer. Empty diff |
| 5 | The old and the new routes, the number of files in the smoke test, and the State Machine converted to spec files and back | "Old routes return 404 and the new ones 200." 180 files, which is the previous 202 less the 22 deleted specs. Fifteen files, no change |
| 6 | Six routes before and after the deploy, the smoke test, and what the MCP service lists | All six answered before. After, the three old ones return 404. The lists lost exactly the deleted specs: 42 to 30 and 84 to 60, the numbers the agent had given before the deploy |

The smoke test tests less than it seems. It is run by the Maven plugin at the version that the specs project pins, and the agent noticed twice that this was not the version just released:

> The smoke test passed in 38 seconds (plugin 1.78, as pinned in the features pom).

The plugin released a few minutes earlier was 1.79.

---

# The one red run

One CI run was red, on Thursday morning, and it is the only failure of the migration that the agent's own checks did not see first.

| Time | What happened |
|---|---|
| 09:44 | Phase B of the second cutover is committed. Every build has passed locally, among them 119 integration tests of the services on dev |
| 09:48 | Farhan: "yes, push phase B in build order" |
| 09:52 | The core run is green after three minutes. The svc repository is pushed |
| 09:57 | The svc run fails in one service. A build plugin that generates tests from contract files stops, because the folder of those files is gone. Phase B had deleted it, with the blue endpoints the contracts were for |
| 09:59 | Reproduced locally, with a build that does not start with the clean step. The plugin skips its check of that folder only when the build includes that step |
| 10:01 | One setting in the pom fixes the first goal of the plugin. A second goal fails the same way and gets a second setting |
| 10:02 to 10:05 | A full build without the clean step, with the integration tests on dev |
| 10:05 | The fix is pushed: five lines in one pom |
| 10:11 | The svc run is green after six minutes |

1. From the push to a green run it took 19 minutes where it normally takes six.
2. Every local build of the week was `mvn clean install`. CI runs `mvn -U deploy`, without the clean step. The two had never differed before, because nothing had deleted a folder that a build plugin reads.
3. The agent did not push the remaining repositories while the run was red, and did not rerun the failed job to see if it would pass. It said what it was doing before it had a fix: "My local build passed, so I'm finding out why before fixing it."
4. Farhan was at the keyboard and typed one prompt during the 19 minutes, which was about what should happen after CI passed.

The other causes of red runs in the first report did not come back.

1. **Two runs in int at once.** None. Before each push the agent looked for a run in progress.
2. **A run that sat in the queue.** One run waited about a minute for the runner on Thursday, and the agent reported it as waiting.
3. **A green run that is green for the wrong reason.** The run that did not start on Wednesday is the nearest thing to it. The agent explained the missing run and did not wait for it.

---

# Environment problems

There was no outage this time, and no run went against an environment in the wrong state. What the environments did cost was small.

| Problem | How it showed | Cost |
|---|---|---|
| A push that changes only the Helm chart does not start the ops CI | Known from last time. The run was started by hand after each of four pushes | Seconds each time. The workflow has not been changed |
| A service's integration tests deploy the newest chart that has been published, so a new route has to be published before the service is pushed | Seen by the agent before the first push of green, on Wednesday at 18:20 | No failed run. The chart repository was pushed before the service repository, against the usual order |
| A service's pom names the snapshot version of the library it builds against, and a release of the library moves that version on | The service did not compile against the new classes on Wednesday at 16:58 | Two minutes |
| CI builds without the clean step, and every local build has it | The red run above | 13 minutes |
| The deploy script restarts every deployment, including the message broker, and the services stop when the broker does | The agent read the note in the server documentation before the first deploy and left that step out | None |
| The specs project pins the version of the plugin that runs the smoke test | Noticed by the agent after rounds 3 and 6 | None, but the smoke test did not run the plugin that had just been released |
| A release that is not deployed leaves QA behind the released versions | Round 1. Nobody noticed, and nothing depended on it | None |

---

# The ten-second check

The recipe's step 27 asks for ten seconds spent on the state of a cluster before any run against it. From Wednesday afternoon the agent did it by name, 17 times: before each regeneration on QA, before each run of integration tests on dev, and before each of the four deploys. The first mention is at 16:32: "First the ten-second check of what qa is running (recipe step 27)".

On Monday the two sessions did the same thing without the name. The first command the baseline session sent to a cluster is described as "Check what the qa cluster is running before any run".

Every one of these checks found the cluster in the state the next run needed. Two of the check commands failed themselves, once on a certificate and once on a missing argument, and were repeated within seconds. A third printed less than it should have: on Wednesday at 18:10 the list of deployments on dev came back empty, and the agent took dev to be empty. It corrected that eight minutes later, after a run that did not depend on it. The command prints nothing on that machine unless its output is piped.

In the first migration six runs went against an environment that was not what the agent assumed, and in the second four. This time none did. The hand test that went to a dev environment scaled to zero last time has a counterpart on Monday, with the other outcome. Before Farhan's first hand test the agent scaled dev up, waited until the service answered, and wrote:

> Point the extension at dev. Nothing sets … yet, so it uses its default

The setting it names is the address of the service that the viewer talks to.

---

# Rules that changed, and rules that did not

The second report counted four things that were learned and written down nowhere. This is what happened to them.

| Learned last time | This time |
|---|---|
| The Maven plugin is released before the QA deploy | Written into both cutover issues as a checkbox, and done in all four cycles. The release procedure as a whole is still in no document |
| A push that changes only the chart starts no CI | Written into the process documentation on Wednesday at 21:14, with the rule about pushing the chart before the service. The workflow itself is unchanged |
| Watch background jobs once a minute | Not written down, and lost. On Wednesday at 18:11 the agent said it would report if a ten-minute build passed twenty minutes. Farhan: "I'd check every 60 s to see if it's stuck". All 54 watch jobs of the migration were started after that prompt |
| A rename across two repositories needs a hand-published artefact first | Did not come up. Nothing was renamed |

The one rule that was written down came out of the process review that the project's workflow asks for when an issue is closed. An hour and a half later Farhan stopped that for the rest of the migration: "don't commit any process review changes, just list your suggestions in the end". The agent listed eight suggestions after the first cutover and five after the second. They are in the conversation and in no issue.

1. Compare twins in order, not after sorting.
2. Send every editor request to both routes before the hand test.
3. A push can start no CI, so check the workflow's folders instead of waiting for a run.
4. A cutover issue gets one commit per phase, as an exception to one commit per issue and repository.
5. Commit the converted model file locally before the hand test, so that the viewer has something to compare with.
6. Keep a local runner for the conversion from the State Machine to spec files.
7. Keep the two version files of the viewer in step.
8. Give the smoke test an expected number of files.
9. When a change deletes a folder that a build plugin reads, run CI's command locally, without the clean step.
10. Let the ops workflow react to changes of the chart.
11. A second service has the same contract plugin and only works because two leftover files keep its folder.
12. Move the specs project to the new plugin after any release that changes goals.
13. Keep a script with one known-good request for each route.

Suggestion 10 is the one-line fix that the second report said had been named and not made. It has now been named in two migrations.

[The recipe, reviewed](recipe-review) counts the recipe's step 29 as partly followed, and proposes a place for a list like the one above.
