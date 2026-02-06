[PRD]
# PRD: Daily Planning View

## Overview
The daily planner is the default landing screen (`/`). It shows the user's active task, scheduled tasks for the day, and a quick notes section. The layout uses a vertical goal sidebar on the left and a main content area styled as a retro OS window.

Reference: `UX/daily_planning_view/screen.png`

## Goals
- Provide a focused single-screen view of today's work
- Show the currently active "Doing" task prominently with progress tracking
- List scheduled tasks for the day with time ranges and quick actions
- Offer a quick notes scratchpad for ephemeral reminders
- Navigate to goals via sidebar icons

## Quality Gates
Manual browser verification for every user story:
- Visually verify in browser that the component matches the Figma screen
- Test all interactive states (hover, active, click)

## User Stories

### US-001: Build GoalSidebar component
**Description:** As a user, I want a vertical sidebar showing my active goals as icon buttons so I can quickly navigate between them.

**Acceptance Criteria:**
- [ ] Renders as a fixed-width column (w-20) on the left side, hidden on mobile
- [ ] Top slot: app logo (square with border, shadow-retro)
- [ ] Middle: list of goal icon buttons (w-20 h-20 each) with Material Symbols icons
- [ ] Active goal button has `bg-primary` fill, others have `bg-white`
- [ ] Hover tooltip appears to the right showing goal ID (e.g. "G-001") and goal title
- [ ] Bottom slot: settings gear button with `bg-black` fill
- [ ] Each button has `border-2 border-black shadow-retro` styling
- [ ] Active press state: `translate-y-[2px] translate-x-[2px] shadow-retro-hover`
- [ ] Clicking a goal navigates to `/goals/$goalId`
- [ ] Data fetched from `GET /goals?status=Active`

### US-002: Build WindowFrame component
**Description:** As a user, I want the main content area wrapped in a retro OS window frame so the app has a consistent visual identity.

**Acceptance Criteria:**
- [ ] Outer container: `bg-white border-2 border-black shadow-retro rounded-lg`
- [ ] Title bar: `h-14 bg-primary border-b-2 border-black` with drag cursor
- [ ] Title bar left: icon in white square + bold uppercase title text + date in white
- [ ] Title bar right: three window control buttons (minimize/maximize/close) each `w-8 h-8 bg-white border-2 border-black shadow-retro-sm`
- [ ] Close button has `hover:bg-danger hover:text-white` state
- [ ] Content area scrolls vertically inside the frame
- [ ] Reusable across multiple views (DailyView, CalendarView, etc.)

### US-003: Build StatusBar component
**Description:** As a user, I want a footer status bar showing system information in retro monospace style.

**Acceptance Criteria:**
- [ ] Fixed at bottom of window frame: `h-9 bg-gray-200 border-t-2 border-black`
- [ ] Left side: "MEM: 640K OK" and "MODE: PROD" in bordered pills (`font-mono text-xs`)
- [ ] Right side: green dot (w-2 h-2 rounded-full bg-green-500) + "ONLINE" text
- [ ] Non-interactive, purely decorative

### US-004: Build DoingNowSection with ActiveTaskCard
**Description:** As a user, I want to see my currently active task prominently at the top of the daily view with full details and progress tracking.

**Acceptance Criteria:**
- [ ] Section header: "DOING NOW" with left blue border accent (`border-l-[6px] border-primary`) + green pulse dot + "ACTIVE" badge
- [ ] Card container: `bg-white border-2 border-black shadow-retro` with horizontal layout (content left, image right)
- [ ] Top row: task ID badge (`font-mono bg-gray-100 border border-black`), priority pill (P1=red `bg-danger`, P2=orange `bg-secondary`), category tag (`bg-blue-100 text-primary border border-primary`)
- [ ] Three-dot menu button on the right
- [ ] Title: `text-2xl font-black`
- [ ] Description: `text-base text-retro-text/80`
- [ ] Progress section: "PROGRESS" label + percentage with hours (e.g. "65% (3.5/5h)")
- [ ] Progress bar: `h-6 border-2 border-black rounded-full` with blue fill and diagonal stripe pattern overlay
- [ ] Right panel: task thumbnail image area (grayscale, 64px wide on desktop) + "RESUME" button below (`bg-black text-white shadow-retro`)
- [ ] Data source: first task from `GET /daily?date=today` where `status=Doing`

### US-005: Build ScheduledSection with ScheduledTaskCard
**Description:** As a user, I want to see my scheduled tasks for today in a grid so I can plan my remaining work.

