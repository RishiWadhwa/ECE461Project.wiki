# Contributing

## Branching

- `main` — phase deliverables only
- `dev` — integration branch (current working branch)
- `feature/<short-name>` — one story or spike per branch

## Pull request flow

1. Branch off `dev` as `feature/<short-name>` for a single story or spike from the [[User Stories and Backlog]] board.
2. Open a PR into `dev` when the story is done. Reference the story ID (e.g. `US-04`) in the PR description.
3. `dev` merges into `main` at phase submission time.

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
