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
- Changes land through pull requests into `dev`, then `main` for phase submissions.

## Sprint cadence

| Item | Plan |
| --- | --- |
| Sprint length | 1 week |
| Sprint planning | Monday 3:00–4:00pm @ Senior Design Room |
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

- `main` — phase deliverables
- `dev` — integration branch (current working branch)
- `feature/<short-name>` — one story or spike per branch

See [[Contributing]] for the PR flow that moves code between these branches.