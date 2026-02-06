[PRD]
# PRD: AI Task Approval Interface

## Overview
The AI task approval interface is a modal/page that displays LLM-generated task suggestions in an editable table. Users can review, edit, approve, or reject each suggestion before importing them into the system. Triggered from the GoalDetailView via the LLM panel.

Reference: `UX/ai_task_approval_interface/screen.png`

## Goals
- Display LLM-generated task suggestions in an editable review table
- Allow per-task approval/rejection with visual feedback
- Let users edit task fields before approving
- Provide batch import with explicit confirmation

## Quality Gates
Manual browser verification for every user story:
- Visually verify in browser that the component matches the Figma screen
- Test approve/reject/edit flows visually

## User Stories

### US-001: Build AIWindowFrame component
**Description:** As a user, I want the AI interface wrapped in a retro window frame with clear identity.

**Acceptance Criteria:**
- [ ] Outer container: `max-w-[1024px] border-2 border-[#222222] bg-white shadow-retro rounded-lg`
- [ ] Header bar: `bg-[#e7ebf3] border-b-2 border-[#222222]` with AI icon (`size-8 border-2 shadow-retro`) + "AI Task Proposer v1.0.4" title
- [ ] Window control buttons: minimize, maximize, close (close is `bg-reject`)
- [ ] Dot pattern background behind window: `radial-gradient(#cfd7e7 1px, transparent 1px) / 16px 16px`

### US-002: Build ReviewHeader component
**Description:** As a user, I want to see what the AI generated and from what source.

**Acceptance Criteria:**
- [ ] Title: "Review Generated Tasks" in `text-2xl font-bold`
- [ ] Subtitle: "Draft tasks extracted from '{source name}'" in gray
- [ ] "Pending Approval" badge: `bg-yellow-100 border-2 text-xs font-bold uppercase` with warning icon

### US-003: Build SourceContextSnippet component
**Description:** As a user, I want to see the original text that was fed to the LLM.

**Acceptance Criteria:**
- [ ] Label: "Source Context Snippet" with document icon, `text-sm font-bold uppercase`
- [ ] Readonly textarea: `border-2 shadow-retro font-mono text-sm h-24 bg-[#f8f9fc]` with the input text
- [ ] "Read Only" indicator: positioned bottom-right, `text-[10px] uppercase opacity-50`

### US-004: Build TaskSuggestionTable component
**Description:** As a user, I want to see suggestions in a table where I can edit each field.

**Acceptance Criteria:**
- [ ] Container: `border-2 shadow-retro rounded overflow-hidden`
- [ ] Table header: `bg-primary/10 border-b-2` with columns: Task Title, Goal, Priority, Est. Hrs, Action
- [ ] Column headers: `font-bold uppercase tracking-wider text-sm`

### US-005: Build TaskSuggestionRow component (active state)
**Description:** As a user, I want each pending task row to have editable fields and approve/reject buttons.

**Acceptance Criteria:**
- [ ] Row: `hover:bg-blue-50/50` transition
- [ ] Title cell: editable text input (`bg-transparent border-b border-transparent focus:border-primary font-bold text-base`)
- [ ] Goal cell: select dropdown (`border-2 shadow-retro appearance-none`) with goal options + expand_more icon
- [ ] Priority cell: colored dot indicator (red=High, yellow=Medium, blue=Low) + select dropdown
- [ ] Est. Hrs cell: number input (`w-20 border-2 shadow-retro-sm font-mono text-right`)
- [ ] Action cell: approve button (`size-8 bg-approve border-2 shadow-retro` with check icon) + reject button (`size-8 bg-white border-2 shadow-retro` with close icon in red)
- [ ] Approved button fills green, rejected button fills red

### US-006: Build RejectedTaskRow component
**Description:** As a user, I want rejected tasks to appear visually distinct with an option to undo.

**Acceptance Criteria:**
- [ ] Row: `bg-gray-100 opacity-60 hover:opacity-100`
- [ ] Title: `line-through` with a red strike line across (`absolute inset-x-0 h-[2px] bg-reject`)
- [ ] All fields disabled/grayed out
- [ ] "Rejected" badge: `text-xs text-reject border border-reject bg-red-50 rounded`
- [ ] Undo button: `size-8 border-2 bg-white shadow-sm` with undo icon

### US-007: Build ConfirmFooter component
**Description:** As a user, I want to confirm my selections before importing tasks.

**Acceptance Criteria:**
- [ ] Container: `border-t-2 bg-[#e7ebf3] p-4` flex row
- [ ] Left: custom checkbox (`size-6 border-2 shadow-retro` with check on checked) + "Confirm selection" label + "I verify these tasks are ready for the database" sublabel
- [ ] Right: "Discard" button (outline, `border-2 shadow-retro h-12` with delete_sweep icon) + "Import Tasks" button (`bg-primary text-white h-12 shadow-retro` with save_alt icon)
- [ ] Import button disabled until confirmation checkbox is checked

### US-008: Assemble AI Task Approval flow
**Description:** As a user, I want the full approval flow from LLM generation to task import.

**Acceptance Criteria:**
- [ ] Triggered from GoalDetailView LLM panel "Generate" button
- [ ] Calls `POST /llm/generate` with `{ goal_id, input_text }`
- [ ] Opens approval interface with suggestions populated in table
- [ ] User edits fields, approves/rejects each row
- [ ] On "Import Tasks": batch `POST /tasks` for each approved row
- [ ] Success: close interface, invalidate tasks query, return to goal detail
- [ ] Discard: close interface without creating tasks

## Functional Requirements
- FR-1: Table must populate from `LLMGenerateResponse.suggestions`
- FR-2: Goal dropdown must list active goals from `GET /goals?status=Active`
- FR-3: Approved tasks must be created via `POST /tasks` with fields from the edited row
- FR-4: Rejected tasks must NOT be created
- FR-5: "Import Tasks" button must be disabled until confirmation checkbox is checked
- FR-6: Undo on rejected row must restore it to pending/editable state
- FR-7: All field edits must be captured and used when creating the task

## Non-Goals
- No auto-approval option
- No saving suggestions for later review
- No editing the source context
- No regeneration from within the approval interface

## Technical Considerations
- Font: Space Grotesk for this view (unique to AI interface)
- Colors: `primary: #135bec`, `approve: #6FCF97`, `reject: #E94F37`
- State management: local React state for row approval/rejection status
- Batch create: `Promise.all` on approved rows calling `POST /tasks`

## Success Metrics
- LLM suggestions render in editable table
- Approve/reject visual states work correctly
- Imported tasks appear in the system
- Rejected tasks are excluded

## Open Questions
- Should this be a modal overlay or a separate route/page?
[/PRD]
