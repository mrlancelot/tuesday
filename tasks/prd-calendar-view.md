[PRD]
# PRD: System Calendar View

## Overview
The calendar view (`/calendar`) shows a full month grid with color-coded task events, a day detail sidebar with hourly timeline, and a floating unscheduled tasks panel. Styled as a retro OS window with dark green/beige terminal aesthetic.

Reference: `UX/system_calendar_view/screen.png`

## Goals
- Display a full month calendar with task events color-coded by goal/category
- Show detailed hourly timeline when a day is selected
- Provide a draggable unscheduled tasks panel for scheduling via drag-and-drop
- Navigate between months and jump to today

## Quality Gates
Manual browser verification for every user story:
- Visually verify in browser that the component matches the Figma screen
- Test all interactive states (hover, click, navigation)

## User Stories

### US-001: Build CalendarTopNav component
**Description:** As a user, I want a system-style top navigation bar with status indicators.

**Acceptance Criteria:**
- [ ] `h-10 bg-white border-b-2 border-retro-border`
- [ ] Left: app icon + "Personal OS v1.4" + menu bar (File, Edit, View, System) hidden on mobile
- [ ] Right: "SYSTEM ONLINE" badge (`bg-system-success/20 border-2 rounded-full` with green pulse dot) + clock time (`font-mono font-bold`)

### US-002: Build CalendarWindow frame
**Description:** As a user, I want the calendar wrapped in a dark-themed window frame.

**Acceptance Criteria:**
- [ ] Dark title bar: `h-10 bg-retro-border text-white` with calendar icon + "System_Calendar.exe" title
- [ ] Window controls: minimize/maximize/close buttons (`w-5 h-5 bg-white border`) with retro press animation
- [ ] Close button: `hover:bg-red-500 hover:text-white`
- [ ] Outer frame: `bg-calendar-bg border-2 border-retro-border shadow-retro rounded-lg h-[85vh]`

### US-003: Build CalendarToolbar component
**Description:** As a user, I want month navigation controls and a category legend.

**Acceptance Criteria:**
- [ ] Left group: prev/next month buttons (`w-10 h-10 bg-white border-2 shadow-retro-sm` with chevron icons) + month/year display (`text-xl font-black uppercase` in bordered inset box) + "Today" button
- [ ] Right group: category legend chips — Work (blue `bg-system-primary`), Health (green `bg-system-success`), Personal (orange `bg-system-warning`) — each with colored square + label
- [ ] All buttons have retro press states: `active:shadow-retro-active active:translate-x-retro-pressed active:translate-y-retro-pressed`

### US-004: Build MonthGrid component
**Description:** As a user, I want a 7-column calendar grid showing days and their events.

**Acceptance Criteria:**
- [ ] 7-column grid: `grid grid-cols-7 gap-2`
- [ ] Day headers: SUN–SAT in `font-bold text-sm uppercase tracking-wider`
- [ ] Regular day cells: `border-2 border-retro-border bg-white min-h-[100px] p-1` with hover: `hover:bg-green-50 hover:shadow-retro-sm`
- [ ] Day number: `font-mono font-bold text-sm` + add icon on hover (`opacity-0 group-hover:opacity-100`)
- [ ] Previous/next month days: `opacity-60 border-retro-border/20 bg-white/50`
- [ ] Today cell: highlighted with `bg-[#dcfce7]` green tint + number in black circle + star icon
- [ ] Event chips: `px-1 py-0.5 text-[10px] font-bold truncate shadow-[1px_1px_0px_0px_#000] border border-retro-border`
- [ ] Event colors: Work=`bg-system-primary text-white`, Health=`bg-system-success text-retro-border`, Personal=`bg-system-warning text-retro-border`
- [ ] Multiple events stack vertically in cell with `gap-1`
- [ ] Clicking a day selects it (updates DayDetailSidebar)
- [ ] Data: `GET /calendar?start=YYYY-MM-01&end=YYYY-MM-31`

