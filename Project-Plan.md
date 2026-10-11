# Project Plan (R1-1)

## Team

| Name | Role | GitHub |
| --- | --- | --- |
| Tyler Tekin | Backend (Python Flask) | [TylerTekin](https://github.com/tyler-at) |
| Joseph Gyomber | Backend (Python Flask) | [JGyomber](https://github.com/jgyomber) |
| May He | Backend (Python Flask) | [Maaay551](https://github.com/maaay551) |
| Nolan Arellano | Frontend (TypeScript) | [Cypher-Geist](https://github.com/cypher-geist) |
| Abdon Morales | Frontend (TypeScript) | [AbdonMorales](https://github.com/abdonmorales) |
| Rishi Wadhwa | Database/Cloud Deployment (MongoDB/Heroku) | [RishiWadhwa](https://github.com/RishiWadhwa) |

Roles are a starting split, not hard ownership — work is assigned per sprint from the board.

## Implementation methodology: Agile Scrum

- Work is planned as user stories, research spikes, and technical-debt items.
- Each story is small enough for one person or a pair, written in three sentences or less, and mapped to a stakeholder need.
- GitHub **Projects** holds user stories. GitHub **Issues** holds bugs and improvements. These are kept on **separate boards**, per course guidance — never mix them.
- Changes land through pull requests into `dev`, the main branch. `main` only receives phase submissions.

## Sprint cadence

| Item | Plan |
| --- | --- |
| Sprint length | 1 week |
| Sprint planning | Monday 4:00–5:00pm @ UT Learning Lounge, EER floor 0 |
| Standups | 3x / week, 10 min (Slack huddle or Zoom) |
| Review + retro | Friday in lab/recitation |

**Phase-level targets:**

| Phase | Goal |
| --- | --- |
| Phase 1 | Plan, board, toolchain |
| Phase 2 | Hardware and user/project data in MongoDB, APIs used by the app (no hard-coded page data), cloud URL for TAs |

## Collaboration tools

| Tool | Use |
| --- | --- |
| GitHub | Source control, PRs, code review |
| GitHub Projects | Task reporting (Backlog → Ready → In Progress → Review → Done) |
| GitHub Issues | Bugs and improvements only (separate from the story board) |
| Messages | Daily chat, standup notes, blockers |
| Zoom | Planning, reviews, pairing |
| VS Code | Development IDE |

## Branching model

- `dev` — the main branch. Everything merges here; it replaces `main` as the branch the team works from
- `frontend` — branched off `dev`; most of the React client is built here, then merged back into `dev`
- `feature/db-connections` — branched off `dev`; Backend and DB push the Flask/MongoDB code that connects everything here
- `feature/<short-name>` — any other single story or spike, branched off `dev`
- `main` — kept only for phase submission snapshots

See [[Contributing]] for the PR flow that moves code between these branches.