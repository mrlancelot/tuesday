[PRD]
# PRD: Goal & Knowledge Detail View

## Overview
The goal detail view (`/goals/$goalId`) is a three-panel layout: left sidebar (workspace navigation), middle panel (goal metadata, progress, linked tasks), and right panel (note editor with rich markdown editing). This is the primary workspace for managing a goal and its associated knowledge.

Reference: `UX/goal_&_knowledge_detail/screen.png`

## Goals
- Display full goal details with progress tracking
- List and manage linked tasks with checkbox completion
- Provide a rich markdown note editor linked to the goal
- Navigate between goals and quick links via sidebar

## Quality Gates
Manual browser verification for every user story:
- Visually verify in browser that the component matches the Figma screen
- Test all interactive states (hover, active, edit)

## User Stories

### US-001: Build DetailTopNav component
**Description:** As a user, I want a top navigation bar with app branding, section tabs, search, and profile.

**Acceptance Criteria:**
- [ ] Full-width: `bg-white border-b-2 border-retro-border`
- [ ] Left: app icon (`size-8 bg-primary text-white border-2 shadow-retro-sm`) + "RetroOS" title (`text-xl font-extrabold uppercase`)
- [ ] Nav tabs: Dashboard, Goals (active: `text-primary border-b-2 border-primary`), Knowledge, Calendar — all uppercase, bold
- [ ] Right: search input (`border-2 shadow-retro-sm placeholder="Search system (Cmd+K)"`) + notification bell with blue dot + user avatar (`size-9 border-2 shadow-retro-sm`)

### US-002: Build WorkspaceSidebar component
**Description:** As a user, I want a sidebar listing my workspace goals and quick links.

**Acceptance Criteria:**
- [ ] Width: `w-64`, hidden below xl breakpoint
- [ ] Background: `bg-[#F9F4ED] border-r-2 border-retro-border`
- [ ] Top: "New Item" button (`bg-primary text-white border-2 shadow-retro w-full`) with add icon
- [ ] Workspace section: "WORKSPACE" heading (`text-xs font-black uppercase tracking-wider`)
- [ ] Goal items: flag icon + "GOAL-{id}: {title}" — active item has `bg-white border-2 shadow-retro-sm`, others are transparent with hover state
- [ ] Quick Links section: "QUICK LINKS" heading + Favorites (star icon) + All Notes (article icon)
- [ ] Data: `GET /goals?status=Active`

### US-003: Build GoalDetailPanel component
**Description:** As a user, I want a panel showing goal metadata, progress bar, and linked tasks.

**Acceptance Criteria:**
- [ ] Width: `w-[420px]` on large screens, full width on mobile
- [ ] Header: breadcrumb ("Goals > GOAL-{id}") + goal title (`text-2xl font-extrabold`) + more button
- [ ] Status badges row: Active (green dot + "Active"), priority ("High Priority" with ! icon), due date (calendar icon + date) — all `border-2 shadow-retro-sm text-xs font-bold uppercase`
- [ ] Progress section: "PROGRESS" label + percentage badge (`border shadow-retro-sm`) + progress bar (`h-4 border-2 border-retro-border`) with diagonal stripe pattern overlay at 30% opacity
- [ ] Linked Tasks section: "LINKED TASKS" heading + add button
- [ ] Each task item: custom checkbox (unchecked: `border-2 bg-white`, checked: `bg-gray-500`) + task title + optional tag badge
- [ ] Completed tasks: gray checkbox + strikethrough gray text + dashed border
- [ ] Active tasks: solid border + drag handle on hover (`opacity-0 group-hover:opacity-100`)
- [ ] Team section: "TEAM" heading + overlapping avatar stack (`-space-x-2 ring-2`) + "+N" button

### US-004: Build NoteEditorToolbar component
**Description:** As a user, I want a formatting toolbar above the note content area.

