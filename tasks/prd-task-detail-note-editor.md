[PRD]
# PRD: Task Detail & Note Editor

## Overview
The task detail view displays a single task's full information including a linked note editor (markdown with checklist), workflow controls, time tracking, and tags. Opened from any task card across the app.

Reference: `UX/task_detail_&_note_editor/screen.png`

## Goals
- Display complete task information with all metadata
- Provide a rich markdown note editor linked to the task
- Enable workflow state transitions (Doing, Done, Backlog)
- Track time spent with a visual progress bar
- Support task tagging

## Quality Gates
Manual browser verification for every user story:
- Visually verify in browser that the component matches the Figma screen
- Test editing, workflow, and time tracking flows visually

## User Stories

### US-001: Build TaskWindowFrame component
**Description:** As a user, I want the task detail in a retro window frame showing the task ID and title.

**Acceptance Criteria:**
- [ ] Container: `max-w-6xl border-retro border-retro-border shadow-retro bg-white`
- [ ] Title bar: `bg-primary` with calendar_view_day icon + "Task: T-{id} - {title}" in white bold uppercase
- [ ] Window buttons: minimize/maximize/close (`w-6 h-6 bg-[#c0c0c0] border-retro`) with Win95 press animation
- [ ] Close button: `hover:bg-red-200`

### US-002: Build TaskMetadataBar component
**Description:** As a user, I want to see task metadata (goal, status, priority) at a glance.

**Acceptance Criteria:**
- [ ] Container: `bg-[#f0f0f0] border-b-retro border-retro-border px-4 py-3`
- [ ] Three metadata badges in flex row:
  - Goal: "GOAL" label + linked goal name (`text-primary hover:underline font-bold`) inside `border-retro shadow-retro-sm`
  - Status: "STATUS" label + colored dot + status text (Backlog=gray, Doing=amber, Done=green)
  - Priority: "PRIORITY" label + priority badge (P1=`bg-red-100`, P2=`bg-orange-100`, P3=`bg-green-100`) with `border-2 shadow-[1px_1px]`
- [ ] Right side: "ID: T-{id}" in `font-mono text-xs text-gray-500`
- [ ] Clicking goal link navigates to `/goals/$goalId`

### US-003: Build TaskEditorToolbar component
**Description:** As a user, I want a formatting toolbar for the task's note content.

**Acceptance Criteria:**
- [ ] Container: `bg-[#e0e0e0] border-b-retro border-retro-border p-2`
- [ ] Button groups with `w-[2px] h-6 bg-gray-400` dividers:
  - Group 1: Bold, Italic, Underline
  - Group 2: H1 (title), Quote
  - Group 3: List, Checklist
  - Standalone: Link (pushed right with `ml-auto`)
- [ ] Each button: `p-1.5 hover:bg-white hover:border-retro-border` with Material Symbol icon

### US-004: Build TaskNoteContent component
**Description:** As a user, I want a markdown content area with checklist support.

**Acceptance Criteria:**
- [ ] Linked note badge: `bg-[#fff9c4] text-[#8d6e63] border border-[#d7ccc8] font-mono` positioned top-right ("Linked Note: N-{id}")
- [ ] Markdown rendering:
  - h1: `text-1.5rem font-bold`
  - Paragraphs with inline `<code>` (`bg-#eee border border-#ccc font-mono`)
  - h2: `text-1.25rem font-semibold`
  - Bulleted lists: `list-disc pl-5`
- [ ] Checklist items: custom retro checkboxes (`appearance-none w-16px h-16px border-2 border-[#222222] shadow-[2px_2px_0_#c0c0c0]`)
  - Checked: checkmark `::after` + `line-through text-gray-500`
  - Unchecked: white background + bold text
- [ ] Footer: "Last edited by {user} on {date}" in `text-gray-400 italic border-t-2 border-dashed`
- [ ] Data: `GET /notes?parent_type=Task&parent_id={taskId}`

### US-005: Build TaskEditorStatusBar component
**Description:** As a user, I want a status bar showing cursor position and file type.

**Acceptance Criteria:**
- [ ] `bg-[#f0f0f0] border-t-retro border-retro-border px-3 py-1`
- [ ] Three items: "Line N, Column M" + "UTF-8" + "Markdown"
- [ ] All in `font-mono text-xs text-gray-600`

### US-006: Build WorkflowSection component
**Description:** As a user, I want buttons to transition the task between states.

**Acceptance Criteria:**
- [ ] In right sidebar under "WORKFLOW" heading (`text-xs font-bold uppercase tracking-widest` with tune icon)
- [ ] "Move to Done" button: `w-full border-retro shadow-retro` with green check_circle icon + bold text
- [ ] "Move to Backlog" button: `w-full border-retro shadow-retro` with gray archive icon + bold text
- [ ] Hover: `translate-x-[2px] translate-y-[2px] shadow-none`
- [ ] Clicking "Move to Done" calls `PATCH /tasks/{id}` with `status: Done`
- [ ] Clicking "Move to Backlog" calls `PATCH /tasks/{id}` with `status: Backlog`
- [ ] Button labels change based on current status (if Done, show "Move to Doing")

