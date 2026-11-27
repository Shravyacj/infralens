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

InfraLens answers that for this small stack. It is a learning prototype of dependency-aware alert grouping, with a blast radius, a deploy marker, a repeatable replay, automated tests, and a one-command demo.

## What you can show

Press **Replay** and walk through one outage:

```mermaid
flowchart LR
  A[Healthy servers] --> B[API deploy recorded]
  B --> C[Database memory stays high]
  C --> D[API timeouts]
  D --> E[Website errors]
  E --> F[One incident]
  F --> G[Database ranked first]
```

1. All three servers look healthy.
2. A deploy marker is recorded for the API.
3. Database memory stays critically high. InfraLens stores a database event.
4. API timeouts rise. InfraLens stores an API event.
5. Website errors rise. InfraLens stores a website event.
6. Correlation files **one incident** and links all three events to it.
7. Ranking puts the **database first**, because it went bad earliest and the other services depend on it. The API deploy is context on the timeline.
8. The screen shows the evidence timeline, a risk score, and a short checklist.

The headline number on the incident is **3 events → 1 incident**.

Before the failure, the database page already shows **blast radius**: if this service is sick, the API and the website are downstream.

```mermaid
flowchart BT
  DB[Database]
  API[API]
  WEB[Website]
  WEB --> API --> DB
```

## Product features

| Area | What it does |
| --- | --- |
| Infrastructure registry | Servers, the service running on each server, and which service depends on which |
| Metrics | Periodic CPU, memory, disk, network, response time, and error rate |
| Anomaly detection | A rule such as “memory above 90% for three readings in a row” creates an event |
| Dependency map | Directed links, for example website → API → database |
| Blast radius | Lists services that sit downstream of a chosen service |
| Alert correlation | Events in a short time window, on connected services, become one incident |
| Root-cause ranking | Orders candidates by time, dependency direction, and metric evidence |
| Deploy marker | Records that a service was deployed, so the timeline can show a recent change |
| Recommendations | A checklist chosen from the event type |
| Replay | One saved scenario that produces the same incident every time |
| Incident record | Status, risk score, suspected starting service, and the events that belong to it |

An optional later AI layer only rewrites the Java findings into a paragraph. The ranking still comes from Java. The first build does not need an API key.

## How it is designed

The browser shows health, charts, the dependency picture, and the incident. Spring Boot receives the HTTP call, runs the rules, and reads PostgreSQL. The simulator only fills the same tables the rest of the pipeline uses.

```mermaid
flowchart TB
  subgraph client [Browser]
    UI[React dashboard]
  end

  subgraph app [Spring Boot]
    WEB[Controllers]
    SVC[Services]
    ENG[Detection, graph, correlation, ranking]
    REPO[Repositories]
  end

  DB[(PostgreSQL)]

  UI -->|HTTP JSON| WEB --> SVC
  SVC --> ENG
  SVC --> REPO --> DB
```

| Layer | Job |
| --- | --- |
| Controller | Receives the HTTP request and returns JSON |
| Service | Calls detection, the dependency walk, correlation, ranking, and recommendations |
| Repository | Reads and writes PostgreSQL |
| Entity | One class per table |
| DTO | The JSON sent to the UI |

Replay is the demo path. A timer can also emit live-looking samples. In an interview, Replay is the path to use, because the outage does not depend on waiting.

```mermaid
sequenceDiagram
  participant You
  participant UI as React
  participant API as SpringBoot
  participant DB as PostgreSQL

  You->>UI: Press Replay
  UI->>API: POST /api/demo/replay
  API->>DB: Save metrics, events, and deploy marker
  API->>API: Detect, correlate, and rank
  API->>DB: Save one incident
  API-->>UI: Incident JSON
  UI-->>You: 3 events, 1 incident, database first
```

### Processing path

Every sample follows the same path. Detection does not open incidents. Correlation does not invent metrics. Ranking writes an ordered starting point and a checklist.

```mermaid
flowchart TD
  IN[Metric sample or replay step] --> SAVE[Store the reading]
  SAVE --> DET{Three readings past the threshold?}
  DET -->|No| WAIT[Keep the server healthy]
  DET -->|Yes| EV[Open one event]
  EV --> CORR{Connected services inside the time window?}
  CORR -->|No| HOLD[Leave the event on its own]
  CORR -->|Yes| INC[File one incident]
  INC --> RANK[Rank the earliest upstream service]
  RANK --> REC[Attach the checklist]
  REC --> SHOW[Dashboard shows evidence and risk]
```

### Demo topology

