# InfraLens

**Explainable infrastructure incident intelligence for a small application stack.**

InfraLens watches a simulated website, API, and database. When those services fail together, it stores the evidence, groups the related alerts into **one incident**, ranks where the failure most likely started, and shows the checks an operator should run.

Java makes those decisions from metrics, timestamps, and a dependency map. This README is the build contract: the architecture, the database, and the rules below stay as written once implementation starts.

## The problem

The website calls the API. The API calls the database.

1. Database memory stays critically high.
2. The API starts timing out.
3. The website starts returning errors.

Three alerts appear. They are one failure moving along the dependency chain. InfraLens answers: which alerts belong together, which service should be investigated first, and which checks to run.

## Demo

The catalog is fixed:

| Server | Service | Depends on |
| --- | --- | --- |
| WEB-01 | Website | API |
| API-01 | API | Database |
| DB-01 | Database | — |

All three run in `production`. Each service runs on exactly one server. A server may host more than one service later; host metrics still belong to the server, so CPU is never copied onto every service.

Press **Replay**. The demo clears previous telemetry and incidents, loads the scripted timeline, and runs the same pipeline the live path uses.

| Time | What is stored |
| --- | --- |
| Start | Healthy host and service samples. |
| 10:02 | Deployment of the API, version recorded. |
| 10:04 | Database memory above the critical line for three samples. One open memory event on DB-01. |
| 10:06 | API response time above the critical line. One open response-time event on the API. |
| 10:07 | Website error rate above the critical line. One open error-rate event on the Website. |
| Result | One incident. Rank 1 is the Database service. The API deployment is written into that rationale as context. |

The incident header shows **3 events, 1 incident**. The Database page already shows blast radius before the failure: API and Website sit downstream.

## Fixed product decisions

These choices keep the code and the database aligned. They are part of the design, not leftovers.

| Decision | What the build uses |
| --- | --- |
| Grain of a failure | A **service**. Servers hold host resources. Dependencies connect services. |
| One service | Runs on one server (`services.server_id` is required). |
| Host signals | `cpu`, `memory`, `disk`, `network` are events on a server. |
| Service signals | `response_time`, `error_rate` are events on a service. |
| Ongoing condition | At most one **open** event per subject and signal. Further bad samples do not insert new rows. |
| An event | Belongs to at most one incident. The link is `events.incident_id`. |
| Two different scores | **Resource risk** describes a server’s CPU, memory, disk, and network. **Cause score** ranks services inside one incident. |
| Deployments | Facts about a service release. They explain the timeline. They do not add cause-score points. |
| Checklists | Seeded **playbooks** keyed by signal. The incident page reads them. They are not copied onto each incident. |
| Replay | Rebuilds telemetry, deployments, events, and incidents. It leaves servers, services, dependencies, and playbooks in place. |
| Identifiers | `bigint identity` primary keys. Inserts stay ordered and indexes stay small. |
| Time | `timestamptz`, stored in UTC. |
| Auth and AI | Out of this version. An explanation is the rationale already stored on each cause. |

## Architecture

Four layers. Each layer has one direction of calls.

```text
React
  → web          HTTP, request validation, JSON
    → app        one use case per action
      → domain   detection, graph, correlation, ranking, resource risk
      → db       JPA repositories and entities
        → PostgreSQL
```

| Layer | May do | May not do |
| --- | --- | --- |
| `web` | Accept HTTP, return DTOs | Compute risk, walk the graph, or write SQL |
| `app` | Load rows, call domain, save results, run inside one transaction | Hide rules inside controllers or entities |
| `domain` | Pure Java over plain inputs | Import Spring, JPA, or HTTP |
| `db` | Map tables and run queries | Decide that events form an incident |

Package layout:

```text
com.infralens
├── domain
│   ├── ThresholdDetector
│   ├── DependencyGraph
│   ├── IncidentCorrelator
│   ├── CauseRanker
│   └── ResourceRisk
├── app
│   ├── IngestSamples
│   ├── ReplayScenario
│   ├── QueryCatalog
│   └── QueryIncidents
├── web
└── db
```

`domain` is what JUnit runs, with numbers in the test and no database. `app` is what a later integration test runs against PostgreSQL.