**Acceptance Criteria:**
- [ ] Section header: "SCHEDULED" with gray left border + "N PENDING" count badge (`font-mono bg-gray-200 border border-black`)
- [ ] Separated from DoingNow by `border-t-4 border-double border-gray-300`
- [ ] 2-column grid on desktop (`grid-cols-2 gap-6`), single column on mobile
- [ ] Each card: `bg-white border-2 border-black shadow-retro p-5` with hover lift (`hover:-translate-y-1`)
- [ ] Card top: task ID badge + priority pill (P2 orange)
- [ ] Card title: `text-lg font-bold`
- [ ] Time range badge: clock icon + "14:00 - 15:00" in dashed bordered container (`border-dashed bg-beige-bg`)
- [ ] Mini progress bar: `h-3 border-2 border-black rounded-full` with estimate label
- [ ] Action buttons row: "Edit" (outline) and "Done" (blue filled) buttons side by side
- [ ] Data source: tasks from `GET /daily?date=today` where `scheduled_start` is today

### US-006: Build QuickNotes component
**Description:** As a user, I want a quick notes section to jot down ephemeral reminders without creating formal notes.

**Acceptance Criteria:**
- [ ] Container: `bg-[#FFFDE7] border-2 border-black shadow-retro p-6` (yellow sticky note style)
- [ ] Rotated label: "QUICK NOTES" positioned above the container (`rotate-[-2deg] bg-black text-white`)
- [ ] Each note entry: ">" bullet in primary color + text content in `font-mono text-sm`
- [ ] Completed entries: `opacity-50` with `line-through` text and gray bullet
- [ ] Notes are local-only (stored in localStorage, not sent to backend)

### US-007: Build MobileBottomNav component
**Description:** As a user on mobile, I want a floating bottom navigation bar since the sidebar is hidden.

**Acceptance Criteria:**
- [ ] Only visible on mobile (`md:hidden`)
- [ ] Centered at bottom: `fixed bottom-4 left-1/2 -translate-x-1/2`
- [ ] Pill shape: `bg-white border-2 border-black shadow-retro rounded-full px-6 py-3`
- [ ] Four icon buttons: rocket (goal), calendar, heart, menu
- [ ] Active icon uses `text-primary`, others use `text-retro-text`
- [ ] `hover:scale-110` on each button

### US-008: Assemble DailyView page
**Description:** As a user, I want the full daily planning view assembled with all sub-components wired to real data.

**Acceptance Criteria:**
- [ ] Route: `/` renders DailyView
- [ ] Layout: GoalSidebar + WindowFrame containing DoingNowSection + ScheduledSection + QuickNotes + StatusBar
- [ ] Title bar shows "Daily Planner - {formatted date}"
- [ ] Date defaults to today, updates title when changed
- [ ] Loading state shown while `useDaily` hook fetches
- [ ] Empty state if no tasks for today

## Functional Requirements
- FR-1: DoingNow section must show the single task with `status=Doing` for today
- FR-2: Scheduled section must show tasks with `scheduled_start` falling on the selected date
- FR-3: Clicking "Done" on a scheduled task must PATCH the task status to Done
- FR-4: Clicking "Edit" on a scheduled task must open the task detail view
- FR-5: Clicking "RESUME" on the active task must navigate to task detail
- FR-6: Progress bar percentage must be computed from `estimated_hours` vs time tracked
- FR-7: Pending count badge must reflect the number of scheduled tasks
- FR-8: Quick notes must persist in localStorage across page reloads

## Non-Goals
- No drag-and-drop reordering of scheduled tasks
- No inline task creation from this view
- No multi-day view or week view

## Technical Considerations
- `useDaily` hook calls `GET /daily?date=YYYY-MM-DD`
- Progress bar width set via inline `style={{ width: percent + '%' }}`
- Material Symbols Outlined font must be loaded
- Tailwind custom colors: `primary: #4a8fe3`, `secondary: #FF8C00`, `danger: #FF4444`, `beige-bg: #F9F4ED`
- Fonts: Inter (display) + JetBrains Mono (mono)
- Retro shadow: `4px 4px 0px 0px #000000`

## Success Metrics
- All sections render matching the Figma screen
- Task data loads from API and populates correctly
- Interactive buttons trigger correct API calls
- Responsive layout works on mobile with bottom nav

## Open Questions
- Should quick notes eventually sync to the backend or remain local-only?
[/PRD]