| Server | Service | Depends on |
| --- | --- | --- |
| WEB-01 | Website | API |
| API-01 | API | Database |
| DB-01 | Database | — |

Environment label: `production`.

### Rules

**Detection.** A threshold plus consecutive bad readings opens one event. Further bad readings for that same condition do not open another event.

**Risk score.** A weighted rule:

`risk = 0.35×CPU + 0.30×memory + 0.20×disk + 0.15×network`

Each input is already on a 0–100 scale.

**Dependencies.** Services form a directed graph. Blast radius is a breadth-first walk of services that depend on the chosen one.

**Correlation.** Events join one incident when they fall inside about 5–10 minutes and their services are connected.

**Ranking.** Preference goes to the earliest abnormal event, on a service that others depend on, with stronger metric evidence. The result is an ordered guess with the readings that support it.

**Recommendations.** The checklist follows the event type: high memory, slow queries, connection pool, then confirm the website recovers.

## Database

PostgreSQL stores the catalog, the readings, and the incident so the explanation can be shown again later. Relationships use foreign keys. Timestamps use `timestamptz`. Ids exposed by the API are UUIDs. Lookups on server, event time, and incident status are indexed. Duplicate dependency edges are rejected.

```mermaid
erDiagram
  SERVERS ||--o{ SERVICES : hosts
  SERVERS ||--o{ METRIC_SAMPLES : records
  SERVERS ||--o{ EVENTS : raises
  SERVICES ||--o{ EVENTS : raises
  SERVICES ||--o{ SERVICE_DEPENDENCIES : dependent
  SERVICES ||--o{ SERVICE_DEPENDENCIES : dependency
  SERVICES ||--o{ CHANGE_MARKERS : deploys
  SERVICES ||--o{ INCIDENTS : top_candidate
  INCIDENTS ||--o{ INCIDENT_EVENTS : includes
  EVENTS ||--o{ INCIDENT_EVENTS : linked
  INCIDENTS ||--o{ RECOMMENDATIONS : suggests

  SERVERS {
    uuid id PK
    text name
    text hostname
    text environment
    text status
  }
  SERVICES {
    uuid id PK
    uuid server_id FK
    text name
  }
  SERVICE_DEPENDENCIES {
    uuid id PK
    uuid dependent_service_id FK
    uuid dependency_service_id FK
  }
  METRIC_SAMPLES {
    uuid id PK
    uuid server_id FK
    numeric cpu
    numeric memory
    numeric disk
    numeric network
    timestamptz recorded_at
  }
  EVENTS {
    uuid id PK
    uuid server_id FK
    uuid service_id FK
    text severity
    text description
    timestamptz triggered_at
  }
  CHANGE_MARKERS {
    uuid id PK
    uuid service_id FK
    text description
    timestamptz occurred_at
  }
  INCIDENTS {
    uuid id PK
    text status
    numeric risk_score
    uuid top_service_id FK
  }
  INCIDENT_EVENTS {
    uuid incident_id PK
    uuid event_id PK
  }
  RECOMMENDATIONS {
    uuid id PK
    uuid incident_id FK
    text instruction
  }
```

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

## DevOps and testing

| Piece | What a reader sees |
| --- | --- |
| JUnit tests | Fixed timelines. One test checks that three connected events become one incident and that the database is the top candidate. Another checks the threshold rule. |
| GitHub Actions | On each push to `main`, run `mvn test` and build the frontend. |
| Docker Compose | One command starts PostgreSQL, the API, and the UI. |
| Spring Boot Actuator | `/actuator/health` reports whether the API process and the database are up. |
| Secrets | The database password comes from `DB_PASSWORD`. It is not committed. |

```mermaid
flowchart LR
  DEV[Push to main] --> CI[GitHub Actions]
  CI --> TEST[mvn test]
  CI --> FE[Frontend build]
  RUN[docker compose up] --> PG[(PostgreSQL)]
  RUN --> API[Spring Boot]
  RUN --> UI[React]
  API --> PG
  UI --> API
```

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

## Run

Once the application code is in this repository:

```bash
docker compose up --build
```

Then open the dashboard, press Replay, and open the incident.

```bash
cd backend
mvn test
```

## Build order

| Day | Delivered |
| --- | --- |
| 1 | Schema, Spring Boot, servers, services, dependencies, blast radius |
| 2 | Metrics, detection rules, replay timeline, detection tests |
| 3 | Correlation, ranking, deploy marker, recommendations, incident tests |
| 4 | React screens, Docker Compose, GitHub Actions, Actuator |

## Status

The product scope and the diagrams in this README are the version to build. Application modules land in the order above.
