# Tasks app · Development and Operations

**[Workshop results for Meetings 1–15](DEMO.md)** · [Published reports and API documentation](https://dansak19.github.io/task-app-Danylo-Sakovskyi/) · [CI workflow](.github/workflows/ci.yml)

The application is based on the [course starter](https://github.com/kubino148/tasks-app). Two Flask services handle task creation and title formatting. The API stores tasks in process memory, so restarting it clears the list.

| Service | Local port | Role |
| --- | --- | --- |
| [tasks-api](services/tasks-api) | 5000 | Creates, lists, retrieves and deletes tasks. Exposes Prometheus metrics at `/metrics`. |
| [title-normalizer](services/title-normalizer) | 5001 | Handles `POST /invoke`, trims whitespace and capitalizes the first letter. |

## Run with Docker Compose

From the repository root, start the API and its normalizer. Compose waits for the normalizer health check.

```bash
docker compose up --build -d --wait tasks-api
curl -fsS http://localhost:5000/health
curl -fsS http://localhost:5000/tasks -H 'Content-Type: application/json' -d '{"title":"  buy   milk "}'
curl -fsS http://localhost:5000/tasks
```

A successful POST returns HTTP 201 with `"title": "Buy milk"` and `"normalized": true`. If the normalizer becomes unavailable, the API keeps the original title and returns `"normalized": false`. An empty title returns HTTP 400.

To include monitoring, run `docker compose up -d prometheus grafana`. Prometheus listens on port 9090 and Grafana on port 3000. Run `docker compose down` from the same directory to stop the stack.

## Tests and delivery

The [test workflow](.github/workflows/ci.yml) runs pytest and Bandit separately for each service. To run the unit tests locally with Python 3.12, use a separate virtual environment for each service. Run these commands from its directory.

```bash
python -m pip install -r requirements.txt
python -m pytest -q
```

The [required check](https://github.com/dansak19/task-app-Danylo-Sakovskyi/rules/29736579) combines tests, image builds and Trivy scans. [PR #9](https://github.com/dansak19/task-app-Danylo-Sakovskyi/pull/9) is the intentionally failing test case. Image publication on `main` also requires the Compose smoke test. GitHub Pages serves the Bandit reports and pdoc references after a verified merge.

## Infrastructure

- [Monitoring](prometheus) and [Grafana](grafana) collect and display HTTP metrics.
- [Terraform](terraform) defines dev and staging environments on a local Docker host.
- [Kubernetes](kubernetes) contains the single-Pod exercise, Deployments, Services and ConfigMap. The API Deployment reads `API_TOKEN` from the runtime Secret `tasks-api-token`.
- The [scaling exercise](https://github.com/dansak19/tasks-app-m14-Danylo-Sakovskyi/tree/scaling) and [Helm exercise](https://github.com/dansak19/tasks-app-m15-Danylo-Sakovskyi/tree/helm) use separate repositories.
