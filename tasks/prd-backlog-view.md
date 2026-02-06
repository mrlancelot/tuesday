[PRD]
# PRD: Goal-Based Backlog View

## Overview
The backlog view (`/backlog`) displays all active goals as Kanban-style columns, each containing its backlog tasks as draggable cards. Includes a top navigation bar, view switcher (Board/List), filter/sort controls, and a placeholder column for creating new goals.

Reference: `UX/goal-based_backlog_view/screen.png`

## Goals
- Visualize all backlog tasks organized by their parent goal
- Support Board (Kanban) and List view modes
- Enable quick task creation within each goal column
- Allow filtering by status and sorting by priority
- Provide a clear affordance for creating new goals

## Quality Gates
Manual browser verification for every user story:
- Visually verify in browser that the component matches the Figma screen
- Test all interactive states (hover, active, drag)

## User Stories

### US-001: Build TopBar component
**Description:** As a user, I want a persistent top navigation bar with app branding, nav links, search, and quick actions.

**Acceptance Criteria:**
- [ ] Full-width, `bg-white border-b-2 border-retro-border`, sticky top
- [ ] Left group: app icon (`size-8 bg-primary border-2 shadow-hard-sm`) + "Personal OS v1.0" title
- [ ] Nav links: File, Edit, View, Window, Help (hidden on mobile, `border-l-2` separator)
- [ ] Right group: search input (`h-9 border-2 shadow-hard-sm placeholder-[#222222]/40`) + "New Goal" button (`bg-primary text-white border-2 shadow-hard-sm`) + user avatar (`size-9 border-2 shadow-hard-sm`)
- [ ] Search has magnifying glass icon positioned absolute left
- [ ] "New Goal" button has + icon before text

### US-002: Build ViewSwitcher toolbar
**Description:** As a user, I want to toggle between Board and List views and apply filters/sorts.

**Acceptance Criteria:**
- [ ] Below TopBar: `bg-white/50 backdrop-blur-sm border-b-2 border-retro-border/20`
- [ ] Left group: "VIEWS" label + Board button (active: `bg-white border-2 shadow-hard-sm`) + List button (inactive: transparent)
- [ ] Separator: `h-6 w-px bg-[#222222]/20`
- [ ] Filter button: filter icon + "Filter: Active" text
- [ ] Sort button: sort icon + "Sort: Priority" text
- [ ] Right side: "System Backlog // User: Admin" label
- [ ] Board view is default active state

### US-003: Build GoalColumn component
**Description:** As a user, I want each goal displayed as a vertical column containing its tasks.

**Acceptance Criteria:**
- [ ] Column width: `w-80`, full height
- [ ] Column header: goal ID (`font-mono text-xs`) + goal title (`font-bold text-sm truncate`)
- [ ] First/active goal header: `bg-primary text-white`, others: `bg-white text-[#222222]`
- [ ] Header has minimize/maximize icon buttons (small `size-3.5 border border-white`)
- [ ] Body: `bg-white/50 border-2 border-retro-border shadow-hard` with scrollable card area
- [ ] Footer: "Add Task" button (`w-full hover:bg-gray-50 hover:text-primary hover:border-primary/20`)
- [ ] Cards have `space-y-4` gap within the scrollable area

### US-004: Build BacklogTaskCard component
**Description:** As a user, I want each task shown as a card with key info at a glance.

**Acceptance Criteria:**
- [ ] Container: `bg-white border-2 border-retro-border p-3 shadow-hard hover:shadow-hard-hover cursor-grab active:cursor-grabbing`
- [ ] Top row: task ID (`text-[10px] font-mono`) + priority badge
- [ ] Priority badge colors: High=`bg-red-100`, Med=`bg-yellow-100`, Low=`bg-green-100` — all with `border border-retro-border text-[10px] font-bold uppercase`
- [ ] Title: `font-bold text-sm leading-tight`
- [ ] Description (optional): `text-xs text-[#222222]/70 line-clamp-2` (max 2 lines)
- [ ] Tags row (optional): tag pills (`text-[10px] bg-gray-100 border border-retro-border`)
- [ ] Footer row: `border-t border-[#222222]/10 pt-2` with calendar icon + date + assignee avatar/initials
- [ ] Avatar: `size-5 rounded-full border border-retro-border` or initials circle

