# User Stories and Backlog (R1-2)

Create a **GitHub Project** named `HaaS User Stories` with columns **Backlog**, **Ready**, **In Progress**, **Review**, and **Done**. Add each item below as a card. Do **not** mix bugs onto this board — bugs go on the separate Issues board.

**Labels:** `user-story`, `research`, `tech-debt`, `phase-1`, `phase-2`

---

## Feature 1 — User & project management

| ID | Type | Story | Points | Phase | Maps to |
| --- | --- | --- | --- | --- | --- |
| US-01 | User story | As a new customer, I want to create an account with a userid and password so that I can start checking out hardware resources. | 3 | 2 | SN1, SR2, SR4 |
| US-02 | User story | As a registered customer, I want to sign in with my userid and password so that I can reach my checkouts. | 3 | 2 | SN1, SR2 |
| US-03 | User story | As a user, I want my password stored hashed (never plaintext) so that my account stays secure if the database is exposed. | 5 | 2 | SN1, SR3 |
| US-04 | User story | As a signed-in user, I want to create a project with a name, description, and ProjectID so that users can share one hardware pool. | 3 | 2 | SN1, SR4, SR5 |
| US-05 | User story | As a signed-in user, I want to login to an existing project by ProjectID so that I can see and manage checkouts with that project. | 3 | 2 | SN1, SR4 |
| US-06 | User story | As a signed-in user, I want to see the projects I belong to so that I can pick one before checking out HWSet1 or HWSet2. *Deferred past the MVP: the list is commented out in `ProjectsView.tsx`.* | 2 | 2 | SN1, SR2, SR5 |

## Feature 2 — Resource management

| ID | Type | Story | Points | Phase | Maps to |
| --- | --- | --- | --- | --- | --- |
| US-07 | User story | As a project user, I want to see the capacity of HWSet1 and HWSet2 so that I know the full hardware availability. | 2 | 2 | SN2, SR2, SR5 |
| US-08 | User story | As a project user, I want to see the availability of HWSet1 and HWSet2 so that I know what I can check out right now. | 2 | 2 | SN2, SN3, SR5 |
| US-09 | User story | As a project user, I want to enter how many units of HWSet1 and HWSet2 to check out so that my project can request them. | 5 | 2 | SN3, SN4 |
| US-10 | User story | As a project user, I want to check in HWSet1 or HWSet2 my project is holding so that it returns to the system. | 5 | 2 | SN4, SN5 |
| US-11 | User story | As a project user, I want checkout and check-in to persist in the database so that every user sees the same live availability. | 5 | 2 | SN2, SN5, SR5 |
| US-12 | User story | As a user of the app, I want all user, project, and hardware data loaded from APIs (no hard-coded page data) so that the UI reflects the live system. | 3 | 2 | SN0, SR2, SR5 |

## Feature 3 — Platform and delivery

| ID | Type | Story | Points | Phase | Maps to |
| --- | --- | --- | --- | --- | --- |
| US-13 | User story | As a TA, I want the PoC hosted at a public URL so that I can grade the running app. | 5 | 2 | SN6, SR1 |
| US-14 | User story | As a developer, I want REST endpoints for users, projects, and hardware so that the React client never talks to MongoDB directly. | 5 | 2 | SR2, SR5 |

## Research spikes

| ID | Type | Item | Points | Phase |
| --- | --- | --- | --- | --- |
| RS-01 | Research | Spike: MongoDB schema for `users`, `projects`, and `hardwareSets` (capacity, availability, checked-out-per-project). | 2 | 1 |
| RS-02 | Research | Spike: password hashing library and session/token approach for the Flask API. | 2 | 1 |
| RS-03 | Research | Spike: how the Flask API updates MongoDB atomically so concurrent checkouts can't oversell a hardware set. | 3 | 1 |
| RS-04 | Research | Spike: cloud host (Render / Railway / Heroku) for a React + Flask + MongoDB deploy (Docker). | 2 | 2 |

## Technical debt (tracked early, paid in later sprints)

| ID | Type | Item | Points | Phase |
| --- | --- | --- | --- | --- |
| TD-01 | Tech debt | Add pytest smoke tests (backend; frontend already has Vitest suites) for login, create project, checkout, and check-in. | 3 | 2+ |
| TD-02 | Tech debt | GitHub Actions to run tests on every PR. | 2 | 2+ |
| TD-03 | Tech debt | Shared validation for checkout amounts (no negative, no over-capacity). Frontend and mock API done ([[Frontend Design]]); Flask must repeat the checks. | 2 | 2 |
| TD-04 | Tech debt | Keep bugs on a separate Issues board from this story board. | 1 | 1 |

## Stretch goals (post-MVP, not required for Phase 1 or 2)

| ID | Type | Item | Notes |
| --- | --- | --- | --- |
| SG-01 | Stretch | Categorize hardware by type and let projects filter/restrict which hardware members can check out. | Requires adding a `category` field to every hardware unit, a role field per user, and a permission check on checkout — meaningfully more schema and logic than the MVP, so it's explicitly deferred. |
| SG-02 | Stretch | Search/filter the hardware by category or platform. | Only worth doing after SG-01's categories exist. |

## Suggested Sprint 1 (Phase 1 close-out)

Ready for the board now: **RS-01, RS-02, RS-03, TD-04**, plus creating the GitHub Project and cards for US-01–US-14 (SG-01/SG-02 optional, park in Backlog).