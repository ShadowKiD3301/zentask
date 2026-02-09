# PRD — ZenTask v1

## 1) Summary
ZenTask is a hosted, **single-user** task management system designed for a PRD → tasks → implementation workflow. It supports **multiple projects**, a **Kanban board** UI, a **timeline/activity** feed, and a **REST API** so agents (and automation) can read/write structured task state.

ZenTask also supports uploading a repository `docs/` folder as a **ZIP** into a project for browsing and reference.

## 2) Goals
- Provide a clean workflow for tracking tasks, statuses, comments, and implementation artifacts (SHAs/PR links).
- Enable orchestration/agents to update task state via **REST API**.
- Support **multiple projects** inside one hosted instance.
- Make task progress highly visible through **Kanban + timeline**.

## 3) Non-goals (v1)
- Multi-user accounts, permissions, OTP/reset flows
- Real-time collaboration (no websockets required)
- GitHub synchronization (we store links; we don’t import issues/PRs)
- Complex dependency graphs between tasks (blockers can be noted in comments)
- Full PRD editor (docs are uploaded/browsed)

## 4) Users / Persona
- Single owner/operator (Shadow) running ZenTask as the central tracking system.
- “Agents” are automated clients calling the API using the shared token.

## 5) Functional requirements

### 5.1 Projects
- Create/list/update projects.
- Each project has optional repo metadata (repo URL, default branch, development branch).

### 5.2 Tasks
- Create/read/update/archive tasks.
- Task fields include: title, description (markdown), status, priority, type, role, tags.
- Tasks are scoped to a project.

### 5.3 Status workflow
Default status enum:
- BACKLOG
- READY
- IN_PROGRESS
- BLOCKED
- IN_REVIEW
- TESTING
- DONE

Behavior:
- Status changes automatically create a timeline entry.
- DONE sets `doneAt`.
- BLOCKED transitions should include a note/reason.

### 5.4 Comments + Timeline / Activity (required)
- Every task has an append-only activity log.
- Two views:
  1) Task-level timeline
  2) Project-level activity feed (recent events)

Timeline entry kinds (v1):
- comment
- status_change
- link_added
- git_added
- system
- docs_uploaded

### 5.5 Links (PRs, docs, external)
- Attach one or more links to a task.
- Link types: pr | issue | doc | build | other

### 5.6 Git references
- Attach git info to a task:
  - commit SHA
  - branch
  - worktree path (optional)
  - PR URL (optional)

### 5.7 Docs ZIP upload (project-level)
- Endpoint to upload a ZIP containing a `docs/` folder.
- Server must:
  - accept multipart upload
  - unzip
  - store files (path + content)
  - index a tree for browsing
  - create a `docs_uploaded` project activity entry
- UI must allow browsing the uploaded docs tree and viewing files (markdown/text).

## 6) UX requirements

### 6.1 Kanban board (primary UI)
- Column per status.
- Drag/drop to change task status.
- Filters: tags, priority, role, type, “missing PR”, “missing SHA”, search.

### 6.2 Task detail page
- Edit status/priority/tags/role.
- View/add comments.
- View links + git refs.
- View full timeline.

### 6.3 Project activity feed
- Shows recent events across tasks and docs uploads.

### 6.4 Docs browser
- Tree view of uploaded docs.
- File viewer for markdown/text.

## 7) API requirements
- REST endpoints (see `docs/tech-plan.md` for the concrete contract).
- All endpoints require token auth.
- API must return structured JSON suitable for agents.

## 8) Security requirements
- Single-user token auth:
  - Requests must include `Authorization: Bearer <token>`
  - Token is `TASKSYS_TOKEN` env var
- No user accounts.
- No OTP/reset flow.

## 9) Performance / scale (v1 expectations)
- Projects: <= 100
- Tasks per project: <= 10k
- Docs upload size: start with a conservative max (e.g., 10–25MB) and adjust later.

## 10) Acceptance criteria (v1)
1) Create a project.
2) Upload a ZIP of `docs/` into that project and browse files in UI.
3) Create tasks and view them in a Kanban board.
4) Drag a card between columns updates status + creates timeline entry.
5) Task detail supports comments, links, git refs.
6) Project activity feed shows status changes and docs uploads.
7) API calls with missing/invalid token are rejected.
