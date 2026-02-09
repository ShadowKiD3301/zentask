# Tech Plan — ZenTask v1

## 1) Stack
- Next.js (App Router) hosted on Vercel
- UI: shadcn/ui + magicui + tweakcn
- DB: Neon Postgres
- ORM: Prisma (**implementation must confirm latest stable Prisma version and follow current patterns**)

## 2) Environment variables
- `DATABASE_URL` — Neon Postgres connection string
- `TASKSYS_TOKEN` — shared bearer token used by all API clients/agents
- (Optional) `DOCS_UPLOAD_MAX_MB` — upload size limit

## 3) Auth middleware
All `/api/**` routes require:
- `Authorization: Bearer <TASKSYS_TOKEN>`

Return:
- `401` if header missing/invalid

Implementation guidance:
- Centralize auth verification in a helper used by all route handlers.

## 4) Data model (Prisma)
### Core tables

**Project**
- id (uuid)
- slug (unique)
- name
- repoUrl (nullable)
- defaultBranch (default: "main")
- devBranch (default: "development")
- createdAt / updatedAt

**Task**
- id (uuid)
- projectId (FK)
- key (string, unique per project)
- title
- description (text)
- status (enum)
- priority (enum)
- type (enum)
- role (enum)
- tags (string[])
- archived (bool)
- startedAt / doneAt (nullable)
- createdAt / updatedAt

**TaskLink**
- id
- taskId
- type
- url
- label (nullable)
- createdAt

**TaskGitRef**
- id
- taskId
- branch (nullable)
- worktreePath (nullable)
- commitSha (nullable)
- prUrl (nullable)
- createdAt

**Activity** (timeline)
- id
- projectId (nullable; for project events)
- taskId (nullable; for task events)
- kind (enum)
- body (text)
- meta (jsonb, nullable)
- createdAt

### Docs storage (v1)
Store uploaded docs files in Postgres.

**ProjectDocFile**
- id
- projectId
- path (string)
- contentType (string, nullable)
- sizeBytes (int)
- content (bytea) OR (text for utf-8)
- sha256 (string)
- createdAt

**ProjectDocUpload** (batch)
- id
- projectId
- originalFilename
- fileCount
- totalBytes
- createdAt

Notes:
- On upload, create a `ProjectDocUpload` record + many `ProjectDocFile` records.
- Create an Activity event `docs_uploaded` with upload batch metadata.

## 5) REST API contract (v1)
All responses are JSON.

### Projects
- `GET /api/projects`
- `POST /api/projects`
- `GET /api/projects/:projectId`
- `PATCH /api/projects/:projectId`

### Tasks
- `GET /api/projects/:projectId/tasks?status=&tag=&q=&archived=`
- `POST /api/projects/:projectId/tasks`
- `GET /api/tasks/:taskId`
- `PATCH /api/tasks/:taskId`
  - body may include `note` for timeline entry
  - status transitions create `status_change` activity
- `POST /api/tasks/:taskId/comment`
- `POST /api/tasks/:taskId/link`
- `POST /api/tasks/:taskId/git`

### Activity
- `GET /api/projects/:projectId/activity?limit=&cursor=`
- `GET /api/tasks/:taskId/activity?limit=&cursor=`

### Docs ZIP upload + browsing
- `POST /api/projects/:projectId/docs/upload`
  - multipart/form-data: `file=<zip>`
  - unzip server-side
  - store files + index
  - create Activity event `docs_uploaded`

- `GET /api/projects/:projectId/docs/tree`
  - returns a tree structure of paths (folders/files)

- `GET /api/projects/:projectId/docs/file?path=<path>`
  - returns file content (or signed URL in future)

## 6) Docs ZIP upload implementation details
- Validate ZIP:
  - max upload size
  - reject path traversal (`../`), absolute paths
  - normalize separators
- Only store files under `docs/` (configurable later)
- Detect mime/content type best-effort
- For markdown/text files, store as text; else store as bytea

## 7) UI plan (v1)
- `/` Dashboard: project picker + counts by status + recent activity
- `/projects/[slug]/board` Kanban board
- `/tasks/[taskId]` Task detail (with timeline)
- `/projects/[slug]/docs` Docs browser

Kanban requirements:
- Drag & drop updates status via API
- Optimistic UI update + rollback on failure

## 8) Versioning & migrations
- Use Prisma migrations.
- Always include seed script for a sample project + tasks.

## 9) Testing (lightweight v1)
- API route tests for auth + CRUD + docs upload
- Minimal UI smoke tests if time permits

## 10) Implementation agent instruction (must-follow)
- Before coding, confirm:
  1) Latest stable Prisma version
  2) Recommended Next.js integration patterns for that version
  3) Neon Postgres connection best practices
- Do not guess versions.