**Acceptance Criteria:**
- [ ] Sticky top: `border-b-2 border-retro-border bg-white`
- [ ] Left label: document icon + "Editor" text (`text-xs font-bold uppercase`)
- [ ] Button groups separated by `w-0.5 h-6 bg-retro-border` dividers
- [ ] Group 1: Bold, Italic, Underline — each `p-1.5 hover:bg-background-light hover:border-2 hover:border-retro-border`
- [ ] Group 2: H1 (title icon), Link, Code
- [ ] Right side: "Last saved 2m ago" text + "Save Changes" button (`bg-primary text-white border-2 shadow-retro text-xs font-bold uppercase`)

### US-005: Build NoteContent area
**Description:** As a user, I want a rich markdown rendering area for the note linked to this goal.

**Acceptance Criteria:**
- [ ] Top metadata: note ID badge (`font-mono border-2 shadow-retro-sm` e.g. "N-101") + "Linked to GOAL-{id}" link
- [ ] Title: `text-5xl font-extrabold tracking-tight`
- [ ] Subtitle: `text-xl font-medium`
- [ ] Markdown content rendering with proper CSS:
  - h2: `font-weight-700, border-bottom-2, padding-bottom-0.5rem`
  - paragraphs: `line-height-1.6, font-weight-500`
  - ul: `list-style-type: square`
  - inline code: `bg-[#F9F4ED] border-1 border-[#222222] text-[#c0392b]`
  - code blocks: `border-2 border-[#222222] shadow-retro bg-white`
  - images: `border-2 border-retro-border shadow-retro` with caption badge
- [ ] Footer metadata: "Created By" with avatar + name, Tags row with `#tag` pills (`border-2 shadow-retro-sm hover:translate-y-0.5`)
- [ ] Data: `GET /notes?parent_type=Goal&parent_id={goalId}` for first note

### US-006: Assemble GoalDetailView page
**Description:** As a user, I want the full goal detail page assembled with all panels.

**Acceptance Criteria:**
- [ ] Route: `/goals/$goalId` renders GoalDetailView
- [ ] Layout: DetailTopNav + (WorkspaceSidebar | GoalDetailPanel | NoteEditorToolbar + NoteContent)
- [ ] Three-panel responsive: sidebar hidden on <xl, detail panel takes 420px, note editor fills rest
- [ ] Goal data from `GET /goals/{id}`, tasks from `GET /tasks?goal_id={id}`, notes from `GET /notes?parent_type=Goal&parent_id={id}`
- [ ] Clicking task checkbox toggles task status via `PATCH /tasks/{id}`
- [ ] "New Item" button opens a choice: New Task or New Note
- [ ] Task add button in linked tasks section opens TaskForm pre-filled with goal_id

## Functional Requirements
- FR-1: Goal title must be inline editable (click to edit, blur to save via PATCH)
- FR-2: Task checkboxes must toggle between Doing and Done states
- FR-3: Note content must render markdown with the specified CSS styles
- FR-4: "Save Changes" must PATCH the note content
- FR-5: Progress percentage must be computed as completed tasks / total tasks
- FR-6: Tags must be clickable (future: filter by tag)
- FR-7: Breadcrumb "Goals" link navigates back to backlog

## Non-Goals
- No real-time collaborative editing
- No WYSIWYG editor — markdown textarea with preview
- No file upload for images (use external URLs)
- No note version history

## Technical Considerations
- Markdown rendering: use a simple markdown-to-HTML converter or render raw markdown in a textarea
- Custom checkbox styling requires `appearance-none` + peer-checked pattern
- Diagonal stripe progress pattern: `repeating-linear-gradient(45deg, ...)` at `background-size: 10px 10px`
- Note editor is a `<textarea>` in edit mode, rendered HTML in preview mode
- Avatar stack uses negative margin `-space-x-2` with `ring-2 ring-retro-border`

## Success Metrics
- Three-panel layout renders correctly at all breakpoints
- Goal metadata, tasks, and notes load from API
- Task completion toggles work
- Note editing and saving works

## Open Questions
- Should the note editor support live preview or toggle between edit/preview?
[/PRD]