### US-005: Build DayDetailSidebar component
**Description:** As a user, I want a sidebar showing the selected day's hourly schedule.

**Acceptance Criteria:**
- [ ] Width: `w-80`, right side, `border-l-2 border-retro-border`
- [ ] Header: date (`text-lg font-black uppercase`) + pin icon + "N Tasks Scheduled" + progress bar
- [ ] Hourly timeline: time labels (`w-12 text-xs font-bold text-gray-500 text-right`) + event blocks or empty slots
- [ ] Empty slot: `border-2 border-dashed border-gray-300 min-h-[40px] hover:border-retro-border`
- [ ] Event block: colored background matching category + `border-2 border-retro-border shadow-retro-sm p-2 rounded cursor-pointer`
- [ ] Event shows title (`text-xs font-bold`) + description (`text-[10px] opacity-80`)
- [ ] Events have retro press animation on click
- [ ] Clicking event navigates to task detail

### US-006: Build UnscheduledTasksPanel component
**Description:** As a user, I want a floating panel showing tasks without scheduled dates that I can drag onto the calendar.

**Acceptance Criteria:**
- [ ] Floating window: `absolute right-8 top-8 w-72 h-[600px]`, hidden below xl breakpoint
- [ ] Dark title bar: "Unscheduled_Tasks.txt" + close button
- [ ] Body: `bg-[#f8fcf9]` with "BACKLOG ITEMS" heading
- [ ] Each item card: `bg-white p-3 border-2 border-retro-border shadow-[2px_2px_0px_0px_#000] cursor-grab`
- [ ] Card: title + drag handle icon (visible on hover) + category tag pills
- [ ] Active drag: `active:cursor-grabbing active:shadow-none active:translate-x-[2px] active:translate-y-[2px]`
- [ ] Footer: "+ Add New Item" button (`w-full bg-retro-border text-white`)
- [ ] Data: `GET /tasks?status=Backlog` (tasks without scheduled_start)

### US-007: Assemble CalendarView page
**Description:** As a user, I want the full calendar view assembled and functional.

**Acceptance Criteria:**
- [ ] Route: `/calendar` renders CalendarView
- [ ] Layout: CalendarTopNav + CalendarWindow(CalendarToolbar + MonthGrid + DayDetailSidebar) + UnscheduledTasksPanel
- [ ] Month navigation updates grid data via `GET /calendar?start=&end=`
- [ ] Clicking a day updates the DayDetailSidebar
- [ ] Today button resets to current month and selects today
- [ ] Default selected day is today

## Functional Requirements
- FR-1: Month grid must correctly render 4-6 weeks depending on the month
- FR-2: Events must be color-coded based on their goal's category
- FR-3: Clicking prev/next must fetch new month data from API
- FR-4: Day detail sidebar must show events at their scheduled hour
- FR-5: Empty time slots in day detail must be drop targets for unscheduled tasks
- FR-6: Dropping an unscheduled task onto a time slot must PATCH the task with scheduled_start/scheduled_end
- FR-7: "+ Add New Item" must open TaskForm

## Non-Goals
- No week or day-only views (month grid only)
- No recurring events
- No multi-day event spanning across cells
- No calendar export (ics)

## Technical Considerations
- Colors: `system-primary: #4A90E2`, `system-success: #6FCF97`, `system-warning: #F5A25D`, `calendar-bg: #F9F4ED`
- Retro border color for calendar: `retro-border: #0d1b12` (dark green tint)
- Consider using Schedule-X for the grid or building custom (custom may match Figma better)
- Drag-and-drop: use native HTML5 drag API or a lightweight library
- Month calculation: use standard Date API to compute first day offset and total days

## Success Metrics
- Month grid renders correctly for any month
- Events appear on correct dates with correct colors
- Day detail shows hourly timeline
- Navigation between months is smooth
- Unscheduled tasks panel renders

## Open Questions
- Should dragging from unscheduled panel to calendar grid also work (not just day detail)?
[/PRD]
