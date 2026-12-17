# Development and Operations · Workshop results

**Danylo Sakovskyi** · Krakow University of Economics

[Source code](https://github.com/dansak19/task-app-Danylo-Sakovskyi) · [Bandit reports and API documentation](https://dansak19.github.io/task-app-Danylo-Sakovskyi/) · [Successful CI and publication run](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49905579969)

The workshop covers 29 additional exercises across 15 meetings. Meeting 2 establishes the test pipeline used in later exercises. The application uses two Flask services. The API accepts tasks and asks the normalizer to clean each title.

## Meetings 1–3 · Continuous integration and delivery

| Meeting and slides | Implementation and result | Evidence |
| --- | --- | --- |
| 1 · 19–25 | The greeting app runs three tests. An unavailable dependency stopped installation. Restoring the requirements fixed the run. The job has a five-minute timeout and a required `test` check. | [Repository](https://github.com/dansak19/devops-lesson-1-Danlyo-Sakovskyi) · [Failed install](https://github.com/dansak19/devops-lesson-1-Danlyo-Sakovskyi/actions/runs/49899565540) · [Rule](https://github.com/dansak19/devops-lesson-1-Danlyo-Sakovskyi/rules/29735705) |
| 1 · 24 | The first job saved a pip cache in 7 seconds. A second successful job restored it and took 8 seconds. These timings show no speedup. | [First job](https://github.com/dansak19/devops-lesson-1-Danlyo-Sakovskyi/actions/runs/49899443951/job/153781960064) · [Cache hit](https://github.com/dansak19/devops-lesson-1-Danlyo-Sakovskyi/actions/runs/49899727810/job/153783006388) · [Inline review](https://github.com/dansak19/devops-lesson-1-Danlyo-Sakovskyi/pull/1#discussion_r4952885861) |
| 2 · 22–52 | Each service runs on Python 3.12. An incorrect status assertion failed one job. Both test reports remained available. After the fix, both jobs also produced Bandit HTML reports. | [Failed assertion](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49899686918) · [Restored run](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49900227250) |
| 3 · 34–40 | pdoc builds both module references. An open PR skips deployment. A push to `main` publishes the reports and documentation when the commit SHA matches a merged PR. | [PR run](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49900487504) · [Deployment](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49901215491) · [Site](https://dansak19.github.io/task-app-Danylo-Sakovskyi/) |

## Meetings 4–7 · Containers and repository rules

| Meeting and slides | Implementation and result | Evidence |
| --- | --- | --- |
| 4 · 39–40 | Both initial images contained tests and bytecode. The two `.dockerignore` files excluded them. Both containers ran as `appuser` with UID 10001. | [Dockerfiles and ignore files](https://github.com/dansak19/task-app-Danylo-Sakovskyi/pull/3/files) · [Build checks](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49901081204) |
| 5 · 33–34 | Compose waits for a healthy normalizer. Port 5999 caused a fallback to the original title and failed the smoke test. Port 5001 returned `Buy milk` with `normalized: true`. Both runs removed the stack. | [Compose](compose.yaml) · [Wrong port](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49901456753/job/153789341067) · [Recovery](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49901827084/job/153790690717) |
| 6 · 25–34 | The required `checks_passed` job combines tests, builds and scans. PR #9 deliberately expects HTTP 418 from a healthy endpoint that returns 200. It remains open and blocked as the negative test case. | [PR #9](https://github.com/dansak19/task-app-Danylo-Sakovskyi/pull/9) · [Failed check](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49903600272/job/153798142445) · [Passing check](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49901827084/job/153791365351) |
| 6 · 29–34 | The workflow pins actions to release SHAs. Trivy flagged vulnerable system packages in the base image. Updated packages passed the scan. Publishing to GHCR also requires the smoke test. | [Workflow](.github/workflows/ci.yml) · [Scan findings](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49901456753/job/153789610409) · [Publication](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49905579969) |
| 7 · 23–40 | CODEOWNERS covers both services and `.github`. The two-service PR had no self-review request. The temporary owner-review requirement blocked the Dependabot PR pending review. After the experiment, the requirement was turned off. | [CODEOWNERS](.github/CODEOWNERS) · [Two-service PR](https://github.com/dansak19/task-app-Danylo-Sakovskyi/pull/6) · [Ruleset](https://github.com/dansak19/task-app-Danylo-Sakovskyi/rules/29736579) |
| 7 · 36–38 | Dependabot updated both Dockerfile digests while keeping Python 3.12-slim. The change passed tests and image scans before merging. | [Schedule](.github/dependabot.yml) · [Digest update](https://github.com/dansak19/task-app-Danylo-Sakovskyi/pull/7) |

## Meeting 8 · Git history

The private Git exercise covers a conflicting backport and a rejected `--force-with-lease` push (slides 47–49). The release branch received the selected change. After the stale lease was rejected, the missing change was replayed before the successful retry. A separate report contains the verification results.

## Meetings 9–13 · Monitoring, Terraform and Kubernetes

| Meeting and slides | Implementation and result | Evidence |
| --- | --- | --- |
| 9 · 35–37 | Prometheus checked the `/tasks` error rate every five seconds. Sustained HTTP 400 responses moved the alert from pending to firing after 30 seconds. Grafana displayed request rates for `/health` and `/tasks`. | [Alert rule](prometheus/alerts.yml) · [Dashboard](grafana/dashboards/tasks.json) · [Run](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49902451193) · [Screenshots](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49902451193/artifacts/17047558703) |
| 10 · 29–31 | Terraform restarted the stopped dev normalizer and recreated the removed staging API. Normalization recovered. The lab removed its six resources after verification. | [Configuration](terraform/main.tf) · [Drift and recovery](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49902271573) |
| 10 · 29–31 | Three independent plans showed an in-place restart policy update and replacements for the environment and port changes. Each edit was reverted before the next plan. The final plan showed zero changes. | [Plan output](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49902271573/job/153792311332) |
| 11 · 35–36 | An unavailable image produced a pull failure. Restoring the local tag returned the Pod to Ready. The live YAML includes a UID, node assignment, defaults and status. | [Submitted Pod](kubernetes/tasks-api-pod.yaml) · [Live YAML](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49902632743/artifacts/17048013819) · [Cluster rebuild](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49903997362) |
| 12 · 35–36 | A mismatched selector left the Service without endpoints and port forwarding timed out. Repair restored requests. Owner references linked the Deployment to the ReplicaSet and its three Pods, and the Service to its EndpointSlice. | [Workloads](https://github.com/dansak19/task-app-Danylo-Sakovskyi/pull/12/files) · [Runtime checks](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49902632743) |
| 13 · 30–31 | The invalid readiness path returned 404 and the new Pod stayed Running at 0/1. A separate missing Secret caused `CreateContainerConfigError`. The API recovered after each configuration was restored. | [Configuration](https://github.com/dansak19/task-app-Danylo-Sakovskyi/pull/13/files) · [Events and recovery](https://github.com/dansak19/task-app-Danylo-Sakovskyi/actions/runs/49902632743/job/153793641943) |

## Meetings 14–15 · Scaling and Helm

Both repositories use the [course template](https://github.com/kubino148/tasks-app-reference). Each verification workflow used a dedicated kind cluster on a GitHub-hosted runner and removed it on exit.

| Meeting and slides | Implementation and result | Evidence |
| --- | --- | --- |
| 14 · 28–29 | A request and limit of 100 CPUs left the Pod Pending. The normalizer scaled to six Pods, three on each worker, then returned to three. Under load the API autoscaler moved from three to five replicas and back. | [Scaling branch](https://github.com/dansak19/tasks-app-m14-Danylo-Sakovskyi/tree/scaling) · [Scheduler and HPA run](https://github.com/dansak19/tasks-app-m14-Danylo-Sakovskyi/actions/runs/49902013329) |
| 15 · 30–34 | Revision 3 timed out on a missing image. Revision 4 restored revision 2. Revision 6 applied the small profile with one replica per service. Rendering defaults returned 0 and `kubectl diff` returned 1 for the replica and resource differences. | [Helm branch](https://github.com/dansak19/tasks-app-m15-Danylo-Sakovskyi/tree/helm) · [Small profile](https://github.com/dansak19/tasks-app-m15-Danylo-Sakovskyi/blob/helm/helm/tasks-app/values-small.yaml) · [History and diff](https://github.com/dansak19/tasks-app-m15-Danylo-Sakovskyi/actions/runs/49901254756) |
