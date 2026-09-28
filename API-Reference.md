# API Reference

Template-aligned API surface we will implement.

| Area | Endpoints |
| --- | --- |
| Users | `/login`, `/add_user`, `/get_user_projects_list`, `/join_project` |
| Projects | `/create_project`, `/get_project_info` |
| Hardware | `/get_all_hw_names`, `/get_hw_info`, `/check_out`, `/check_in`, `/create_hardware_set` |

`hardwareSets` holds two sets for the MVP: **HWSet1** and **HWSet2**. Each set has a `capacity` and `available` count.

Users/Projects endpoints are served by the Node.js API; Hardware endpoints are served by the Java API. See [[Toolchain and Architecture]] for the service split.

---

## MVP feature checklist

From the course spec. Each line is covered by a story in [[User Stories and Backlog]].

**User & project management**

- [ ] Sign-in with userid and password (US-02)
- [ ] New User popup to register (US-01)
- [ ] Create project: name, description, ProjectID (US-04)
- [ ] Join / open an existing project (US-05, US-06)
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