# Personal OS — Phased Development Guide

Total estimated time: 22–30 hours of focused implementation.

---

## Tech Stack

| Layer | Technology | Details |
|-------|-----------|---------|
| Frontend Framework | React 19 + Vite 7 | SPA, existing HackAtUCI template |
| CSS | Tailwind CSS v4 | `@tailwindcss/vite` plugin, no component library |
| Router | TanStack Router | Code-based route tree, no Vite plugin |
| Server State | TanStack Query | Queries + mutations, no Redux/Zustand |
| Calendar | Schedule-X | `@schedule-x/react`, `@schedule-x/calendar`, `@schedule-x/theme-default` |
| Backend | FastAPI (Python) | Serverless on Vercel |
| ORM | SQLAlchemy (async) + Alembic | `asyncpg` driver |
| Database | Neon Postgres | Pooled connection via `-pooler` hostname |
| LLM | OpenRouter API | Model: `google/gemini-2.0-flash-001` |
| HTTP Client | httpx | For LLM API calls |
| Deployment | Vercel | Serverless functions, no persistent filesystem |
| Auth | None | Single user, no auth middleware |

## Architecture

```
Browser  -->  Vite (dev) / Vercel CDN (prod)  -->  React SPA
                     |
               /api/* proxy
                     |
              FastAPI (serverless on Vercel)
                     |
              Neon Postgres (via asyncpg + SQLAlchemy async)
                     |
              OpenRouter API (for LLM calls)
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | Neon pooled connection string (use `-pooler` hostname) |
| `OPENROUTER_API_KEY` | OpenRouter API key |

---

## Data Model

### goals

| Column | Type | Notes |
|--------|------|-------|
| `id` | int PK | Display ID: `G-{id:03d}` (computed in schema layer) |
| `title` | String(255) | |
| `status` | Enum(Active, Archived) | Default: Active |
| `created_at` | DateTime(tz) | server_default=func.now() |
| `updated_at` | DateTime(tz) | server_default=func.now(), onupdate=func.now() |

### tasks

| Column | Type | Notes |
|--------|------|-------|
| `id` | int PK | Display ID: `T-{id:04d}` (computed in schema layer) |
| `goal_id` | FK goals.id | NOT NULL |
| `title` | String(255) | |
| `description` | Text | nullable |
| `status` | Enum(Backlog, Doing, Done) | Default: Backlog |
| `priority` | Enum(P1, P2, P3) | Default: P2 |
| `estimated_hours` | Float | nullable |
| `due_date` | Date | nullable |
| `scheduled_start` | DateTime(tz) | nullable |
| `scheduled_end` | DateTime(tz) | nullable |
| `deleted_at` | DateTime(tz) | nullable, soft delete |
| `created_at` | DateTime(tz) | server_default=func.now() |
| `updated_at` | DateTime(tz) | server_default=func.now(), onupdate=func.now() |

### notes

| Column | Type | Notes |
|--------|------|-------|
| `id` | int PK | Display ID: `N-{id:03d}` (computed in schema layer) |
| `parent_type` | Enum(Goal, Task) | Polymorphic parent |
| `parent_id` | Integer | No FK constraint (polymorphic) |
| `title` | String(255) | |
| `content` | Text | nullable, Markdown |
| `deleted_at` | DateTime(tz) | nullable, soft delete |
| `created_at` | DateTime(tz) | server_default=func.now() |
| `updated_at` | DateTime(tz) | server_default=func.now(), onupdate=func.now() |

### config

| Column | Type | Notes |
|--------|------|-------|
| `key` | String(100) PK | e.g. `active_goal_limit` |
| `value` | String(255) | e.g. `"3"` |

---

## API Endpoints

| Router | Method | Path | Description |
|--------|--------|------|-------------|
| goals | GET | /goals | List goals (optional `?status=Active`) |
| goals | POST | /goals | Create goal (enforce active limit) |
| goals | GET | /goals/{id} | Get goal with task_count |
| goals | PATCH | /goals/{id} | Update goal |
| tasks | GET | /tasks | List tasks (query: goal_id, status, priority, due_before, due_after) |
| tasks | POST | /tasks | Create task (validate goal is Active) |
| tasks | GET | /tasks/{id} | Get task |
| tasks | PATCH | /tasks/{id} | Update task |
| tasks | DELETE | /tasks/{id} | Soft delete task |
| notes | GET | /notes | List notes (query: parent_type, parent_id) |
| notes | POST | /notes | Create note (validate parent exists) |
| notes | GET | /notes/{id} | Get note |
| notes | PATCH | /notes/{id} | Update note |
| notes | DELETE | /notes/{id} | Soft delete note |
| daily | GET | /daily | Daily planning data (`?date=YYYY-MM-DD`) |
| calendar | GET | /calendar | Calendar events (`?start=&end=`) |
| llm | POST | /llm/generate | Generate task suggestions |
| sync | GET | /sync/export | Export as markdown |
| sync | POST | /sync/preview | Parse markdown, return diff |
| sync | POST | /sync/apply | Apply changes in transaction |

---

## Pydantic Schemas

```
GoalCreate(title)
GoalUpdate(title?, status?)
GoalOut(id, display_id, title, status, created_at, updated_at, task_count?)

