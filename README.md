# InfraLens

**Explainable infrastructure incident intelligence for a small application stack.**

InfraLens watches a simulated three-service system (website, API, and database). When several things break at once, it groups the related alerts into **one incident**, ranks the most likely starting point, and lists the checks an operator should run. Java makes those decisions from metrics, timestamps, and a dependency map. The data is simulated so the same outage can be replayed in a demo.

This repository describes the **final product scope**: monitoring, incident correlation, basic automated tests, and a small DevOps setup (Docker Compose, GitHub Actions, and a health check).

## The problem

A company runs a website that calls an API, and that API calls a database.

1. The database runs out of memory.
2. The API starts timing out.
3. The website starts returning errors.

A basic monitor raises **three separate alerts**. An operator can waste time treating them as three failures. The useful question is: *are these connected, and where did it start?*

InfraLens answers that for this small stack. It is a learning prototype, not a replacement for Datadog, Grafana, Dell OpenManage, or HPE OpsRamp.

## What you can show

Press **Replay** and walk through one outage:

1. All three servers look healthy.
2. A deploy marker is recorded for the API (a change happened around this time).
3. Database memory stays critically high. InfraLens stores a database event.
4. API timeouts rise. InfraLens stores an API event.
5. Website errors rise. InfraLens stores a website event.
6. Correlation files **one incident** and links all three events to it.
7. Ranking puts the **database first**, because it went bad earliest and the other services depend on it. The API deploy is context, not an automatic blame.
8. The screen shows the evidence timeline, a risk score, and a short checklist (memory, slow queries, connection pool, then confirm the website recovers).

The headline number on the incident is **3 events → 1 incident**.

Before the failure, the database page already shows **blast radius**: if this service is sick, the API and the website are downstream.

## Product features

| Area | What it does |
| --- | --- |
| Infrastructure registry | Servers, the service running on each server, and which service depends on which |
| Metrics | Periodic CPU, memory, disk, network, response time, and error rate |
| Anomaly detection | A rule such as “memory above 90% for three readings in a row” creates an event |
| Dependency map | Directed links, for example website → API → database |
| Blast radius | Lists services that sit downstream of a chosen service |
| Alert correlation | Events in a short time window, on connected services, become one incident |
| Root-cause ranking | Orders candidates by time, dependency direction, and how strong the metric evidence is |
| Deploy marker | Records that a service was deployed, so the timeline can say whether trouble started after a change |
| Recommendations | A checklist chosen from the event type |
| Replay | One saved scenario that produces the same incident every time |
| Incident record | Status, risk score, suspected starting service, and the events that belong to it |

Optional later: an AI layer that only rewrites the Java findings into a paragraph. The ranking still comes from Java. The first build does not need an API key.

## How the system is put together

```mermaid
flowchart TB
  subgraph laptop [What runs on your machine]
    UI[React dashboard]
    API[Spring Boot API]
    SIM[Simulator and replay]
    ENG[Detection correlation and ranking]
    DB[(PostgreSQL)]
  end

  UI -->|HTTP JSON| API
  SIM --> API
  API --> ENG
  ENG --> DB
  API --> DB
```

**Browser.** Overview of server health, a metric chart, the dependency picture, an incident page, and the Replay button.

**API.** Spring Boot in layers:

| Layer | Job |
| --- | --- |
| Controller | Receives the HTTP request |
| Service | Rules, graph walk, correlation, ranking, recommendations |
| Repository | Reads and writes PostgreSQL |
| Entity | One class per table |
| DTO | The JSON sent to the UI |

**Database.** PostgreSQL stores the evidence so an incident can be explained later.

**Simulator.** A replay endpoint inserts the known timeline. A timer can also emit live-looking samples, but replay is what you use in an interview because you do not have to wait.

```mermaid
sequenceDiagram
  participant You
  participant UI as React
  participant API as SpringBoot
  participant DB as PostgreSQL

  You->>UI: Press Replay
  UI->>API: POST /api/demo/replay
  API->>DB: Save metrics events and deploy marker
  API->>API: Detect correlate and rank
  API->>DB: Save one incident
  API-->>UI: Incident JSON
  UI-->>You: 3 events 1 incident database first
```

## Data stored

| Table | Holds |
| --- | --- |
| `servers` | Name, hostname, environment, status |
| `services` | Application on a server |
| `service_dependencies` | Directed edge from one service to another |
| `metric_samples` | CPU, memory, disk, network, and related readings with a timestamp |
| `events` | A detected abnormal condition |
| `incidents` | The grouped problem, status, risk score, and top candidate service |
| `incident_events` | Which events belong to which incident |
| `change_markers` | A deploy or similar change on the timeline |
| `recommendations` | Checklist items attached to an incident |