### Pipeline

```text
samples and deployments are saved
        │
        ▼
ThresholdDetector opens or resolves events
        │
        ▼
IncidentCorrelator groups unassigned open events
        │
        ▼
CauseRanker writes ordered causes and rationales
        │
        ▼
readers return catalog, blast radius, and incidents
```

Detection does not create incidents. Correlation does not invent samples. Ranking does not insert events. The React UI renders the API result.

```mermaid
sequenceDiagram
  participant UI as React
  participant App as ReplayScenario
  participant Domain as Domain engines
  participant DB as PostgreSQL

  UI->>App: POST /api/demo/replay
  App->>DB: Replace telemetry, deployments, events, incidents
  App->>Domain: Detect, correlate, rank
  Domain-->>App: Events, one incident, ordered causes
  App->>DB: Save that result
  App-->>UI: Incident JSON
```

## Database

Nine tables. The shape follows the writes and the reads, so the dashboard and the correlator hit indexes instead of scanning history.

```text
servers 1 ── * services 1 ── * service_dependencies
   │                │
   │                ├── * service_metric_samples
   │                ├── * deployments
   │                └── * incident_causes
   │
   └── * server_metric_samples

incidents 1 ── * events
incidents 1 ── * incident_causes

playbooks   (signal, step) reference data
```

### `servers`

| Column | Type | Rules |
| --- | --- | --- |
| `id` | `bigint` identity | Primary key |
| `name` | `text` | Unique. Example: `DB-01` |
| `hostname` | `text` | Unique |
| `environment` | `text` | `production` or `staging` |
| `created_at` | `timestamptz` | Default `now()` |

Health is computed from the latest sample and open events. It is not stored, so a status column cannot drift from the evidence.

### `services`

| Column | Type | Rules |
| --- | --- | --- |
| `id` | `bigint` identity | Primary key |
| `server_id` | `bigint` | Not null, foreign key to `servers` |
| `name` | `text` | Unique. Example: `Database` |
| `created_at` | `timestamptz` | Default `now()` |

Index: `services (server_id)`.

A host event applies to every service on that server. In the demo that set has one service.

### `service_dependencies`

An edge means **the dependent service calls the dependency**.

Website → API → Database is stored as two rows: Website depends on API, API depends on Database.

| Column | Type | Rules |
| --- | --- | --- |
| `dependent_service_id` | `bigint` | Foreign key to `services` |
| `dependency_service_id` | `bigint` | Foreign key to `services` |

Primary key is the pair. A check constraint rejects a service depending on itself. Index: `service_dependencies (dependency_service_id)` so blast radius can find callers without a sequential scan.

Blast radius of a service is the set of dependents reached by walking incoming edges (breadth-first). Cycles are rejected in `app` when an edge is saved. The table does not try to express a cycle check in SQL.

### `server_metric_samples`

Append-only host readings.

| Column | Type | Rules |
| --- | --- | --- |
| `id` | `bigint` identity | Primary key |
| `server_id` | `bigint` | Not null, foreign key |
| `recorded_at` | `timestamptz` | Not null |
| `cpu_percent` | `numeric(5,2)` | 0–100 |
| `memory_percent` | `numeric(5,2)` | 0–100 |
| `disk_percent` | `numeric(5,2)` | 0–100 |
| `network_percent` | `numeric(5,2)` | 0–100 |

Unique `(server_id, recorded_at)`. That index serves “latest sample per server” and “last three samples for this server”.

### `service_metric_samples`

Append-only application readings. Latency and error rate stay here because they describe the service, not the machine.

| Column | Type | Rules |
| --- | --- | --- |
| `id` | `bigint` identity | Primary key |
| `service_id` | `bigint` | Not null, foreign key |
| `recorded_at` | `timestamptz` | Not null |
| `response_time_ms` | `integer` | ≥ 0 |
| `error_rate_percent` | `numeric(5,2)` | 0–100 |

Unique `(service_id, recorded_at)`.

### `deployments`

| Column | Type | Rules |
| --- | --- | --- |
| `id` | `bigint` identity | Primary key |
| `service_id` | `bigint` | Not null, foreign key |
| `version` | `text` | Not null |
| `deployed_at` | `timestamptz` | Not null |

