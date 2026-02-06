# Personal OS PRD

## 1. Overview

Personal OS is a single-user task and knowledge management system inspired by Jira and Confluence. It enforces intentional work through mandatory goals, structured tasks, and attached notes. The system is designed to be used to build itself and supports external LLM-driven workflows through a Markdown sync file.

The product is explicitly scoped for personal use and optimized for clarity, control, and extensibility rather than collaboration.

---

## 2. Core Principles

- Single user only
- Goals are mandatory for all work
- Notes must belong to a goal or task
- Manual control over task state
- Calendar is both a planning and visibility tool
- One unified system, no silos
- System must be usable to build its own future versions

---

## 3. Objects and Data Model

### 3.1 Goal

**Description**  
Represents a high-level outcome. All work must map to a goal.

**Constraints**
- Hard limit on active goals (configurable, default = 3)
- Goals may exist without tasks
- Goals can be archived but not deleted

**Fields**
- id (G-XXX)
- title
- status (Active, Archived)
- created_at
- updated_at

---

### 3.2 Task

**Description**  
Represents a unit of work required to advance a goal.

**Constraints**
- Every task must belong to exactly one goal
- Tasks cannot exist without a goal
- Task state transitions are manual

**Fields**
- id (T-XXXX)
- goal_id (required)
- title
- description
- status (Backlog, Doing, Done)
- priority (P1, P2, P3)
- estimated_hours (numeric)
- due_date
- scheduled_time (optional calendar block)
- created_at
- updated_at

---

### 3.3 Note

**Description**  
A wiki-style page used for documentation, planning, or thinking.

**Constraints**
- Every note must belong to either a goal or a task
- Notes cannot exist standalone

**Fields**
- id (N-XXX)
- parent_type (Goal | Task)
- parent_id
- title
- content (Markdown)
- created_at
- updated_at

---

## 4. Views and Navigation

### 4.1 Daily Planning View
- Displays tasks planned or scheduled for the current day
- Allows manual status changes
- Shows estimated hours vs scheduled hours

### 4.2 Backlog View
- Displays all tasks in Backlog status
- Grouped by goal
- Sorted by priority and due date

### 4.3 Calendar View
- Displays scheduled task blocks
- Shows due dates for unscheduled tasks
- Supports both planning and visibility

### 4.4 Goal Detail View
- Goal metadata
- Linked tasks
- Linked notes

---

## 5. LLM Support (Phase 1)

### Capabilities
- Generate task drafts from:
  - Plain text input
  - Existing notes
- Propose:
  - task titles
  - estimated hours
  - priorities
  - due dates

### Constraints
- LLM cannot create tasks without goal assignment
- LLM cannot change task status automatically
- All LLM-generated tasks require user approval

---

## 6. Markdown Sync File (`tasks.md`)

### Purpose
Provide a portable, LLM-friendly interface for updating goals and tasks using external tools such as Claude Code or Codex.

### Source of Truth
- The application is the source of truth
- `tasks.md` is a synchronization interface

---

### 6.1 Export Behavior
- App exports current state to `tasks.md`
- File contains:
  - active goals
  - tasks grouped by goal
  - note references
- Each entity has a stable ID

---

### 6.2 Import Behavior
- App parses `tasks.md`
- Displays a change preview
- Applies changes after user confirmation

### Import Rules
- Tasks without goals are rejected
- Notes without parents are rejected
- Active goal limit is enforced
- Invalid changes are flagged for user resolution

---

### 6.3 `tasks.md` Format

```md
# Personal OS Tasks Sync v1

## GOAL G-001 [ACTIVE]
title: Build Personal OS MVP

- [ ] T-1001 | P1 | est: 3h | due: 2026-02-10 | status: Backlog
  title: Define MVP schemas
- [ ] T-1002 | P2 | est: 2h | due: 2026-02-11 | status: Backlog
  title: Implement Calendar view

## GOAL G-002 [ACTIVE]
title: Health baseline

- [ ] T-2001 | P1 | est: 1h | due: 2026-02-07 | status: Doing
  title: Book annual physical
