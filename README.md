# Job Application Tracker

[![CI](https://github.com/BayronRamirez26/job-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/BayronRamirez26/job-tracker/actions/workflows/ci.yml)

A microservices-based system for tracking job applications, built in **.NET 8** as a
hands-on study of microservices architecture, formal testing, and CI/CD.

> **Status:** Working end to end. Four .NET 8 services (**Applications**, **Users/Auth**, **AI**
> and a **YARP API gateway**) run with Docker Compose behind one entry point, with an **Angular**
> frontend and a **GitHub Actions** pipeline that builds and tests every service on each push.
> The AI service uses the **Claude API** to summarize job descriptions, extract structured fields,
> build a profile from a CV, score fit, and draft cover letters and tailored CVs.

---

## Architecture

The system is a **monorepo**: one repository holding all services under `services/`,
so the whole system can be cloned, built, and (eventually) orchestrated together with a
single `docker-compose.yml` and one CI/CD pipeline. Each service is independently
buildable (its own solution) and owns its own database.

### Clean Architecture (per service)

Source-code dependencies always point **inward**, toward the Domain. Inner layers know
nothing about outer layers.

```
        ┌───────────────────────────────────────────────┐
        │                     API                        │  controllers, Program.cs
        │              (Presentation layer)              │  (composition root), middleware
        └───────────────┬─────────────────┬──────────────┘
                        │ uses             │ wires up (DI only)
                        ▼                  ▼
        ┌──────────────────────┐   ┌──────────────────────┐
        │      Application      │   │    Infrastructure     │  EF Core, Npgsql,
        │  use cases, DTOs,     │◄──┤  repository impls,    │  migrations
        │  port interfaces,     │   │  external I/O         │
        │  validators           │   └──────────┬───────────┘
        └──────────┬───────────┘               │ uses
                   │ uses                       │
                   ▼                            ▼
        ┌───────────────────────────────────────────────┐
        │                    Domain                       │  entities, value objects,
        │      (entities, value objects, invariants)      │  enums; depends on nothing
        └───────────────────────────────────────────────┘
```

- **Domain**: entities, value objects, enums, invariants. No external dependencies.
- **Application**: use cases, DTOs, port interfaces (e.g. repositories), validation.
- **Infrastructure**: EF Core `DbContext`, repository implementations, migrations.
- **API**: controllers, middleware, Swagger, DI composition root.

The dependency-inversion trick: repository *interfaces* live in **Application** and are
*implemented* in **Infrastructure**, so business logic never references EF Core.

---

## Tech stack

| Concern        | Choice                                   |
| -------------- | ---------------------------------------- |
| Runtime        | ASP.NET Core (.NET 8), C#                |
| Persistence    | PostgreSQL (one database per service)    |
| ORM            | Entity Framework Core (Npgsql provider)  |
| Validation     | FluentValidation                         |
| Auth           | JWT (HS256), PBKDF2 password hashing     |
| AI             | Claude API (Anthropic), behind a provider-agnostic port |
| Frontend       | Angular, TypeScript, Tailwind CSS v4, Vitest |
| Testing        | xUnit, NSubstitute, Testcontainers       |
| Containers     | Docker / Docker Compose                  |
| API Gateway    | YARP                                     |
| CI/CD          | GitHub Actions (build + unit and integration tests) |

---

## Project structure

```
job-tracker/
├─ global.json                     # pins the .NET 8 SDK
├─ docker-compose.yml              # Phase 3: orchestrates the whole system
├─ services/
│  ├─ applications/                # Applications Service (Phase 1): CRUD; PostgreSQL
│  │  ├─ JobTracker.Applications.sln
│  │  ├─ Dockerfile · docker-compose.yml
│  │  ├─ src/    Domain · Application · Infrastructure · Api
│  │  └─ tests/  UnitTests · IntegrationTests
│  ├─ users/                       # Users/Auth Service (Phase 2): JWT auth; PostgreSQL
│  │  ├─ JobTracker.Users.sln
│  │  ├─ Dockerfile · docker-compose.yml
│  │  ├─ src/    Domain · Application · Infrastructure · Api
│  │  └─ tests/  UnitTests · IntegrationTests
│  └─ gateway/                     # API Gateway (Phase 3): YARP reverse proxy
│     ├─ JobTracker.Gateway.sln · Dockerfile
│     └─ src/JobTracker.Gateway/
```

---

## Getting started

**Prerequisites:** .NET 8 SDK, Docker Desktop (for PostgreSQL), git, and the EF Core CLI:

```
dotnet tool install --global dotnet-ef --version 8.0.10
```

All commands below are run from `services/applications/`.

**1. Start PostgreSQL**

```
docker compose up -d
```

Runs `postgres:16` on `localhost:5432` (database `applications`, user/password `postgres`/`postgres`, local dev only).

**2. Configure the connection string** (local dev value, stored in user-secrets, not committed)

```
dotnet user-secrets set "ConnectionStrings:ApplicationsDb" "Host=localhost;Port=5432;Database=applications;Username=postgres;Password=postgres" --project src/JobTracker.Applications.Api
```

**3. Apply the database migrations**

```
dotnet ef database update --project src/JobTracker.Applications.Infrastructure --startup-project src/JobTracker.Applications.Infrastructure
```

**4. Run the API**

```
dotnet run --project src/JobTracker.Applications.Api
```

Swagger UI is served in Development at `/swagger` (e.g. `http://localhost:5263/swagger`).

---

## API endpoints

Base route: `/api/job-applications`. Enums (`status`, `source`) are exchanged as strings
(e.g. `"Applied"`, `"LinkedIn"`). Errors are returned as RFC 7807 `ProblemDetails`.
Every route requires a JWT issued by the Users service, and each user only sees their own
applications.

| Verb   | Route                        | Success          | Errors    |
| ------ | ---------------------------- | ---------------- | --------- |
| GET    | `/api/job-applications`      | 200 (list)       | n/a       |
| GET    | `/api/job-applications/{id}` | 200              | 404       |
| POST   | `/api/job-applications`      | 201 + `Location` | 400       |
| PUT    | `/api/job-applications/{id}` | 200 (updated)    | 400, 404  |
| DELETE | `/api/job-applications/{id}` | 204              | 404       |

Interactive docs: **Swagger UI** at `/swagger` (Development environment).

---

## Users service (Phase 2)

The Users/Auth service uses the same Clean Architecture and runs from `services/users/` with
its **own** PostgreSQL on **port 5433** (`docker compose up -d` there). Alongside the Phase 1
setup steps, it needs its connection string and a JWT signing key in user-secrets:

```
dotnet user-secrets set "ConnectionStrings:UsersDb" "Host=localhost;Port=5433;Database=users;Username=postgres;Password=postgres" --project src/JobTracker.Users.Api
dotnet user-secrets set "Jwt:SigningKey" "<a long random dev key, 32+ chars>" --project src/JobTracker.Users.Api
```

Endpoints (JWT bearer; errors as RFC 7807 `ProblemDetails`):

| Verb | Route                  | Purpose                          | Success | Errors    |
| ---- | ---------------------- | -------------------------------- | ------- | --------- |
| POST | `/api/auth/register`   | create account                   | 201     | 400, 409  |
| POST | `/api/auth/login`      | exchange credentials for a token | 200     | 400, 401  |
| GET  | `/api/users/me`        | current user (**JWT required**)  | 200     | 401       |

Passwords are stored as **PBKDF2** hashes (never plaintext); login failures return a uniform
`401` to avoid account enumeration.

---

## AI service (Phase 4)

A separate .NET 8 service behind the gateway at `/api/ai`. The Application layer talks to an
`IAiCompletionClient` port; the Claude client lives in Infrastructure, so the provider can be
swapped without touching the use cases. Responses that feed the UI are requested as strict JSON
and parsed and validated before they reach the frontend.

| Verb | Route                  | What it does                                               |
| ---- | ---------------------- | ---------------------------------------------------------- |
| POST | `/api/ai/summarize`    | Summarizes a job description, personalized to a profile    |
| POST | `/api/ai/extract`      | Extracts structured fields (title, company, salary, etc.) from a job description |
| POST | `/api/ai/parse-cv`     | Builds a professional profile from a CV, certifications included |
| POST | `/api/ai/fit`          | Scores how well a profile fits an application              |
| POST | `/api/ai/cover-letter` | Drafts a cover letter for an application                   |
| POST | `/api/ai/tailor-cv`    | Tailors the CV to an application, with LaTeX export        |

In the test suites the AI client is stubbed, so CI runs without an API key.

---

## Frontend (Angular)

An Angular single-page app that talks only to the gateway.

- Register, log in and sign out, with a JWT session, a route guard and sign-out on 401.
- Applications table with filtering by status, and a pipeline board (kanban) with
  drag-to-change-status.
- Smart Add: paste a job description and the AI fills the form.
- Detail drawer to edit an application and run the AI assistant (fit score, cover letter,
  tailored CV).
- Multiple named professional profiles, created by hand or parsed from a CV.
- Dark mode, toasts, optimistic updates and reduced-motion support.

---

## Running the whole system (Docker Compose)

Phase 3 adds a **YARP API gateway** and a top-level `docker-compose.yml` that builds and runs
every piece together (both databases, the Applications, Users and AI APIs, and the gateway) on
one network. The AI service reads the Claude API key from the `ANTHROPIC_API_KEY` environment
variable:

```
export ANTHROPIC_API_KEY=your-key
docker compose up --build
```

Then start the frontend, which proxies `/api` to the gateway:

```
cd frontend
npm install
npm start
```

Only the **gateway** is published, at **http://localhost:8080**, and it routes by path:

| Through the gateway               | Goes to      |
| --------------------------------- | ------------ |
| `/api/auth/*`, `/api/users/*`     | Users        |
| `/api/job-applications/*`         | Applications |
| `/api/ai/*`                       | AI           |

Each service applies its EF migrations on startup (`RunMigrationsAtStartup=true` in the compose),
so the stack is ready after one command. Stop the per-service dev compose files first to avoid
duplicate databases. `docker compose down` stops everything (`-v` also clears the data volumes).

---

## Testing

```
dotnet test
```

- **Unit tests** (`tests/JobTracker.Applications.UnitTests`): Domain and Application
  logic in isolation (xUnit + NSubstitute); no database required, fast.
- **Integration tests** (`tests/JobTracker.Applications.IntegrationTests`): the full API
  over real HTTP against a throwaway PostgreSQL container (Testcontainers +
  `WebApplicationFactory`). **Requires Docker to be running.**
- The **Users** and **AI** services follow the same unit + integration split. The AI tests stub
  the Claude client, so no API key is needed.
- **CI** (`.github/workflows/ci.yml`) runs the build and every test suite on each push and pull
  request to `main`.

---

## Roadmap

- [x] **Phase 1, Applications Service:** standalone REST API, Clean Architecture,
      EF Core + PostgreSQL, validation, proper HTTP status codes, tests. ✅
- [x] **Phase 2, Users/Auth Service:** register/login/me, PBKDF2 hashing, JWT (HS256),
      its own PostgreSQL, tests. ✅
- [x] **Phase 3, API Gateway (YARP) + Docker Compose orchestration:** one entry point,
      all services containerized, `docker compose up` runs the whole system. ✅
- [x] **Phase 4, AI Service:** Claude-powered summarize, extract, CV parsing, fit score,
      cover letter and tailored CV with LaTeX export. ✅
- [x] **Phase 5, Angular frontend:** auth, applications table and kanban board, Smart Add,
      profiles and the AI assistant. ✅
- [x] **CI:** GitHub Actions builds and tests every .NET service. ✅
- [ ] Add the frontend to CI (build + lint).
- [ ] Confirm the Postgres volumes persist across `docker compose down`.

---

## Design decisions

Key trade-offs (separate projects to enforce layering, repository abstraction, DTOs at
the boundary, `Guid` keys, `SalaryRange` value object, RFC 7807 error responses) are
recorded here as the project grows.