Index: `deployments (service_id, deployed_at desc)`.

### `incidents`

| Column | Type | Rules |
| --- | --- | --- |
| `id` | `bigint` identity | Primary key |
| `title` | `text` | Not null |
| `status` | `text` | `open`, `acknowledged`, or `resolved` |
| `resource_risk` | `numeric(5,2)` | 0–100. Resource risk of the rank-1 service’s server at open time |
| `opened_at` | `timestamptz` | Not null |
| `acknowledged_at` | `timestamptz` | Null until acknowledged |
| `resolved_at` | `timestamptz` | Null until resolved |

Index: `incidents (status, opened_at desc)`.

### `events`

One open condition. Evidence is numeric, so the UI and the ranker do not parse sentences.

| Column | Type | Rules |
| --- | --- | --- |
| `id` | `bigint` identity | Primary key |
| `server_id` | `bigint` | Null when the event is about a service |
| `service_id` | `bigint` | Null when the event is about a server |
| `signal` | `text` | See the check below |
| `severity` | `text` | `warning` or `critical` |
| `observed_value` | `numeric(10,2)` | The reading that opened the event |
| `threshold` | `numeric(10,2)` | The line that was crossed |
| `triggered_at` | `timestamptz` | Not null |
| `resolved_at` | `timestamptz` | Null while the condition is open |
| `incident_id` | `bigint` | Null until correlation assigns it. Foreign key to `incidents` |

Exactly one of `server_id` and `service_id` is set.

`signal` must match the subject:

- Server: `cpu`, `memory`, `disk`, `network`
- Service: `response_time`, `error_rate`

Indexes:

- Unique partial index on `(server_id, signal)` where `resolved_at` is null and `server_id` is not null
- Unique partial index on `(service_id, signal)` where `resolved_at` is null and `service_id` is not null
- Partial index on `(triggered_at)` where `incident_id` is null and `resolved_at` is null (the correlator’s queue)
- Index on `(incident_id)` where `incident_id` is not null

### `incident_causes`

Ordered suspects for one incident. Rank 1 is the service the UI names first.

| Column | Type | Rules |
| --- | --- | --- |
| `incident_id` | `bigint` | Foreign key, part of the primary key |
| `service_id` | `bigint` | Foreign key, part of the primary key |
| `rank` | `smallint` | ≥ 1. Unique per incident |
| `score` | `numeric(5,2)` | 0–100 cause score |
| `rationale` | `text` | Evidence sentence, including a deployment when one falls in the window |

### `playbooks`

| Column | Type | Rules |
| --- | --- | --- |
| `signal` | `text` | Part of the primary key |
| `step_number` | `smallint` | ≥ 1. Part of the primary key |
| `instruction` | `text` | Not null |

Seeded by the first Flyway migration. The incident checklist is the distinct playbook steps for the signals of that incident’s events, ordered by signal and step.

| Signal | Steps |
| --- | --- |
| `memory` | Inspect memory on the host. For a database, inspect slow queries and cache use. |
| `cpu` | Identify the work consuming CPU on that host. |
| `disk` | Free space or expand storage. |
| `network` | Check traffic on that host and the path to its dependency. |
| `response_time` | Check the connection pool and the latency of the service it depends on. |
| `error_rate` | Confirm whether the upstream service has recovered. |

## Domain rules

Constants live in `domain`, next to the tests that lock them.

### Detection

A signal opens an event when it stays at or beyond the threshold for **three consecutive samples**. Severity is `critical` when the critical line is crossed, otherwise `warning`. When three later samples fall below the warning line, the open event gets a `resolved_at`.

| Signal | Warning | Critical |
| --- | --- | --- |
| CPU, memory, network | 85% | 90% |
| Disk | 80% | 90% |
| Response time | 1000 ms | 2000 ms |
| Error rate | 5% | 10% |

### Resource risk

Computed from the latest server sample. Percents are already 0–100.

`resource_risk = 0.35×cpu + 0.30×memory + 0.20×disk + 0.15×network`

