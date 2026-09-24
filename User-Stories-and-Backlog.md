# User Stories and Backlog (R1-2)

Create a **GitHub Project** named `HaaS User Stories` with columns **Backlog**, **Ready**, **In Progress**, **Review**, and **Done**. Add each item below as a card. Do **not** mix bugs onto this board — bugs go on the separate Issues board.

**Labels:** `user-story`, `research`, `tech-debt`, `phase-1`, `phase-2`

---

## Feature 1 — User & team management

| ID | Type | Story | Points | Phase | Maps to |
| --- | --- | --- | --- | --- | --- |
| US-01 | User story | As a new customer, I want to create an account with a userid and password so that I can start renting consoles and cartridges. | 3 | 2 | SN1, SR2, SR4 |
| US-02 | User story | As a registered customer, I want to sign in with my userid and password so that I can reach my rentals. | 3 | 2 | SN1, SR2 |
| US-03 | User story | As a user, I want my password stored hashed (never plaintext) so that my account stays secure if the database is exposed. | 5 | 2 | SN1, SR3 |
| US-04 | User story | As a signed-in user, I want to create a team with a name, description, and teamID so that my family/friends can share one rental pool. | 3 | 2 | SN1, SR4, SR5 |
| US-05 | User story | As a signed-in user, I want to join an existing team by teamID so that I can see and manage rentals with that group. | 3 | 2 | SN1, SR4 |
| US-06 | User story | As a signed-in user, I want to see the teams I belong to so that I can pick one before checking out a console or cartridge. | 2 | 2 | SN1, SR2, SR5 |

## Feature 2 — Console & cartridge rentals

| ID | Type | Story | Points | Phase | Maps to |
| --- | --- | --- | --- | --- | --- |
| US-07 | User story | As a team member, I want to see how many consoles and cartridges the store owns in total so that I know the full catalog size. | 2 | 2 | SN2, SR2, SR5 |
| US-08 | User story | As a team member, I want to see how many consoles and cartridges are currently available so that I know what I can actually rent right now. | 2 | 2 | SN2, SN3, SR5 |
| US-09 | User story | As a team member, I want to enter how many units of a console or cartridge to check out so that my team can reserve them for pickup. | 5 | 2 | SN3, SN4 |
| US-10 | User story | As a team member, I want to check in a console or cartridge my team is holding so that it returns to the store's shared pool. | 5 | 2 | SN4, SN5 |
| US-11 | User story | As a team member, I want checkout and check-in to persist in the database so that every customer sees the same live availability. | 5 | 2 | SN2, SN5, SR5 |
| US-12 | User story | As a user of the app, I want all user, team, console, and cartridge data loaded from APIs (no hard-coded page data) so that the UI reflects the live store. | 3 | 2 | SN0, SR2, SR5 |

## Feature 3 — Platform and delivery

| ID | Type | Story | Points | Phase | Maps to |
| --- | --- | --- | --- | --- | --- |
| US-13 | User story | As a TA, I want the PoC hosted at a public URL so that I can grade the running app. | 5 | 2 | SN6, SR1 |
| US-14 | User story | As a developer, I want REST endpoints for users, teams, and hardware so that the React client never talks to MongoDB directly. | 5 | 2 | SR2, SR5 |

## Research spikes

| ID | Type | Item | Points | Phase |
| --- | --- | --- | --- | --- |
| RS-01 | Research | Spike: MongoDB schema for `users`, `teams`, and `hardwareSets` (consoles/cartridges: capacity, availability, checked-out-per-team). | 2 | 1 |
| RS-02 | Research | Spike: password hashing library and session/token approach for the Node.js API. | 2 | 1 |
| RS-03 | Research | Spike: how Node.js and Java share MongoDB safely for concurrent checkout. | 3 | 1 |
| RS-04 | Research | Spike: cloud host (Render / Railway / Heroku) for a React + Node + Java deploy. | 2 | 2 |

## Technical debt (tracked early, paid in later sprints)

| ID | Type | Item | Points | Phase |
| --- | --- | --- | --- | --- |
| TD-01 | Tech debt | Add Jest and JUnit smoke tests for login, create team, checkout, and check-in. | 3 | 2+ |
| TD-02 | Tech debt | GitHub Actions to run tests on every PR. | 2 | 2+ |
| TD-03 | Tech debt | Shared validation for checkout amounts (no negative, no over-capacity). | 2 | 2 |
| TD-04 | Tech debt | Keep bugs on a separate Issues board from this story board. | 1 | 1 |

## Stretch goals (post-MVP, not required for Phase 1 or 2)

| ID | Type | Item | Notes |
| --- | --- | --- | --- |
| SG-01 | Stretch | Categorize cartridges by rating (kid / teen / adult) and let teams filter/restrict which cartridges members can check out. | Requires adding a `category`/`rating` field to every cartridge, an age-range field per user, and a permission check on checkout — meaningfully more schema and logic than the MVP, so it's explicitly deferred. |
| SG-02 | Stretch | Search/filter the catalog by genre or platform. | Only worth doing after SG-01's categories exist. |

## Suggested Sprint 1 (Phase 1 close-out)

Ready for the board now: **RS-01, RS-02, RS-03, TD-04**, plus creating the GitHub Project and cards for US-01–US-14 (SG-01/SG-02 optional, park in Backlog).
