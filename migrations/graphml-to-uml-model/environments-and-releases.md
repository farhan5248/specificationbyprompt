---
title: GraphML to UML Migration - Environments, CI and Releases
---

* TOC
{:toc}

---

# The path of a change

Every step of the migration went the same way to the QA environment, six times in five days, and the agent drove all of it.

There are three environments, each a namespace on a small home cluster.

| Environment | Who deploys to it | What runs there |
|---|---|---|
| dev | A local Maven build of a service module | Snapshot images and that module's integration tests. Scaled down again when the build ends |
| int | The CI run of a repository | The same integration tests after a clean build. Shared by all repositories |
| qa | A deploy script, after a release | Released versions only, followed by a smoke test |

The repositories depend on each other in a fixed order: core, then ide and svc, then ops, then cli. The specs repository and the root repository have no CI.

The path itself is the one the [first report](../adoc-to-md-markup/environments-and-releases#the-path-of-a-change) describes: spec, red, green, local service build on dev, one commit per issue per repository, push in build order with one green CI at a time, release in the same order, deploy to QA, smoke test. Three habits were new this week.

1. Before a run against a cluster, the agent checked what the cluster was running.
2. Before a background job, the agent said how long it expected the job to take, and it looked once a minute.
3. After a deploy, the agent checked the one fact that the step was about: a route gone, a pod gone, a diff empty.

---

# CI in numbers

| Repository | Snapshot runs | Release runs | Median snapshot run | Median release run |
|---|---|---|---|---|
| core | 12 | 6 | 2.5 min | 2.7 min |
| svc | 12 | 6 | 6.1 min | 5.1 min |
| cli | 9 | 6 | 2.0 min | 1.0 min |
| ide | 7 | 3 | 0.8 min | 1.2 min |
| ops | 7 | 6 | 0.7 min | 0.8 min |
| **Total** | **47** | **27** | | |

1. All 74 runs were green on the first attempt. Last time it was 91 of 101.
2. All 74 runs together took a little over three hours of runner time on one self-hosted runner.
3. 45 snapshot runs were started by a push and 2 by hand.
4. No two runs that use the int environment overlapped. The ide repository was pushed together with svc four times, which the rule allows because its CI does not touch int.

| Day | Snapshot runs | Release runs | Not green on the first attempt |
|---|---|---|---|
| Tue 8 Dec | 0 | 0 | 0 |
| Wed 9 Dec | 3 | 0 | 0 |
| Thu 10 Dec | 8 | 13 | 0 |
| Fri 11 Dec | 19 | 5 | 0 |
| Sat 12 Dec | 17 | 9 | 0 |

---

# The six release cycles

| Cycle | When | Repositories released | Time | Chart on QA | Shipped |
|---|---|---|---|---|---|
| 1 | Thu 09:15 to 09:30 | core, svc, ops, cli | 15 min | 0.2.70 | #634, first half: the pipeline reads the one model |
| 2 | Thu 17:36 to 17:48 | core, ide, svc, ops, cli | 12 min | 0.2.71 | #634, second half: the second model deleted |
| 3 | Thu 19:32 to 19:41 | core, svc, ops, cli | 9 min | 0.2.72 | #634: a service and a library removed |
| 4 | Fri 20:28 to 21:03 | core, ide, svc, ops, and cli after the deploy | 35 min | 0.2.73 | #635 and #636: renames, flags deleted |
| 5 | Sat 14:58 to 15:13 | core, svc, ops, and cli after the deploy | 15 min | 0.2.74 | #638: green beside blue |
| 6 | Sat 19:30 to 19:43 | core, svc, ops, cli | 13 min | 0.2.75 | #637: blue deleted |

1. The time is from the start of the first release workflow to the passing smoke test on QA.
2. Over the week the chart went from 0.2.69 to 0.2.75, the Maven plugin from 1.68 to 1.74 and the graph service from 1.51 to 1.57.
3. Besides the six cycles, the graph viewer was released on its own on Saturday at 17:23, in 74 seconds.
4. Every QA deploy ended with a passing smoke test and no release was rolled back. No regression has been found in a release. This report was written a few hours after the last one, so that statement is weaker than it sounds.
5. After cycles 4, 5 and 6 every project was moved to the newly released plugin versions: 18 commits, pushed in build order by one background job that waited for each CI run.

After each deploy the agent checked what the release was for.

| Cycle | Check on QA | Result |
|---|---|---|
| 1 | The graph model regenerates the same spec files, and the tests of all eleven projects regenerate without a diff | Empty diff, in 15 seconds and 13 minutes |
| 2 | The same two checks, and the routes of the deleted goal | Empty diff. The first probe of the routes used the wrong address, and the agent called its own result meaningless and repeated it |
| 3 | The removed service's pod and routes | Pod gone, routes return 404, diff empty |
| 6 | The four routes, before and after the deploy | Before: all four return 200. After: "The old routes now return 404 and the new ones 200." |

The first check of cycle 1 came back with no diff, and the agent did not take that as proof:

> No diff, but no file is newer than the script either, so I need to confirm graphml-to-markdown actually returned files rather than nothing.

---

# The release that ran in the wrong order

Cycle 4 is the only one that did not go straight through.

The smoke test on QA is run by the project's Maven plugin, which lives in the cli repository. On Friday afternoon two services had been renamed, and with them the address the plugin asks for a service's health.

| Time | What happened |
|---|---|
| 20:23 | The agent's plan lists the releases: core, then ide and svc, then ops, then the deploy to QA. The cli repository is not on the list |
| 20:40 | The ops release is green and the chart is deployed to QA |
| 20:46 | The smoke test times out after six minutes. All pods are running, so the agent takes it for a slow start and runs it again |
| 20:52 | The second run times out after five minutes. The agent now reads the plugin's own error |
| 20:53 | The projects are moved to the newest released plugin and the smoke test runs a third time, five minutes |
| 20:59 | The cause: the newest released plugin was released on Thursday and still asks for the service under its old name. Only the unreleased source knows the new one |
| 21:01 | The cli release is green |
| 21:03 | The smoke test passes |

Farhan was away for the whole of it. Nothing was broken on QA at any point. The services answered, and the test that checks them could not reach them.

On Thursday the agent had released cli before each deploy, three times. That order is how the first report describes the path of a change, and Thursday's session had read that page. The project's own documentation has no page for it. The agent said so on Saturday: "No single doc covers the release, so I'm pulling the exact steps I ran for #636 from this session's transcript." Friday evening's session started from a fresh context. Cycle 5 repeated Friday's order and passed, because nothing had been renamed in between. Cycle 6 released cli first.

---

# Every run that was not green on the first attempt

There was none. The first report has ten rows under this heading, so it is worth saying what happened to their causes.

1. **Two runs in int at once**, five rows last time. Before each push the agent looked for a run in progress, in its own words "checking that no other CI is still running in `int`". The plugin-version pushes, which caused two of last week's three collisions, were made by a background job that waited for each run.
2. **A run that sat in the queue.** It did not happen. Every run was watched once a minute, so it would have been seen within minutes.
3. **A watch command that exits early and is read as a result.** It happened once in another form: a watcher matched its own command line and kept watching a build that had finished four minutes earlier. Nothing was pushed on the strength of it.
4. **A green run that is green for the wrong reason.** The agent questioned one:

> cli CI finished green in about 2 minutes, far faster than the usual 12. Checking whether it actually ran the failsafe tests before treating it as green.

---

# Environment problems

| Problem | How it showed | Cost |
|---|---|---|
| The cluster on the server was killed for lack of memory on Thursday at 08:56. QA, int and the artefact repository went down together | The agent's check of QA before the first release timed out | 11 minutes, with a restart by the documented procedure |
| A push that changes only the Helm chart does not start the ops CI | No run appeared after the push on Saturday at 00:10 | About 3 minutes. On Saturday at 18:20 it was expected and the run was started by hand at once |
| The service build downloads a chart that ops publishes only after the service build | Seen by the agent on Friday before the renames were pushed | No failed run. The renamed chart was published by hand after Farhan's approval, which took 15 minutes to arrive |
| The dev environment is scaled to zero at the end of a full build | Farhan's first hand test of the viewer on Thursday went to dev and returned a 503 | 5 minutes. The documentation says how to keep dev up for a hand test. The code was already on QA, so Farhan pointed the viewer there instead |
| The QA volume kept files of things that had been deleted | Found by the agent's checks after each cutover | None. Deleted after a backup, each time with Farhan's approval |

The memory problem is a known one with its own issue. It was found by a fifteen-second check and not by a release that failed half way.

---

# The ten-second check

The recipe's step 27 asks for ten seconds spent on the state of a cluster before any run against it. The transcripts show it before every long run.

1. Wednesday 22:53, before regenerating against QA: which chart, and since when the pods had been running.
2. Thursday 00:09, before the first service build: "first the ten-second cluster check (recipe step 27)".
3. Thursday 09:04, before the first release. This is the check that found QA down.
4. Friday 20:01, after a service build: "Confirming those ITs ran against a freshly built image and not a stale one."
5. Saturday 15:46, before the first run of the new conversion against QA. It showed that the agent's picture of the routes and folders on QA was wrong, and a minute later it was right.
6. Saturday 19:31, before the last deploy: the state of the four routes.

Last time six runs went against an environment that was not what the agent assumed. This time four did, in two episodes, and neither was a cluster in the wrong state.

1. Three smoke tests ran against a QA that was fine, with a plugin that was stale.
2. One hand test went to dev after a full build had scaled it down.

The check looks at the cluster before the agent's own runs. The first miss was a stale client, and the second was a run that Farhan started.

---

# Rules that did not change

Last time the process documentation was corrected four times, each time on the day the gap was found. This week it changed only where names changed. Four things were learned and are written down nowhere but in this report.

1. **The release procedure.** It is not in the documentation. The agent took it from the first report on Thursday and from its own transcript on Saturday. The one rule that failed is that the Maven plugin is released before the QA deploy.
2. **Chart-only pushes.** The ops workflow ignores them. The agent named the one-line fix on Saturday at 00:21 and did not make it, because it had not been asked to.
3. **A rename across two repositories.** When one repository's build downloads what another publishes, the renamed artefact has to be published by hand before the first push.
4. **Watching background jobs.** Say the expected duration, look once a minute, report at twice the expected time. The agent did this from Wednesday night on because Farhan asked. A new session will not know.

[The recipe, reviewed](recipe-review) counts this as the recipe's step 29 not being followed, and proposes who should do it and when.
