[PRD]
# PRD: System Settings & Goals Manager

## Overview
The settings view displays system configuration including the active goal limit, quick actions, and a process manager table listing all active goals with their task progress. Styled as a macOS-inspired configuration window with a sidebar.

Reference: `UX/system_settings_&_goals/screen.png`

## Goals
- Allow configuration of the active goal limit
- Display active goals as "processes" with status and task progress
- Provide quick actions for initializing goals and archiving
- Show system capacity and status

## Quality Gates
Manual browser verification for every user story:
- Visually verify in browser that the component matches the Figma screen
- Test settings changes and goal management visually

## User Stories

### US-001: Build SettingsWindowFrame component
**Description:** As a user, I want the settings page in a centered window frame with a macOS-style title bar.

**Acceptance Criteria:**
- [ ] Centered: `max-w-4xl h-[85vh] mx-auto` with blur overlay background
- [ ] Title bar: `bg-primary` with settings icon + "OS Configuration v1.0.4" version badge + three traffic light dots (two gray, one red)
- [ ] Rounded: `rounded-xl border-2 border-white/50 shadow-2xl`
- [ ] Background: blurred abstract gradient wallpaper behind the window

### US-002: Build SettingsSidebar component
**Description:** As a user, I want a sidebar to navigate between settings sections.

**Acceptance Criteria:**
- [ ] Width: `w-64`, hidden on small screens
- [ ] Background: `bg-[#F9F4ED] border-r-2`
- [ ] System section: "SYSTEM" heading + "Configuration" (active: `bg-primary/10 text-primary`) + "Process Monitor"
- [ ] Drives section: "DRIVES" heading + "Local Disk (C:)" + "Network Drive (Z:)"
- [ ] Each item: icon + label, `rounded-lg py-2 px-3 text-sm font-medium`
- [ ] Bottom: "System Status" info box (`bg-primary/5 border-2 border-primary/10 rounded-lg`) with info icon + "All systems operational" text

### US-003: Build SystemConstraintsCard component
**Description:** As a user, I want to configure the maximum number of active goals.

**Acceptance Criteria:**
- [ ] Card: `bg-[#F9F4ED] p-6 rounded-xl border-2`
- [ ] Watermark: large speed icon at `opacity-10` top-right
- [ ] Label: "Max Active Processes (Goals)" (`text-sm font-bold`)
- [ ] Select dropdown: `w-32 font-mono text-lg font-bold rounded-lg border-2` with options 01–05, default 03
- [ ] Helper text: "Limiting active processes improves system focus..."
- [ ] Capacity bar: thin `h-1.5` progress bar with percentage labels ("Load" / "75% Capacity")
- [ ] Changing the value calls `PATCH /config` to update `active_goal_limit`

### US-004: Build QuickActionsCard component
**Description:** As a user, I want quick action buttons for common goal operations.

**Acceptance Criteria:**
- [ ] Card: `bg-[#F9F4ED] p-6 rounded-xl border-2` beside the constraints card
- [ ] Heading: "Quick Actions" (`text-sm font-bold`)
- [ ] Two buttons in flex wrap:
  - "Initialize Goal": `bg-primary text-white rounded-lg shadow-md` with add_circle icon + hover scale
  - "Archive Mode": `bg-white border-2 rounded-lg shadow-sm` with inventory icon
- [ ] "Initialize Goal" opens GoalForm modal
- [ ] "Archive Mode" navigates to archive manager view

### US-005: Build ProcessManagerTable component
**Description:** As a user, I want to see all active goals listed as processes with their status and progress.

**Acceptance Criteria:**
- [ ] Header row: "Process Manager" title + Active/Archived tab toggle (`bg-[#F9F4ED] p-1 rounded-lg border-2`)
- [ ] Table: `bg-white border-2 rounded-xl shadow-sm`
- [ ] Columns: PID (`font-mono text-xs`), Process Name (goal title + "Started: N days ago" subtitle), Status, Memory (Tasks), Actions
- [ ] Status badges: Running (`bg-green-100 text-green-700` with green pulse dot) or Idle (`bg-yellow-100 text-yellow-700`)
- [ ] Memory column: thin progress bar (`h-2 bg-primary`) + "N/M subtasks" label (`text-[10px] font-mono`)
- [ ] Actions: archive icon button per row
- [ ] Capacity footer: `bg-[#F9F4ED] border-t-2` with "Max capacity reached. Archive a goal to initialize a new process."
- [ ] Data: `GET /goals?status=Active` for Active tab, `GET /goals?status=Archived` for Archived tab

### US-006: Build SettingsStatusBar component
**Description:** As a user, I want a footer showing system stats.

**Acceptance Criteria:**
- [ ] `bg-[#F9F4ED] border-t-2` with `font-mono text-xs`
- [ ] Left: "MEM: 640K OK" + "ACTIVE_SLOTS: N/M"
- [ ] Right: green dot + "ONLINE"

### US-007: Assemble Settings page
**Description:** As a user, I want the complete settings page wired to data.

**Acceptance Criteria:**
- [ ] Accessible via settings gear icon in sidebar or navigation
- [ ] Layout: SettingsWindowFrame > (SettingsSidebar | Main content area)
- [ ] Main content: SystemConstraintsCard + QuickActionsCard (2-col grid) + ProcessManagerTable + StatusBar
- [ ] Active goal limit change persists to config table
- [ ] Archive button on a goal calls `PATCH /goals/{id}` with `status: Archived`
- [ ] Archived tab shows archived goals with a "Restore" action

## Functional Requirements
- FR-1: Active goal limit selector must update the `config` table via API
- FR-2: Process table must show task completion as progress bars
- FR-3: Archiving a goal must move it to Archived status and free a slot
- FR-4: "Active Slots: N/M" must reflect current active goals vs limit
- FR-5: Tab toggle between Active and Archived must re-fetch goals
- FR-6: Capacity footer warning must only show when at max capacity

## Non-Goals
- No user management (single user)
- No theme settings
- No data export from this view
- No real process monitoring

## Technical Considerations
- Font: Work Sans for this view
- Colors: `primary: #4A90E2`, `background-light: #F9F4ED`
- Config API: read `GET /config?key=active_goal_limit`, write `PATCH /config`
- Background wallpaper is decorative CSS, not a real image dependency

## Success Metrics
- Goal limit updates persist and enforce correctly
- Process table shows accurate goal/task data
- Archive/restore workflow functions end-to-end
- Active slots counter is accurate

## Open Questions
- Should this be a separate route or a modal accessible from any page?
[/PRD]