Relationships use foreign keys. Timestamps use `timestamptz`. Ids exposed by the API are UUIDs. Common lookups are indexed (`server_id`, event time, incident status). Duplicate dependency edges are rejected.

## How the Java logic works

**Detection.** Configurable thresholds and consecutive bad readings. Repeated alerts for the same ongoing condition are not filed again.

**Risk score.** A weighted rule, not a trained model:

`risk = 0.35×CPU + 0.30×memory + 0.20×disk + 0.15×network`

Each input is already on a 0–100 scale. The result is a 0–100 score with a short reason.

**Dependencies.** Services are a directed graph stored as an adjacency list. Blast radius is a breadth-first walk of dependents.

**Correlation.** Two events join the same incident when they fall inside a time window (about 5–10 minutes in the demo) and their services are connected by the dependency graph.

**Ranking.** Candidates are ordered. Preference goes to the earliest abnormal event, on a service that others depend on, with stronger metric evidence, and timestamps that match the dependency direction (upstream first). The result is a ranked guess with evidence. It is not a claim of certainty.

**Recommendations.** Plain checklists, for example high memory → inspect memory and slow queries; API timeouts after a database event → check the connection pool; website errors → confirm recovery after the upstream service calms down.

## Demo topology

| Server | Service | Depends on |
| --- | --- | --- |
| WEB-01 | Website | API |
| API-01 | API | Database |
| DB-01 | Database | — |

Environment label: `production`. The same shape can later be tagged `dev` or `prod` without changing the engines.

## DevOps and testing

Both are part of the product, at a basic level.

| Piece | What a reader sees |
| --- | --- |
| JUnit tests | Fixed timelines. One test checks that three connected events become one incident and that the database is the top candidate. Another checks the threshold rule. |
| GitHub Actions | On each push to `main`, run `mvn test` and build the frontend. A green check is part of the project, not an extra. |
| Docker Compose | One command starts PostgreSQL, the API, and the UI. |
| Spring Boot Actuator | `/actuator/health` reports whether the API process and the database are up. |
| Secrets | The database password and any future API key come from environment variables. They are not committed. |

Kubernetes, a full Prometheus stack, and a paid cloud account are out of this version. Real collectors can replace the simulator later.

## Technology

| Part | Choice |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, Recharts |
| Backend | Java 21, Spring Boot |
| API style | REST, JSON |
| Database | PostgreSQL |
| Data access | Spring Data JPA, Hibernate |
| Schema changes | Flyway |
| Tests | JUnit 5, Mockito |
| Containers | Docker Compose |
| CI | GitHub Actions |
| Health | Spring Boot Actuator |

## Repository layout

```text
infralens/
├── backend/          Spring Boot API, engines, simulator, tests
├── frontend/         React dashboard
├── docker-compose.yml
├── .github/workflows/ci.yml
└── README.md
```

Planned commits stay small: schema, server APIs, metric ingestion, detection, correlation, ranking, dashboard, tests, then Compose and CI.

## API surface

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/servers` | List servers and current health |
| `GET` | `/api/services` | List services |
| `GET` | `/api/services/{id}/blast-radius` | Downstream services |
| `POST` | `/api/demo/replay` | Insert the saved outage and build the incident |
| `GET` | `/api/incidents` | List incidents |
| `GET` | `/api/incidents/{id}` | Evidence, ranking, checklist, event count |
| `GET` | `/actuator/health` | Process and database health |

## Intended way to run it

Once the application code is in this repository:

```bash
docker compose up --build
```

Then open the dashboard, press Replay, and open the incident. Backend tests:

```bash
cd backend
mvn test
```

The database password is supplied with an environment variable (`DB_PASSWORD`), not written into Git.

## What this project is honest about

- Servers are **simulated**. Nothing here is attached to a real data center.
- Correlation is **evidence and ranking**, not proof of cause.
- The risk score is a **weighted formula**.
- Commercial observability products already do monitoring, correlation, and incident workflows. InfraLens is a focused prototype you can run, test, and explain: dependency-aware alert grouping, blast radius, a deploy marker on the timeline, repeatable replay, automated tests, and a one-command demo.

## Build order

| Day | Delivered |
| --- | --- |
| 1 | Schema, Spring Boot, servers, services, dependencies, blast radius |
| 2 | Metrics, detection rules, replay timeline, detection tests |
| 3 | Correlation, ranking, deploy marker, recommendations, incident tests |
| 4 | React screens, Docker Compose, GitHub Actions, Actuator, this README kept in sync with the running demo |

## Status

**Product specification is in this README. Application modules are added in the order above.**

When a module lands, this page should match what `docker compose up` and Replay actually do.
