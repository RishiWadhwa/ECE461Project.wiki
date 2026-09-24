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

The React client is split into the two panels from the course spec — **User/Team Management** and **Console & Cartridge Rentals**. It talks to two backend APIs — Node.js for users/teams, Java for console/cartridge checkout/check-in — both reading and writing a shared MongoDB instance (`users`, `teams`, `hardwareSets`).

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
| SN1 | Secure user accounts and teams |
| SN2 | View status of all consoles and cartridges in the store |
| SN3 | Request available consoles / cartridges |
| SN4 | Checkout and manage rented consoles / cartridges |
| SN5 | Check-in rentals and refresh store availability |
| SN6 | Deliver PoC on schedule, with room to scale |
| SR1 | Delivered within schedule, with periodic stakeholder updates |
| SR2 | Front-end for inputs and outputs |
| SR3 | Encrypted user-id and password |
| SR4 | Create new teams or join existing ones |
| SR5 | Database for users, team codes, team details, and console/cartridge data |
