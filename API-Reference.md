# API Reference

Template-aligned API surface we will implement (`project` renamed `team` to match the game-store theme).

| Area | Endpoints |
| --- | --- |
| Users | `/login`, `/add_user`, `/get_user_teams_list`, `/join_team` |
| Teams | `/create_team`, `/get_team_info` |
| Hardware | `/get_all_hw_names`, `/get_hw_info`, `/check_out`, `/check_in`, `/create_hardware_set` |

`hardwareSets` holds two sets for the MVP: **Consoles** (e.g. PS5, Switch, Xbox units) and **Cartridges** (game titles). Each set has a `capacity` (total owned) and `available` (not currently checked out).

Users/Teams endpoints are served by the Node.js API; Hardware endpoints are served by the Java API. See [[Toolchain and Architecture]] for the service split.

---

## MVP feature checklist

From the course spec. Each line is covered by a story in [[User Stories and Backlog]].

**User & team management**

- [ ] Sign-in with userid and password (US-02)
- [ ] New User popup to register (US-01)
- [ ] Create team: name, description, teamID (US-04)
- [ ] Join / open an existing team (US-05, US-06)
- [ ] MongoDB for users and teams (US-12, RS-01)
- [ ] API access to stored data (US-14)
- [ ] Encrypted / hashed credentials (US-03)

**Console & cartridge rentals**

- [ ] Display total console/cartridge capacity (US-07)
- [ ] Display current console/cartridge availability (US-08)
- [ ] Hardware stored and read from the database (US-11)
- [ ] Checkout and check-in unit counts (US-09, US-10)

**Stretch (not required for MVP)**

- [ ] Cartridge categories + age-range checkout restriction (SG-01)
- [ ] Catalog search/filter (SG-02)
