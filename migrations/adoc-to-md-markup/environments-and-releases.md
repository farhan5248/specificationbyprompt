---
title: Markdown Migration - Environments, CI and Releases
---

* TOC
{:toc}

---

# The path of a change

The migration did not stop at code that compiles. Every piece went through the same path to the QA environment, seven times in six days, and the agent drove every step of it.

There are three environments, each a namespace on a small home cluster.

| Environment | Who deploys to it | What runs there |
|---|---|---|
| dev | A local Maven build of a service module | Snapshot images and that module's integration tests. Scaled down again when the build ends |
| int | The CI run of a repository | The same integration tests after a clean build. Shared by all repositories |
| qa | A deploy script, after a release | Released versions only, followed by a smoke test |

The repositories depend on each other in a fixed order: core, then ide and svc, then ops, then cli. The specs repository and the root repository have no CI.

A change moved through these steps.

1. Write or change the spec, generate the tests, see them fail, change the code, see them pass in the library module.
2. Build the service module locally, which deploys it to dev and runs its integration tests.
3. Commit once per issue per repository, with the issue title as the commit message. Amend that commit until it is pushed.
4. Push core and wait for its CI to pass and publish its snapshot. Then push the next repository in the order, and wait again.
5. Close the issue when the CI of every affected repository is green.
6. Start the release workflow of each repository in the same order, each after the previous one has finished.
7. Deploy the released chart to qa and run the smoke test.
8. Move every project to the newly released plugin versions.

These rules live in the project's documentation. The agent read them at the start of each session and did not have to be told the order.

---

# CI in numbers

| Repository | Snapshot runs | Release runs | Median snapshot run | Median release run |
|---|---|---|---|---|
| core | 23 | 7 | 3.0 min | 3.1 min |
| svc | 15 | 9 | 7.2 min | 6.5 min |
| cli | 12 | 7 | 2.0 min | 1.1 min |
| ide | 8 | 5 | 1.2 min | 1.2 min |
| ops | 8 | 7 | 0.6 min | 0.7 min |
| **Total** | **66** | **35** | | |

1. 91 of the 101 runs were green on the first attempt.
2. All 101 runs together took about six hours of runner time on one self-hosted runner.
3. 55 snapshot runs were started by a push and 11 by hand, for example when a change touched only files that the workflow's path filter ignores.

| Day | Snapshot runs | Release runs | Not green on the first attempt |
|---|---|---|---|
| Wed 2 Dec | 5 | 0 | 0 |
| Thu 3 Dec | 9 | 7 | 3 |
| Fri 4 Dec | 9 | 9 | 0 |
| Sat 5 Dec | 13 | 4 | 0 |
| Sun 6 Dec | 16 | 10 | 4 |
| Mon 7 Dec | 14 | 5 | 3 |

---

# The seven release cycles

| Cycle | When | Repositories released | Time | Chart on QA | Shipped |
|---|---|---|---|---|---|
| 1 | Thu 21:10 to 21:54 | core, ide, svc, ops, cli | 45 min | 0.2.63 | Web-page grammar (#623) |
| 2 | Fri 14:20 to 14:33 | core, ide, svc, ops, cli | 13 min | 0.2.64 | #98, #147, #295, #57 |
| 3 | Fri 16:37 to 16:49 | core, svc, ops, cli | 13 min | 0.2.65 | Suite tag fix (#591) |
| 4 | Sun 00:42 to 00:54 | core, svc, ops, cli | 12 min | 0.2.66 | Markdown grammar and converters (#624, #44, #482) |
| 5 | Mon 00:41 to 00:54 | core, ide, svc, ops, cli | 14 min | 0.2.67 | Editor fixes, spec swap, Darmok (#625, #628, #627, #630) |
| 6 | Mon 02:04 to 02:11 | core, ide, svc, ops, cli | 7 min | 0.2.68 | Markdown in the graph library (#626) |
| 7 | Mon 22:48 to 23:00 | core, ide, svc, ops, cli | 13 min | 0.2.69 | AsciiDoc removed (#632) |

1. Each cycle released every changed artefact one version up. Over the week the UML service went from 1.53 to 1.59, the Maven plugin from 1.61 to 1.68 and the chart from 0.2.62 to 0.2.69.
2. Every QA deploy passed its smoke test and no release was rolled back. One release carried a regression: cycle 4 shipped the `{ }` mapping change from #482, which was found the next evening and fixed in cycle 5.
3. The first cycle took 45 minutes because the svc release failed twice. From the second cycle on, the agent started each release as soon as the previous one finished, and Farhan's whole input was one line such as "run the release process on everything (core, ide, svc, ops, cli) and then do a deploy to qa".
4. After the last deploy the agent checked the two facts that define the cutover: on QA `/asciidoctor` returned 404 and `/markdown` returned 200.

---

# Every run that was not green on the first attempt

| When | Run | What happened | Cause |
|---|---|---|---|
| Thu 19:44 | core snapshot, cancelled | The run for a push was slow to appear, so the agent started one by hand and then cancelled it as a duplicate when the first one showed up | Impatience with a delay on GitHub's side |
| Thu 21:16 and 21:30 | svc release, failed twice | The image push to the container registry was refused | The registry had reached its storage limit. The release no longer pushes images there |
| Mon 01:56 | cli snapshot, second attempt | cli was pushed while the svc run was still using the int environment | The command that watched the svc run had exited early, and the agent took that as completion |
| Mon 01:56 | ide snapshot, second attempt | A download from the artefact repository failed | Load on the home server. Farhan re-ran it |
| Mon 02:14 | svc and cli snapshot, failed | Plugin version bumps were pushed to all repositories at once | Two integration-test runs collided in int. The runs were left red and replaced by the next evening's pushes |
| Mon 22:05 | core snapshot, second attempt | The run sat in the queue for 27 minutes while the runner was idle | Unknown, on GitHub's side. Cancel and re-run fixed it |
| Mon 23:03 | svc and cli snapshot, second attempt | Plugin version bumps were pushed to all repositories at once, again | The same collision. One svc integration test failed while cli's tests were running, then cli hung when svc scaled int down |

None of the ten was caused by the migrated code. Five of them have one cause: int is shared, so two repositories must not run their integration tests at the same time. The rule already said so for code changes. After Monday it also says so for pushes that change no code.

---

# Environment problems during local work

CI was not where the time went. The dev environment was.

| Problem | How it showed | Cost |
|---|---|---|
| dev had been deployed from a chart published before the new `/markdown` route existed | Integration tests retried for 60 seconds each until Farhan asked why the build took so long | 45 min |
| dev was scaled to zero by the build that ran before | A conversion goal waited five minutes for a service and then failed. This happened three times | about 25 min |
| A pod kept running the old image because the tag had not changed | One 20-minute round trip tested the old code | about 20 min |
| A service the Maven plugin waits for was not enabled on dev | Five-minute wait, then failure | about 10 min |

All four are the same kind of problem. The agent assumed what the environment was running and found out by timeout, or was asked by Farhan why it was taking so long. [The recipe](recipe) adds a ten-second check before any long run against a cluster.

---

# Rules that changed during the week

The process documentation was corrected four times, each time on the day the gap was found.

1. Wednesday: the build order now puts ops between svc and cli, because ops publishes the chart that cli's tests deploy.
2. Friday: specs can be pushed at any time because the repository has no CI, and an issue is closed only after every affected repository's CI has passed.
3. Saturday: new feature code is written directly in the session unless Farhan asks for Darmok to do it.
4. Monday: pushes that change no code still wait for one green CI at a time. Only ide may run alongside, because its CI does not touch int.