TaskCreate(goal_id, title, description?, priority=P2, estimated_hours?, due_date?, scheduled_start?, scheduled_end?)
TaskUpdate(all fields optional)
TaskOut(all fields including display_id)

NoteCreate(parent_type, parent_id, title, content?)
NoteUpdate(title?, content?)
NoteOut(all fields including display_id)

LLMGenerateRequest(goal_id, input_text)
LLMTaskSuggestion(title, description?, priority, estimated_hours?, due_date?)
LLMGenerateResponse(suggestions: list[LLMTaskSuggestion])

SyncExport(markdown: str)
SyncImportRequest(markdown: str)
SyncChange(entity_type, entity_id?, action, summary)
SyncPreviewResponse(changes: list[SyncChange], errors: list[str])
SyncApplyRequest(markdown: str, confirmed: bool)

DailyGoalGroup(goal: GoalOut, tasks: list[TaskOut])
DailyResponse(date, goals: list[DailyGoalGroup], total_estimated_hours, total_scheduled_hours)

CalendarEvent(task_id, display_id, title, goal_title, event_type["scheduled"|"due"], start?, end?, due_date?, status, priority)
CalendarResponse(events: list[CalendarEvent])
```

---

## File Structure

```
backend/
  requirements.txt          # MODIFY — fix UTF-16 → UTF-8, add deps
  alembic.ini               # NEW
  alembic/
    env.py                  # NEW — async migration runner
    versions/               # NEW — generated migrations
  src/
    api.py                  # MODIFY — router includes only
    main.py                 # KEEP
    db.py                   # NEW
    models.py               # NEW
    schemas.py              # NEW
    routers/
      goals.py              # NEW
      tasks.py              # NEW
      notes.py              # NEW
      daily.py              # NEW
      calendar.py           # NEW
      llm.py                # NEW
      sync.py               # NEW
    services/
      llm.py                # NEW
      sync.py               # NEW

api/
  index.py                  # KEEP

frontend/
  vite.config.js            # MODIFY — add Tailwind plugin
  src/
    main.jsx                # MODIFY — router + query client
    index.css               # MODIFY — Tailwind import only
    App.css                 # DELETE
    App.jsx                 # DELETE
    api.js                  # NEW
    router.js               # NEW
    layouts/
      RootLayout.jsx        # NEW
    pages/
      DailyView.jsx         # NEW
      BacklogView.jsx       # NEW
      CalendarView.jsx      # NEW
      GoalDetailView.jsx    # NEW
      SyncView.jsx          # NEW
    components/
      TaskCard.jsx          # NEW
      TaskForm.jsx          # NEW
      GoalCard.jsx          # NEW
      GoalForm.jsx          # NEW
      NoteEditor.jsx        # NEW
      NoteCard.jsx          # NEW
      StatusBadge.jsx       # NEW
      PriorityBadge.jsx     # NEW
      LLMPanel.jsx          # NEW
      Modal.jsx             # NEW
    hooks/
      useGoals.js           # NEW
      useTasks.js           # NEW
      useNotes.js           # NEW
      useDaily.js           # NEW
      useCalendar.js        # NEW
      useLLM.js             # NEW
      useSync.js            # NEW

