# Toolchain and Architecture (R1-3, R1-4)

## Chosen stack

The Python/Flask default from the [AppDev template](https://github.com/ashwin-ram03/AppDevProjectTemplate), with a React + TypeScript frontend. Any change to this stack needs TA sign-off first.

| Layer | Choice | Why |
| --- | --- | --- |
| Frontend | React 19 + TypeScript, built with Vite | Course-recommended UI. Components fit the sign-in, projects and hardware pages, and TypeScript catches API shape mismatches at build time |
| Backend | Python + Flask (one REST API) | Course default. One service owns users, projects and hardware, so checkout rules and the database live in one place |
| Database | MongoDB | Course-recommended. The document model fits users, projects and hardware sets |
| API style | REST over HTTP, JSON bodies | Matches the template's routes (`/login`, `/create_project`, `/check_out`, `/check_in`, …). See [[API Reference]] |
| Auth | Hashed passwords (bcrypt); no plaintext credentials | SR3 / SN1 |
| Testing | Vitest (frontend), pytest (backend), Postman (API checks) | Unit tests for validation, number parsing, the API client and the request queue; API tests for each route |
| Lint | oxlint (frontend) | Fast, no configuration needed, runs before every PR |
| Containers | Docker | Same environment locally and in the cloud |
| Hosting (Phase 2) | Cloud free tier (Heroku or similar), reachable by URL | R2-3: TAs must open the app in a browser |
| CI | GitHub Actions (Phase 2) | Lint + tests on PRs |

## Service split

```
React client (haas-app/)
    └── api.ts ──REST──> Flask API   users, login, projects, HWSet1 / HWSet2
                              └── MongoDB (users, projects, hardwareSets)

    dev only: mock-api.ts + mock-db.ts answer the same routes in memory
```

The React client has three pages (Sign In, Projects, Hardware). Every request goes through one module, `api.ts`, to a single Flask API, which reads and writes MongoDB (`users`, `projects`, `hardwareSets`). The client never talks to the database directly.

Until the Flask API is live, `npm run dev` serves a **mock API** from the Vite dev server with the same routes and error codes (`docs/api_calls.pdf`). Setting `VITE_API_URL` points the client at the real backend instead. See [[Frontend Design]] for how the client is built.

> High-level sketch: `docs/architecture/sketch.svg` in the main repo. It still shows the earlier Node.js + Java split and needs redrawing for the Flask API.

## Repo layout

```
haas-app/        React + TypeScript client (Vite), with the dev-only mock API
  src/           pages, API client, validation, number classes, request queue
docs/            API call spec, architecture sketch, notes
README.md
```

The backend is not on `dev` yet. It is being built on `feature/db-connections`, which so far adds `mongodb/` (`connection.py` for the database connection, `user/queries.py` for the user collection).

## Frontend commands

Run from `haas-app/`:

| Command | Does |
| --- | --- |
| `npm run dev` | Dev server. Uses the mock API unless `VITE_API_URL` is set. Seeded login: `testuser` / `test1234`, project `demoproj1` |
| `npm test` | Runs every Vitest suite once |
| `npm run lint` | oxlint |
| `npm run build` | Typecheck (`tsc -b`) and production build |

## Stakeholder needs and system requirements

| ID | Need / requirement |
| --- | --- |
| SN0 | Accepted quality and reliability metrics |
| SN1 | Create and maintain secure user accounts and projects on the system |
| SN2 | View the status of all hardware resources in the system |
| SN3 | Request available hardware resources |
| SN4 | Checkout and manage these resources |
| SN5 | Check-in the resources and get status of all hardware resources in the system |
| SN6 | Deliver PoC within schedule constraints, with support for scalability |
| SR1 | PoC shall be delivered within budget and schedule constraint, with periodic stakeholder updates |
| SR2 | PoC App shall have a front-end web application that allows users to enter inputs and views outputs |
| SR3 | PoC App shall have a mechanism for encrypting user-id and password |
| SR4 | PoC App shall have a mechanism for creating new projects or accessing existing projects |
| SR5 | PoC App shall have a database for maintaining user login credentials, project codes, project details, resource details |
