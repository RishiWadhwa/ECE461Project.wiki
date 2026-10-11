# Contributing

## Branching

- `dev` — the main branch. Everything merges here; it replaces `main` as the branch the team works from
- `frontend` — branched off `dev`; most of the React client is built here, then merged back into `dev`
- `feature/db-connections` — branched off `dev`; Backend and DB push the Flask/MongoDB code that connects everything here
- `feature/<short-name>` — any other single story or spike, branched off `dev`
- `main` — kept only for phase submission snapshots

## Pull request flow

1. Frontend work goes on `frontend`; backend and database work goes on `feature/db-connections`. Anything else gets its own `feature/<short-name>` off `dev`, for a single story or spike from the [[User Stories and Backlog]] board.
2. Open a PR into `dev` when the story is done, and pull `dev` back into your branch often so `frontend` and `feature/db-connections` stay in step. Reference the story ID (e.g. `US-04`) in the PR description.
3. `dev` is copied into `main` at phase submission time.

## Boards: keep them separate

- **GitHub Projects** (`HaaS User Stories`) is for user stories, research spikes, and tech debt — see [[User Stories and Backlog]].
- **GitHub Issues** is for bugs and improvements only.
- Per course guidance, these stay on **separate boards** — never combine them.

An issue is a shortfall that prevents the software from fulfilling its required function. Depending on the bug or improvement, an issue may or may not need to be closed within a given project phase.

## Repo access

Add the instructor and TAs to this repo — it's the single deliverable repo for every phase.

## Toolchain quick reference

See [[Toolchain and Architecture]] for the full stack rationale; day-to-day, this means:

| Tool | Use |
| --- | --- |
| GitHub | Source control, PRs, code review |
| GitHub Projects | Task reporting (Backlog → Ready → In Progress → Review → Done) |
| GitHub Issues | Bugs and improvements only |
| Zoom | Planning, reviews, pairing |
| VS Code | Development IDE |