### US-007: Build TimeTrackingSection component
**Description:** As a user, I want to track time spent on a task with a visual progress bar.

**Acceptance Criteria:**
- [ ] Under "TIME TRACKING" heading with schedule icon
- [ ] Stats card: `border-retro shadow-retro-sm p-3`
  - "Total Spent" label + time display (`font-mono font-bold text-lg text-primary` e.g. "1h 45m")
  - Progress bar: `h-2 border border-retro-border` with primary fill (width = spent/estimated)
  - Scale labels: "0h" left + "Est: 2.5h" right (`text-[10px] font-mono`)
- [ ] Input row: two inputs side by side
  - "ADD TIME": text input (`border-retro font-mono` placeholder "30m")
  - "ESTIMATE": text input pre-filled with estimate value
- [ ] "START TIMER" button: `bg-primary text-white border-retro shadow-retro w-full` with play_arrow icon, bold uppercase
- [ ] Adding time: parses input (e.g. "30m", "1h") and updates via API

### US-008: Build TagsSection component
**Description:** As a user, I want to add and remove tags on a task.

**Acceptance Criteria:**
- [ ] Under "TAGS" heading with label icon
- [ ] Tag pills: `inline-flex px-2 py-0.5 text-xs font-medium border border-retro-border shadow-[2px_2px_rgba(34,34,34,0.1)]`
- [ ] Tag colors: yellow (`bg-yellow-100 text-yellow-800`), blue (`bg-blue-100 text-blue-800`)
- [ ] Each tag has a close/remove button (`hover:text-red-600`)
- [ ] Add tag input: `border-retro font-mono` with add icon prefix and "Add tag..." placeholder
- [ ] Submit on Enter: creates tag on the task

### US-009: Build DeleteTaskAction component
**Description:** As a user, I want to soft-delete a task from the detail view.

**Acceptance Criteria:**
- [ ] Positioned at bottom of sidebar: `mt-auto pt-4 text-center`
- [ ] "Delete Task" link: `text-xs text-gray-500 hover:text-primary underline decoration-dotted`
- [ ] Click triggers confirmation, then calls `DELETE /tasks/{id}` (soft delete)
- [ ] On success: navigate back to previous view

### US-010: Assemble TaskDetailView
**Description:** As a user, I want the full task detail page assembled with all components.

**Acceptance Criteria:**
- [ ] Opens when clicking any task card in the app (as modal or navigated view)
- [ ] Layout: TaskWindowFrame > TaskMetadataBar + (TaskEditorToolbar + TaskNoteContent + TaskEditorStatusBar | Sidebar with Workflow + TimeTracking + Tags + Delete)
- [ ] Sidebar width: `w-72` on large screens, full width stacked on mobile
- [ ] HR dividers between sidebar sections: `border-t-2 border-gray-300 border-b border-white`
- [ ] Data: `GET /tasks/{id}` for task, `GET /notes?parent_type=Task&parent_id={id}` for linked note
- [ ] All mutations invalidate relevant TanStack Query caches

## Functional Requirements
- FR-1: Workflow buttons must update task status via PATCH
- FR-2: Time tracking must display accurate spent vs estimated
- FR-3: Checklist checkbox toggles must persist (update note content)
- FR-4: Tags must be addable and removable
- FR-5: Delete must soft-delete and navigate away
- FR-6: Note content must be editable and saveable
- FR-7: Linked note badge must show the correct note ID
- FR-8: Goal link in metadata must navigate to goal detail

## Non-Goals
- No real-time timer (just manual time entry for now)
- No file attachments
- No task comments/activity log
- No subtask creation from within this view

## Technical Considerations
- Font: Work Sans
- Colors: `primary: #3e8eef`, `retro-border: #222222`, `background-light: #F9F4ED`
- Shadow: `retro: 4px 4px 0px 0px #222222`, `retro-sm: 2px 2px`
- Custom checkbox CSS: `appearance:none` with `::after` for checkmark
- Time parsing: simple regex for "Xh Ym" or "Xm" format
- Tags: stored as a JSON array field on the task (or separate tags table — TBD)

## Success Metrics
- Task detail loads with all metadata, note content, and sidebar sections
- Workflow transitions work correctly
- Time tracking displays and updates
- Tags can be added/removed
- Visual match with Figma screen

## Open Questions
- Should tags be a new column on the tasks table or a separate tags/task_tags table?
- Should the timer be a real countdown or just a manual log entry?
[/PRD]
