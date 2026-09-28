# Toolchain and Architecture (R1-3, R1-4)

## Chosen stack

Discussed with the team; not the Python/Flask default from the [AppDev template](https://github.com/ashwin-ram03/AppDevProjectTemplate).

| Layer | Choice | Why |
| --- | --- | --- |
| Frontend | React | Course-recommended UI; component model fits login, teams, and hardware panels |
| Backend | Node.js (JavaScript) **and** Java | JS for auth/session and React-friendly JSON APIs; Java for hardware checkout rules and concurrent resource updates |
| Database | MongoDB | Course-recommended; document model fits users, teams, and hardware sets |
| API style | REST over HTTP | Matches the template's route split (`/login`, `/create_team`, `/check_out`, `/check_in`, …) |
| Auth | Hashed passwords (bcrypt or equivalent); no plaintext credentials | SR3 / SN1 |
| Testing | Jest (JS), JUnit (Java) | Unit tests around login, team membership, and checkout math |
| Hosting (Phase 2) | Cloud URL (Render, Railway, or Heroku) | R2-3: TAs must open the app in a browser |
| CI | GitHub Actions (Phase 2) | Lint + tests on PRs |

## Planned service split

```
React client
    ├── Node.js API     users, login, teams
    └── Java API        consoles / cartridges, checkout, check-in
            └── MongoDB (users, teams, hardwareSets)
```

The React client is split into the two panels from the course spec — **User Management** and **Resource Management**. It talks to two backend APIs — Node.js for users/projects, Java for HWSet1/HWSet2 checkout/check-in — both reading and writing a shared MongoDB instance (`users`, `projects`, `hardwareSets`).

> High-level sketch: `docs/architecture/sketch.svg` in the main repo (edit directly, or recreate in draw.io if the team prefers).

## Planned repo layout

```
client/          React app
server-js/       Node.js user + team API
server-java/     Java hardware (console / cartridge) API
README.md
```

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