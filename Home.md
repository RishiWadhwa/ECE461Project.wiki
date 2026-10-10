# HaaS Proof of Concept

Welcome to the wiki for our ECE 461 Hardware-as-a-Service (HaaS) proof of concept, inspired by the University of Utah [POWDER](https://powderwireless.net/) program.

**The idea:** users sign in, create or access a **project** by its ID, and check out / check in shared **HWSet1** and **HWSet2** units from one system-wide inventory. The database tracks how many units each project holds.

This wiki is the living companion to the repo's README — use it to browse the project plan, architecture, backlog, and API surface without digging through commit history.

---

## Where to go

| Page | What's there |
| --- | --- |
| [[Project Plan]] | Team roster, roles, Agile Scrum methodology, sprint cadence, branching model |
| [[Toolchain and Architecture]] | Stack choices and why (React + TypeScript, Flask, MongoDB), service split, repo layout, commands |
| [[Frontend Design]] | Pages, modules, and the design decisions behind the React client |
| [[User Stories and Backlog]] | All features, user stories, research spikes, tech debt, stretch goals |
| [[API Reference]] | REST endpoints, error codes, and the MVP feature checklist |
| [[Contributing]] | Branching, PR flow, and how issues vs. the story board are kept separate |

---

## Phase 1 deliverables at a glance

| ID | Requirement | Where it lives |
| --- | --- | --- |
| R1-1 | Project plan | [[Project Plan]] |
| R1-2 | All features on a board, with initial work items | [[User Stories and Backlog]] — copy onto the GitHub Project board |
| R1-3 | High-level application sketch | [[Toolchain and Architecture]] |
| R1-4 | Choice of tools and approach | [[Toolchain and Architecture]] |

## Stakeholder needs

| ID | Need |
| --- | --- |
| SN0 | Accepted quality and reliability metrics |
| SN1 | Create and maintain secure user accounts and projects on the system |
| SN2 | View the status of all hardware resources in the system |
| SN3 | Request available hardware resources |
| SN4 | Checkout and manage these resources |
| SN5 | Check-in the resources and get status of all hardware resources in the system |
| SN6 | Deliver PoC within schedule constraints, with support for scalability |