vercel.json                 # KEEP
```

---

## Phase 1: Foundation

**Goal**: Database connection, models, schemas, and router scaffolding.
**Estimated time**: 3–4 hours.

### Step 1.1 — Fix requirements.txt and add dependencies

Re-save `backend/requirements.txt` as UTF-8 (currently UTF-16 LE BOM).

Add these dependencies:

```
sqlalchemy[asyncio]
asyncpg
alembic
```

### Step 1.2 — Database connection and models

**Create `backend/src/db.py`**:
- Read `DATABASE_URL` from environment
- Create async engine: `pool_size=1, max_overflow=0, pool_pre_ping=True`
- Create `async_sessionmaker` with `expire_on_commit=False`
- Expose `get_db` async generator for FastAPI `Depends()`

**Create `backend/src/models.py`**:
- `Goal` — columns per schema above
- `Task` — columns per schema above, relationship to Goal
- `Note` — polymorphic `parent_type` + `parent_id`, relationship to Goal and Task via `primaryjoin` with `viewonly=True`
- `Config` — key/value pair

**Create `backend/src/schemas.py`**:
- All Pydantic schemas listed in the Pydantic Schemas section above
- Display IDs computed as properties: `G-{id:03d}`, `T-{id:04d}`, `N-{id:03d}`

### Step 1.3 — Alembic setup and initial migration

- Run `alembic init backend/alembic` with async template
- Configure `alembic.ini` to read `DATABASE_URL` from env
- Write async `env.py` that imports models and runs migrations
- Generate initial migration: `alembic revision --autogenerate -m "initial"`
- Apply: `alembic upgrade head`
- Seed: insert `active_goal_limit = "3"` into config table

### Step 1.4 — Refactor api.py to router structure

- Create `backend/src/routers/` directory
- Gut `backend/src/api.py` — replace with `FastAPI()` app + router includes
- Create placeholder routers for each entity that return 501
- `api/index.py` (Vercel entry) stays unchanged — imports `api.app`

### Checkpoint

- Backend starts locally: `cd backend && fastapi dev src/api.py`
- Connects to Neon Postgres
- Empty routers respond with 501
- Swagger UI accessible at `/docs`
- Migration applied, config table seeded

---

## Phase 2: Core CRUD API

**Goal**: Full CRUD for goals, tasks, and notes.
**Estimated time**: 3–4 hours.

### Step 2.1 — Goals CRUD (`backend/src/routers/goals.py`)

| Endpoint | Behavior |
|----------|----------|
| `GET /goals` | List goals, optional `?status=Active` filter, returns `list[GoalOut]` with `task_count` |
| `POST /goals` | Create goal. Enforce active goal limit: query count of active goals, read limit from config table (default 3), raise `HTTPException(409)` if at limit |
| `GET /goals/{id}` | Get single goal with `task_count` |
| `PATCH /goals/{id}` | Update title/status. Enforce limit on activate (not on archive) |

### Step 2.2 — Tasks CRUD (`backend/src/routers/tasks.py`)

| Endpoint | Behavior |
|----------|----------|
| `GET /tasks` | List tasks. Query params: `goal_id`, `status`, `priority`, `due_before`, `due_after`. Filter `WHERE deleted_at IS NULL` |
| `POST /tasks` | Create task. Validate `goal_id` exists and goal is Active |
| `GET /tasks/{id}` | Get single task (filter `deleted_at IS NULL`) |
| `PATCH /tasks/{id}` | Update any field |
| `DELETE /tasks/{id}` | Soft delete: set `deleted_at = now()` |

### Step 2.3 — Notes CRUD (`backend/src/routers/notes.py`)

| Endpoint | Behavior |
|----------|----------|
| `GET /notes` | List notes. Query params: `parent_type`, `parent_id`. Filter `WHERE deleted_at IS NULL` |
| `POST /notes` | Create note. Validate parent exists (check `parent_type` table for `parent_id`) |
| `GET /notes/{id}` | Get single note (filter `deleted_at IS NULL`) |
| `PATCH /notes/{id}` | Update title/content |
| `DELETE /notes/{id}` | Soft delete: set `deleted_at = now()` |

### Checkpoint

- All CRUD endpoints work via Swagger `/docs`
- Create a goal → create tasks under it → create notes on goal and task
- Active goal limit enforced (409 when exceeded)
- Soft delete works (deleted items excluded from list queries)

---

## Phase 3: Frontend Foundation

**Goal**: TanStack Router, TanStack Query, Tailwind, layout, API hooks.
**Estimated time**: 3–4 hours.

### Step 3.1 — Install dependencies and configure Tailwind

```bash
cd frontend
npm install @tanstack/react-router @tanstack/react-query tailwindcss @tailwindcss/vite
```

- Add `@tailwindcss/vite` plugin to `vite.config.js`
- Replace `frontend/src/index.css` contents with `@import "tailwindcss";`
- Delete `frontend/src/App.css`
- Delete demo files: `RandomItem.jsx`, `useRandomItem.js`

### Step 3.2 — Set up router and layout

**Create `frontend/src/router.js`** — code-based TanStack Router route tree:

| Path | Component |
|------|-----------|
| `/` | DailyView |
| `/backlog` | BacklogView |
| `/calendar` | CalendarView |
| `/goals/$goalId` | GoalDetailView |
| `/sync` | SyncView |

**Create `frontend/src/main.jsx`**:
- Mount `QueryClientProvider` wrapping `RouterProvider`

**Create `frontend/src/layouts/RootLayout.jsx`**:
- Sidebar nav: Daily, Backlog, Calendar, Sync, active goals list, New Goal button
- `<Outlet />` for route content

**Create `frontend/src/api.js`**:
- Thin fetch wrapper over `/api/*`
- Methods: `get(path)`, `post(path, body)`, `patch(path, body)`, `del(path)`
- JSON in/out, throw on non-2xx

### Step 3.3 — API hooks

Create all hook files in `frontend/src/hooks/`:

| File | Hooks |
|------|-------|
| `useGoals.js` | list, get, create, update |
| `useTasks.js` | list, get, create, update, delete |
| `useNotes.js` | list, get, create, update, delete |
| `useDaily.js` | get daily data for date |
| `useCalendar.js` | get events for date range |
| `useLLM.js` | generate mutation |
| `useSync.js` | export, preview, apply |

Each hook uses TanStack Query's `useQuery`/`useMutation` with appropriate query keys and invalidation.

### Checkpoint

- App renders with sidebar navigation
- All 5 routes resolve (show placeholder content)
- Hooks importable (no runtime errors)
- Tailwind classes apply correctly

---

## Phase 4: Primary Views

**Goal**: Goal detail, daily planning, and backlog views.
**Estimated time**: 5–6 hours.

### Step 4.1 — Shared components and Goal Detail View

**Build shared components**:

| Component | Purpose |
|-----------|---------|
| `TaskCard.jsx` | Task display: status toggle, priority badge, hours, due date |
| `StatusBadge.jsx` | Colored status pill (Backlog/Doing/Done) |
| `PriorityBadge.jsx` | P1/P2/P3 colored pill |
| `GoalCard.jsx` | Goal summary card |
| `Modal.jsx` | Generic modal wrapper |
| `TaskForm.jsx` | Create/edit task form |
| `GoalForm.jsx` | Create/edit goal form |
| `NoteEditor.jsx` | Markdown textarea for notes |
| `NoteCard.jsx` | Note title + content preview |

**Build `GoalDetailView.jsx`**:
- Goal title (inline editable)
- Status display + archive button
- Task list with filters + create button
- Note list with create button
- Each task clickable/expandable

### Step 4.2 — Daily Planning View

**Backend**: Create `backend/src/routers/daily.py`:

`GET /daily?date=YYYY-MM-DD` returns tasks where:
- `status = Doing`, OR
- `due_date = date`, OR
- `scheduled_start` falls on `date`

Response: `DailyResponse` with tasks grouped by goal, `total_estimated_hours`, `total_scheduled_hours`.

**Frontend**: Build `DailyView.jsx`:
- Date picker (defaults to today)
- Tasks grouped by goal
- Status toggle buttons on each task
- Hour summary bar (estimated vs scheduled)

### Step 4.3 — Backlog View

**Frontend**: Build `BacklogView.jsx`:
- Fetches `GET /tasks?status=Backlog`
- Tasks grouped by goal
- Sorted by priority (P1 first) then due_date (soonest first)
- Quick-promote to Doing button on each task

### Checkpoint

- GoalDetailView: create goal → add tasks → add notes → edit inline → archive
- DailyView: see today's tasks grouped by goal, toggle status, view hour summary
- BacklogView: see all backlog tasks grouped and sorted, promote to Doing

---

## Phase 5: Calendar View

**Goal**: Schedule-X calendar with scheduled blocks and due date markers.
**Estimated time**: 2–3 hours.

### Step 5.1 — Calendar API endpoint

**Create `backend/src/routers/calendar.py`**:

`GET /calendar?start=YYYY-MM-DD&end=YYYY-MM-DD` returns `CalendarResponse`:
- Tasks with `scheduled_start`/`scheduled_end` in range → `event_type: "scheduled"` with `start`/`end`
- Tasks with `due_date` in range but no `scheduled_start` → `event_type: "due"` as all-day marker
- Each event includes: `task_id`, `display_id`, `title`, `goal_title`, `status`, `priority`

### Step 5.2 — Calendar frontend

```bash
cd frontend
npm install @schedule-x/react @schedule-x/calendar @schedule-x/theme-default
```

**Build `CalendarView.jsx`**:
- Map API events to Schedule-X format: `{ id, title, start, end, calendarId }`
- Support month/week/day grid views
- Events color-coded by goal (via `calendarId`)
- Click event → navigate to task detail
- Drag-to-reschedule (updates `scheduled_start`/`scheduled_end` via `PATCH /tasks/{id}`)

### Checkpoint

- Create tasks with `scheduled_start`/`scheduled_end` → appear as time blocks on calendar
- Create tasks with `due_date` only → appear as all-day markers
- Click event → navigates to goal detail view
- Drag event → updates schedule via API

---

## Phase 6: LLM Integration

**Goal**: Generate task suggestions from free-text input via OpenRouter.
**Estimated time**: 2–3 hours.

### Step 6.1 — LLM service

**Create `backend/src/services/llm.py`**:
- `httpx.AsyncClient` POST to `https://openrouter.ai/api/v1/chat/completions`
- Model: `google/gemini-2.0-flash-001`
- `temperature=0.3`
- `response_format: {"type": "json_object"}`
- `timeout=30.0`
- Auth: `OPENROUTER_API_KEY` from env var
- System prompt: given goal title + user input text, return JSON array of task suggestions with fields: `title`, `description`, `priority`, `estimated_hours`, `due_date`

**Create `backend/src/routers/llm.py`**:

| Endpoint | Behavior |
|----------|----------|
| `POST /llm/generate` | Accepts `{ goal_id, input_text }`. Loads goal title from DB. Calls LLM service. Returns `LLMGenerateResponse` with suggestions. Does NOT create tasks — frontend handles acceptance. |

### Step 6.2 — LLM frontend

**Build `LLMPanel.jsx`**:
- Textarea for free-text input
- Generate button (calls `POST /llm/generate`)
- Renders suggestion cards with accept/reject per suggestion
- Accepted suggestions batch-created via `POST /tasks`
- Loading state during generation

**Integrate into `GoalDetailView.jsx`**:
- Add LLMPanel below task list or as expandable section

### Checkpoint

- Navigate to a goal → enter text in LLM panel → click generate
- Suggestions appear as cards
- Accept a suggestion → task created under the goal
- Reject a suggestion → removed from list

---

## Phase 7: Markdown Sync

**Goal**: Export/import system state as structured markdown for LLM workflows.
**Estimated time**: 2–3 hours.

### Step 7.1 — Sync service

**Create `backend/src/services/sync.py`**:

**Export function**: Query active goals + their tasks, format to this structure:

```markdown
# Personal OS Tasks Sync v1

## GOAL G-001 [ACTIVE]
title: Build Personal OS MVP

- [ ] T-1001 | P1 | est: 3h | due: 2026-02-10 | status: Backlog
  title: Define MVP schemas
- [x] T-1002 | P2 | est: 2h | due: 2026-02-11 | status: Done
  title: Implement Calendar view
```

`[x]` = Done, `[ ]` = anything else.

**Parse function**: Regex-based parser (no external libraries) that reads the above format and extracts goals + tasks with their IDs and fields.

**Diff function**: Compare parsed state vs current DB state, produce list of `SyncChange` items describing what would change.

**Create `backend/src/routers/sync.py`**:

| Endpoint | Behavior |
|----------|----------|
| `GET /sync/export` | Returns `SyncExport` with markdown string |
| `POST /sync/preview` | Accepts markdown, returns `SyncPreviewResponse` with changes list + validation errors |
| `POST /sync/apply` | Accepts markdown + `confirmed: true`, re-parses, validates, applies all changes in single DB transaction |

**Import rules**:
- Tasks without goals are rejected
- Notes without parents are rejected
- Active goal limit is enforced
- Invalid changes flagged with error messages

### Step 7.2 — Sync frontend

**Build `SyncView.jsx`**:
- Large textarea editor for markdown
- Export button → populates textarea from `GET /sync/export`
- Preview button → calls `POST /sync/preview`, shows diff below
- Apply button → enabled only after clean preview, calls `POST /sync/apply`
- Copy to clipboard button

### Checkpoint

- Click Export → textarea populated with formatted markdown
- Edit markdown (change a task status, add a new task)
- Click Preview → see list of changes that would be applied
- Click Apply → changes written to DB
- Verify changes reflected in other views (Daily, Backlog, Goal Detail)

---

## Phase 8: Polish and Deploy

**Goal**: Loading states, error handling, responsive design, production deployment.
**Estimated time**: 2–3 hours.

### Step 8.1 — UI polish

- Add loading states using TanStack Query's `isPending`
- Add error handling: inline error messages or toast notifications
- Responsive design: sidebar collapses on mobile, views stack vertically
- Modal polish: transitions, escape-to-close, click-outside-to-close

### Step 8.2 — Deploy to Vercel

- Set environment variables in Vercel dashboard:
  - `DATABASE_URL` — Neon pooled connection string
  - `OPENROUTER_API_KEY` — OpenRouter API key
- Run `vercel deploy`
- Test all endpoints via production Swagger `/docs`
- Test all 5 frontend views on production URL
- Run Alembic migrations locally against Neon (not on Vercel — no CLI access)

### Checkpoint

- All views render with loading → data transitions
- Errors display clearly (network failures, 409 conflicts, validation)
- Mobile-responsive layout
- Production URL fully functional

---

## Key Technical Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Session per request | `pool_size=1, max_overflow=0` | Vercel serverless: one connection per invocation |
| Neon connection | `-pooler` hostname | PgBouncer handles connection pooling server-side |
| Display IDs | Computed from int PK | No extra column, formatted in Pydantic schema layer |
| `scheduled_time` | Split into `scheduled_start` + `scheduled_end` | Calendar blocks need start + end for rendering |
| Config storage | `config` table (key-value) | Avoids hardcoding active goal limit |
| Router style | Code-based TanStack Router | Simpler setup, no Vite plugin, explicit route tree |
| Calendar library | Schedule-X (~30KB) | Lightweight, modern React bindings, MIT license |
| State management | TanStack Query only | Server state via queries + mutations is sufficient |
| LLM integration | Direct httpx → OpenRouter | No SDK needed, httpx already a dependency |
| Markdown sync | In-app textarea (no file system) | Vercel has no persistent filesystem |
| Note polymorphism | `parent_type` + `parent_id` | Flexible, avoids separate join tables |
| Tailwind setup | v4 with Vite plugin | No PostCSS config needed |
| Soft delete | `deleted_at` column | All entities filtered with `WHERE deleted_at IS NULL` |

## Potential Challenges

| Challenge | Mitigation |
|-----------|-----------|
| Vercel cold starts with SQLAlchemy + asyncpg | Module-level engine creation, `pool_pre_ping=True` |
| Alembic migrations in production | Run locally against Neon directly, not on Vercel |
| `requirements.txt` is UTF-16 encoded | Re-save as UTF-8 in Phase 1 |
| OpenRouter response unpredictability | `response_format: json_object` + try/except parsing |
| Schedule-X styling conflicts with Tailwind | Import Schedule-X default theme CSS alongside Tailwind |
| Vercel `excludeFiles` pattern | `backend/{*,!(src)/**}` already includes `routers/` and `services/` inside `backend/src/` |

## Verification Checklist

1. **Backend**: `cd backend && fastapi dev src/api.py` → hit `/docs`, test all endpoints via Swagger
2. **Frontend**: `cd frontend && npm run dev` → navigate all 5 routes, CRUD goals/tasks/notes
3. **Calendar**: Create tasks with `scheduled_start`/`scheduled_end` → verify they render on calendar
4. **LLM**: Enter text on GoalDetailView → verify suggestions appear → accept one → task created
5. **Sync**: Export → verify markdown format → edit in textarea → preview → apply → verify DB updated
6. **Deploy**: `vercel deploy`, set env vars, test all views on production URL
