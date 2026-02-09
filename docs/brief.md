# ZenTask (v1)

ZenTask is a hosted, single-user task system built for a PRD → tasks → implementation workflow (including multi-agent/Codex orchestration).

## Core features
- Multiple **Projects** (each project is a separate workspace)
- **Kanban** board for tasks (drag/drop between statuses)
- **Task detail** with comments + links + git refs
- **Timeline / Activity** (task-level + project-level)
- **Docs upload**: upload a `docs/` folder as a **ZIP** and browse it in the UI
- **REST API-first**: agents can call the API to read/update structured task data

## Stack
Next.js (App Router) + shadcn/ui (+ magicui/tweakcn), Prisma (latest stable), Neon Postgres, hosted on Vercel.

## Local dev (typical)
1) Install deps: `pnpm i`
2) Set env: `cp .env.example .env` (set `DATABASE_URL`, `TASKSYS_TOKEN`)
3) Migrate: `pnpm prisma migrate dev`
4) Run: `pnpm dev`

## Auth
All API requests require:
- `Authorization: Bearer <TASKSYS_TOKEN>`
