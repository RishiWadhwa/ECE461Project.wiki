# API Reference

Template-aligned API surface, served by one Python Flask API. The frontend calls these only through `haas-app/src/api.ts`, and the dev-only mock API answers the same routes.

| Area | Endpoints |
| --- | --- |
| Users | `/login`, `/add_user`, `/get_user_projects_list`, `/join_project` |
| Projects | `/create_project`, `/get_project_info` |
| Hardware | `/get_all_hw_names`, `/get_hw_info`, `/check_out`, `/check_in`, `/create_hardware_set` |

`hardwareSets` holds two sets for the MVP: **HWSet1** and **HWSet2**. Each set has a `capacity` and `available` count.

All endpoints are served by the Flask API. See [[Toolchain and Architecture]] for the service split and [[Frontend Design]] for how the client calls them.

## Error responses the frontend relies on

Error bodies are `{ "error": "<message>" }`. The frontend shows the message as-is, so it should be readable by a user.

| Status | Meaning | Example |
| --- | --- | --- |
| 400 | Input breaks a rule. The server repeats every client-side check | `Invalid quantity`, ProjectID too short |
| 401 | Wrong userID or password | `/login` |
| 404 | No such project or hardware set | `Project not found` |
| 409 | Valid request, but shared state changed first | `Only 10 units of HWSet1 available`, check in more than the project holds, taken ProjectID or userID |
| 502–504 | Gateway can't reach the backend | The client shows the offline banner |

`quantity` must be a JSON integer greater than 0. `2.5` and `"5"` are rejected with 400.

## Frontend usage notes (MVP)

- `/join_project` and `/get_user_projects_list` are **not called** in the MVP. Access Project uses `/get_project_info` to check that the project exists.
- **Wanted from the backend:** the units the open project holds for each set (e.g. a `checkedOut` field on `/get_hw_info` for a given `projectID`). It enables the commented-out "Checked Out" display and a client-side check-in limit.

---

## MVP feature checklist

From the course spec. Each line is covered by a story in [[User Stories and Backlog]].

**User & project management**

- [ ] Sign-in with userid and password (US-02)
- [ ] New User popup to register (US-01)
- [ ] Create project: name, description, ProjectID (US-04)
- [ ] Access an existing project by ID (US-05). The My Projects list (US-06) is deferred past the MVP
- [ ] MongoDB for users and projects (US-12, RS-01)
- [ ] API access to stored data (US-14)
- [ ] Encrypted / hashed credentials (US-03)

**Resource management**

- [ ] Display total HWSet1/HWSet2 capacity (US-07)
- [ ] Display current HWSet1/HWSet2 availability (US-08)
- [ ] Hardware stored and read from the database (US-11)
- [ ] Checkout and check-in unit counts (US-09, US-10)

**Stretch (not required for MVP)**

- [ ] Hardware categories + checkout restriction (SG-01)
- [ ] Resource search/filter (SG-02)