The dashboard shows this per server. `incidents.resource_risk` stores the value for the rank-1 service’s server at the moment the incident is opened.

### Correlation

Unassigned open events become one incident when:

- their trigger times differ by at most **10 minutes**, and
- the services they touch lie in one connected component of the dependency graph, treating edges as undirected for grouping.

A server event touches every service on that server. Events outside that component stay for a separate incident.

### Cause score

For each touched service the ranker computes a 0–100 score:

`cause_score = 0.50×time_rank + 0.30×upstream_rank + 0.20×resource_risk`

- `time_rank` is 100 for the earliest touched service and decreases by order of first event.
- `upstream_rank` is higher when other touched services depend on this one, and lower for a downstream caller that only failed after its dependency.
- `resource_risk` is that service’s server risk at its first event.

Highest score is rank 1. Ties break toward the earlier service, then the lower service id. The rationale states the first event time, the signal and observed value, who depends on this service, and the API deployment when `deployed_at` falls in the 10-minute window before that service’s first event.

## API

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/servers` | Servers with latest resource risk and derived health |
| `GET` | `/api/services` | Services and their server |
| `GET` | `/api/services/{id}/blast-radius` | Downstream services |
| `POST` | `/api/demo/replay` | Rebuild the scripted outage and return the incident |
| `GET` | `/api/incidents` | Incidents, newest open first |
| `GET` | `/api/incidents/{id}` | Events, ranked causes, playbook steps, event count |
| `POST` | `/api/incidents/{id}/acknowledge` | Set status and `acknowledged_at` |
| `POST` | `/api/incidents/{id}/resolve` | Set status and `resolved_at` |
| `GET` | `/actuator/health` | Process and database health |

Derived health for a server: `critical` if it has a critical open event or any service on it does; `warning` for a warning-level open event; otherwise `healthy`.

## Screens

| Screen | Reads |
| --- | --- |
| Overview | `GET /api/servers`, `GET /api/incidents` |
| Service | Blast radius, latest service samples |
| Incident | `GET /api/incidents/{id}` and Replay |

Charts read sample history from the server and service endpoints added with those screens: `GET /api/servers/{id}/samples` and `GET /api/services/{id}/samples`, limited to the latest points the chart needs. Those two reads use the unique time indexes. They do not change the table design.

## Testing and delivery

| Piece | Contract |
| --- | --- |
| JUnit on `domain` | Three high memory samples open one event. A fourth high sample keeps that same open event. Three connected events in a 10-minute window become one incident with Database at rank 1. A healthy timeline produces no incident. |
| Integration | Replay against PostgreSQL, then read the incident back. |
| GitHub Actions | On each push to `main`: `mvn test`, then the frontend production build. |
| Docker Compose | PostgreSQL, the API, and the UI. |
| Actuator | `/actuator/health` includes the database. |
| Secrets | `DB_PASSWORD` comes from the environment. |

```text
infralens/
├── backend/
├── frontend/
├── docker-compose.yml
├── .github/workflows/ci.yml
└── README.md
```

Once the application is in the repo:

```bash
docker compose up --build
```

Open the dashboard and press Replay. Domain tests:

```bash
cd backend
mvn test
```

## Build order

| Step | Delivered |
| --- | --- |
| 1 | Flyway migration for the nine tables, checks, indexes, and playbook seed. Spring Boot wired to PostgreSQL. |
| 2 | Catalog: servers, services, dependencies, blast radius. |
| 3 | Samples, deployments, and `ThresholdDetector` with its tests. |
| 4 | Correlation, cause ranking, and their tests. |
| 5 | Replay use case and incident queries. |
| 6 | React screens. |
| 7 | Docker Compose, GitHub Actions, Actuator. |

Each step ends in a commit that matches one of those boundaries.

## What this version includes

Simulated production data, a repeatable replay, dependency-aware grouping, a ranked starting point with a written rationale, resource risk, playbooks, automated tests around the engines, and a one-command run.

Collectors for real machines, more than one server per service, users, comments, and a language-model rewrite can wait. They are outside this schema on purpose, so the tables above do not grow speculative columns.

## Status

The architecture and database in this README are the version to build. Application code follows the build order.