### US-005: Build EmptyColumnState component
**Description:** As a user, I want to see a clear empty state when a goal has no more tasks.

**Acceptance Criteria:**
- [ ] Centered vertically in column: `py-8 text-center opacity-60`
- [ ] Dashed icon box: `size-12 border-2 border-dashed border-[#222222] rounded-lg` with inventory icon
- [ ] Text: "No more tasks" in `text-xs font-bold`

### US-006: Build CreateGoalPlaceholder column
**Description:** As a user, I want a visual affordance at the end of columns to create a new goal.

**Acceptance Criteria:**
- [ ] Same width as goal columns (`w-80`), `opacity-60 hover:opacity-100`
- [ ] Dashed border container: `border-2 border-dashed border-[#222222]/40 bg-white/30 h-[200px]`
- [ ] Center: add icon (`size-12 border-2`) + "Create New Goal Window" text
- [ ] Hover: `hover:bg-white/50 hover:border-primary` with icon and text turning primary
- [ ] Click opens GoalForm modal

### US-007: Build BacklogStatusFooter
**Description:** As a user, I want a status bar at the bottom of the backlog view.

**Acceptance Criteria:**
- [ ] `bg-white border-t-2 border-retro-border`
- [ ] Left: "READY" + "MEM: 640K OK" (hidden on mobile)
- [ ] Right: "X: 1024 Y: 768" coordinates
- [ ] All text in `font-mono text-[11px] text-[#222222]/60`

### US-008: Assemble BacklogView page
**Description:** As a user, I want the complete backlog view with all components wired to data.

**Acceptance Criteria:**
- [ ] Route: `/backlog` renders BacklogView
- [ ] Layout: TopBar + ViewSwitcher + horizontal scrolling main area with GoalColumns + StatusFooter
- [ ] Main area: `overflow-x-auto overflow-y-hidden` with dot pattern background
- [ ] Columns laid out with `flex gap-8 min-w-max`
- [ ] Data: `GET /goals?status=Active` for columns, `GET /tasks?status=Backlog&goal_id={id}` per column
- [ ] Tasks sorted by priority (P1 first) then due_date (soonest first)
- [ ] Clicking a task card navigates to task detail view
- [ ] "Add Task" opens TaskForm modal scoped to that goal

## Functional Requirements
- FR-1: Each goal column must fetch and display only its own backlog tasks
- FR-2: Board view must horizontally scroll when columns exceed viewport
- FR-3: "Add Task" must pre-fill the goal_id in the TaskForm
- FR-4: New Goal placeholder must open GoalForm and create goal via POST /goals
- FR-5: Task cards must show tags when present on the task
- FR-6: Priority badge text maps: P1="High", P2="Med", P3="Low"

## Non-Goals
- No drag-and-drop between columns (future enhancement)
- No List view implementation in this PRD (Board view only)
- No real-time updates via WebSocket
- No bulk task operations

## Technical Considerations
- Horizontal scroll container needs custom retro scrollbar CSS
- Dot pattern background via CSS: `radial-gradient(#222222 1px, transparent 1px) / 20px 20px` at `opacity-[0.05]`
- Shadow tokens: `shadow-hard: 4px 4px 0px 0px #222222`, `shadow-hard-sm: 2px 2px`, `shadow-hard-hover: 6px 6px`
- Tailwind custom colors: `primary: #4A90E2`, `warm-beige: #F9F4ED`, `retro-border: #222222`

## Success Metrics
- All goal columns render with correct task cards
- View matches the Figma backlog screen
- "Add Task" and "New Goal" flows work end-to-end
- Horizontal scrolling is smooth with retro scrollbar

## Open Questions
- Should List view be a separate PRD or added as a follow-up story here?
[/PRD]
