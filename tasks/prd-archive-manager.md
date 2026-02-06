[PRD]
# PRD: System Archive Manager

## Overview
The archive manager displays all soft-deleted and archived items (goals, tasks, notes) in a Windows Explorer-style file browser. Users can browse a directory tree, view archived items in a list, and restore them.

Reference: `UX/system_archive_manager/screen.png`

## Goals
- Browse archived/deleted items organized by type
- Restore archived goals and soft-deleted tasks/notes
- Provide a familiar file-explorer-style navigation experience

## Quality Gates
Manual browser verification for every user story:
- Visually verify in browser that the component matches the Figma screen
- Test directory navigation and restore flows visually

## User Stories

### US-001: Build ArchiveWindowFrame component
**Description:** As a user, I want the archive manager in a Windows 95-style window frame.

**Acceptance Criteria:**
- [ ] Container: `max-w-[1024px] bg-[#c0c0c0] border-2 border-black shadow-retro-window h-[800px]`
- [ ] Title bar: `bg-primary text-white` with DNS icon + "SYSTEM ARCHIVE MANAGER" title
- [ ] Window buttons: minimize/maximize/close (`w-5 h-5 bg-[#c0c0c0] border border-black`) with Win95 inset/outset shadows (`shadow-retro-out active:shadow-retro-in`)
- [ ] Menu bar: File, Edit, View, Help with underlined hotkeys, `hover:bg-primary hover:text-white`

### US-002: Build ArchiveToolbar component
**Description:** As a user, I want navigation and view controls.

**Acceptance Criteria:**
- [ ] `bg-[#d4d4d4] border-b border-black p-2`
- [ ] Nav buttons: Back, Forward (disabled/dimmed), Up — each with retro outset/inset press states
- [ ] Address bar: `bg-white border-2 border-[#808080] shadow-retro-in` showing "C:\System\Archive\Goals\" with folder icon
- [ ] View toggle: List view (active: `bg-primary/20`) and Grid view buttons

### US-003: Build DirectoryTree sidebar
**Description:** As a user, I want a tree navigation for browsing archive categories.

**Acceptance Criteria:**
- [ ] Width: `w-64 bg-white border-r-2 border-[#808080] shadow-retro-in`
- [ ] "DIRECTORY TREE" heading
- [ ] Tree nodes with expand/collapse arrows:
  - Desktop (collapsed)
  - My Documents (expanded):
    - Active Projects (collapsed)
    - Archive (selected: `bg-primary text-white border border-dotted border-white/50`)
      - Goals (2022) (collapsed)
      - Tasks (Completed) (collapsed)
  - Network Places (collapsed)
- [ ] Each node: arrow icon + folder icon (`text-primary`) + label
- [ ] Selected node has blue highlight, expanded nodes show rotate-90 arrow
- [ ] Indentation via `pl-4 border-l border-gray-300 ml-2.5`

### US-004: Build ArchiveFileList component
**Description:** As a user, I want a sortable list of archived items with key metadata.

**Acceptance Criteria:**
- [ ] Column headers: Type, System_ID, Name / Description, Archived_Date, Action — in `bg-[#dfdfdf] border-b border-[#808080]`
- [ ] Using 12-col grid: Type(1), ID(2), Name(5), Date(2), Action(2)
- [ ] Each row: `bg-white border-2 border-black shadow-retro-card hover:border-primary hover:translate-y-[-1px]`
- [ ] Type icons: description (goal/note), check_circle green (completed task), image (media)
- [ ] System_ID: `font-mono text-sm font-bold text-gray-600` (e.g. "GL-4022-A", "TK-9910-X", "NT-3391")
- [ ] Name: `text-sm font-medium truncate`
- [ ] Date: `font-mono text-sm text-gray-600`
- [ ] Restore button: `bg-[#c0c0c0] border border-black shadow-retro-out active:shadow-retro-in text-xs font-bold`

### US-005: Build ArchiveStatusBar component
**Description:** As a user, I want a status bar showing item count and system state.

**Acceptance Criteria:**
- [ ] `bg-[#c0c0c0] border-t-2 border-[#808080]`
- [ ] Left: "N object(s)" + "N KB" in inset pill
- [ ] Right: green pulse dot + "System Ready" in inset pill
- [ ] Resize grip in bottom-right corner (decorative SVG)

### US-006: Assemble ArchiveManager page
**Description:** As a user, I want the full archive manager functional.

**Acceptance Criteria:**
- [ ] Accessible from settings "Archive Mode" button or navigation
- [ ] Layout: ArchiveWindowFrame > (ArchiveToolbar + DirectoryTree | ArchiveFileList + ArchiveStatusBar)
- [ ] Directory tree selection filters the file list:
  - Archive: all archived items
  - Goals (2022): archived goals only
  - Tasks (Completed): soft-deleted tasks only
- [ ] Restore button on goals: `PATCH /goals/{id}` with `status: Active` (enforce limit)
- [ ] Restore button on tasks: `PATCH /tasks/{id}` clearing `deleted_at`
- [ ] Restore button on notes: `PATCH /notes/{id}` clearing `deleted_at`
- [ ] If restoring a goal would exceed active limit, show warning

## Functional Requirements
- FR-1: File list must show all items with `deleted_at IS NOT NULL` or `status=Archived`
- FR-2: Restore must clear `deleted_at` or set `status=Active`
- FR-3: Goal restore must enforce active goal limit
- FR-4: Directory tree selection must filter displayed items
- FR-5: Item count in status bar must be accurate
- FR-6: Back/Forward navigation must track directory tree history

## Non-Goals
- No permanent deletion (no "empty recycle bin")
- No batch restore
- No file previews
- No drag-and-drop

## Technical Considerations
- Win95 shadow system: `shadow-retro-out: inset 1px 1px 0px 1px #ffffff, inset -1px -1px 0 1px #808080, 2px 2px 0 0 #000000`
- Font: Work Sans display + Courier New mono
- Background: dither pattern (`radial-gradient(#d3cfc2 1px, transparent 1px) / 4px 4px`)
- API: new endpoint or query params on existing endpoints to fetch archived/deleted items

## Success Metrics
- Archive list populates with all archived/deleted items
- Restore workflow functions correctly
- Directory tree navigation filters items
- Win95 visual style matches Figma

## Open Questions
- Should there be a dedicated API endpoint for archived items or reuse existing with `?include_deleted=true`?
[/PRD]
