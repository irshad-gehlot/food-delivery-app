# Food Delivery App

Zomato-inspired, browser-only MVP food delivery web app. Mobile app is out of scope until the web app launches.

## Tech Stack
TypeScript (strict), Next.js (App Router), Tailwind CSS, shadcn/ui, MongoDB (Atlas) via Mongoose, Supabase Auth, Zod.

## Architecture Rules
- Follow MVC with clean, well-structured code and standard design principles/patterns.
- **All business logic lives in the services layer** (`src/services`).
- **All UI logic lives in UI components** (and their hooks).
- **All APIs live in `/app/api`** following Next.js route-handler standards; keep them thin and call services.

## Documentation Conventions
- All project-specific documents live in `project-docs/` (repo root). The requirements name `project-docs/`
  on this Windows machine it maps to `project-docs/`. Confirm with the user.
- Source requirements: `my-docs/requirements.md`.

| Document | Location |
|---|---|
| Product Requirements Document | `project-docs/prd.md` |
| Auth & DB account setup guide | `project-docs/auth-setup.md` |
| User Stories (epics, execution order; scaffolding first) | `project-docs/user-stories.md` (approved) |
| Architecture Document | `project-docs/architecture.md` (Step 3, awaiting approval) |

## Workflow
Deliverables are created strictly in order: PRD → User Stories → Architecture. Each step starts only after the user approves the previous one.

## Branching Rules
- Every new task (started with a new Claude chat / context) must begin by creating a new feature branch from `release/dev`.
- Before branching, check out `release/dev` and pull the latest changes (`git checkout release/dev && git pull`).
- Never commit task work directly to `release/dev` or `main`.
- Name feature branches descriptively, e.g. `feature/<short-task-name>`.