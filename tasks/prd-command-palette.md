[PRD]
# PRD: Command Palette / Search

## Overview
The command palette is a global modal overlay triggered by a keyboard shortcut (Cmd+K). It provides fuzzy search across goals, tasks, and notes, plus system commands (New Goal, Sync Markdown, Switch Context). Styled as a retro terminal-inspired floating dialog.

Reference: `UX/command_palette_search/screen.png`

## Goals
- Provide instant access to system commands via keyboard
- Enable fuzzy search across all entities (goals, tasks, notes)
- Show recently accessed items for quick navigation
- Support keyboard-only navigation

## Quality Gates
Manual browser verification for every user story:
- Visually verify in browser that the component matches the Figma screen
- Test keyboard navigation and search visually

## User Stories

### US-001: Build PaletteOverlay component
**Description:** As a user, I want a blurred background overlay when the command palette is open.

**Acceptance Criteria:**
- [ ] `fixed inset-0 bg-[#f4f1ea]/80 backdrop-blur-[2px] z-0`
- [ ] Clicking overlay closes the palette
- [ ] Grid pattern visible through the blur

### US-002: Build PaletteWindow component
**Description:** As a user, I want the command palette in a floating retro window.

**Acceptance Criteria:**
- [ ] Centered: `max-w-2xl w-full max-h-[80vh]`
- [ ] `bg-white border-2 border-[#222222] rounded-lg shadow-[8px_8px_0px_0px_rgba(34,34,34,1)]`
- [ ] Title bar: `h-12 bg-primary rounded-t border-b-2 border-[#222222]`
- [ ] Title: terminal icon + "System Run / Search V2.0" in white bold uppercase
- [ ] Three traffic light dots (white/translucent) with border and shadow

### US-003: Build PaletteSearchInput component
**Description:** As a user, I want a large search input with a blinking cursor.

**Acceptance Criteria:**
- [ ] Container: `p-6 border-b-2 border-[#222222]`
- [ ] Search icon: `text-[32px]` material symbol
- [ ] Input: `text-2xl font-bold bg-transparent border-none focus:ring-0 caret-transparent` with placeholder "Type a command..."
- [ ] Custom blinking cursor: `h-6 w-3 bg-primary animate-blink` (CSS keyframe: 1s step-end blink)
- [ ] ESC badge: `bg-gray-100 border-2 rounded text-xs font-bold` on right
- [ ] ESC key or clicking away closes the palette
- [ ] Input is autofocused on open

### US-004: Build SystemCommandItem component
**Description:** As a user, I want to see system commands with icons and keyboard shortcuts.

**Acceptance Criteria:**
- [ ] Section divider: "SYSTEM COMMANDS" centered with horizontal rules
- [ ] Selected/first item: `bg-primary border-2 border-[#222222] shadow-[2px_2px] rounded` with all-white text
- [ ] Icon: `bg-white/20 p-1.5 rounded border border-white/30` (selected) or `bg-gray-200 p-1.5 rounded` (unselected)
- [ ] Content: "> Command Name" bold + description subtitle in smaller text
- [ ] Keyboard shortcut badge: `bg-white/20 px-1.5 py-0.5 rounded border border-white/20` (selected) or gray (unselected)
- [ ] Return icon shown on selected item
- [ ] Commands:
  - New Goal (Cmd+N) — add_circle icon
  - Sync Markdown (Cmd+S) — sync icon
  - Switch Context (Cmd+K) — layers icon
- [ ] Hover on unselected: `hover:bg-gray-100 hover:border-gray-200`

### US-005: Build RecentFileItem component
**Description:** As a user, I want to see recently accessed goals, tasks, and notes.

**Acceptance Criteria:**
- [ ] Section divider: "RECENT FILES" centered with horizontal rules
- [ ] Each item: entity type badge + icon + title + metadata + arrow icon
- [ ] Goal badge: `bg-orange-100 text-orange-700 border border-orange-200` with flag icon
- [ ] Task badge: `bg-emerald-100 text-emerald-700 border border-emerald-200` with check_box icon
- [ ] Note badge: `bg-blue-100 text-blue-700 border border-blue-200` with description icon
- [ ] Metadata line: "Updated 2h ago", "Due Tomorrow", "Edited just now" + category
- [ ] Arrow icon on right: `text-gray-400 group-hover:text-primary`
- [ ] Hover: `hover:bg-gray-100 hover:border-gray-200`
- [ ] Clicking navigates to the entity's detail view

### US-006: Build PaletteFooter component
**Description:** As a user, I want keyboard navigation hints and system status.

**Acceptance Criteria:**
- [ ] `bg-gray-50 border-t-2 border-[#222222] rounded-b px-4 py-2.5`
- [ ] Left: up/down arrow key icons + "Navigate" + return key icon + "Select" (each key: `w-4 h-4 bg-gray-200 rounded border shadow`)
- [ ] Right: green pulse dot + "SYSTEM READY" (`text-xs font-bold uppercase text-gray-400`)

### US-007: Assemble CommandPalette with search logic
**Description:** As a user, I want the full command palette with functional search and navigation.

**Acceptance Criteria:**
- [ ] Opens on Cmd+K (Mac) / Ctrl+K (Windows) from anywhere in the app
- [ ] Closes on ESC, clicking overlay, or selecting a command
- [ ] Empty state: shows system commands + recent files
- [ ] Typing filters: fuzzy match against goal titles, task titles, note titles
- [ ] Results replace recent files section, commands always visible
- [ ] Up/Down arrow keys move selection highlight
- [ ] Enter key executes selected command or navigates to selected entity
- [ ] "New Goal" command opens GoalForm
- [ ] "Sync Markdown" navigates to `/sync`
- [ ] "Switch Context" cycles between views

## Functional Requirements
- FR-1: Global keyboard shortcut must work from any route
- FR-2: Search must query `GET /goals`, `GET /tasks`, `GET /notes` with a search parameter
- FR-3: Results must be categorized by type with appropriate badges
- FR-4: Keyboard navigation must cycle through all visible items
- FR-5: Recent files must be tracked in localStorage (last 10 accessed items)
- FR-6: Palette must animate in/out smoothly

## Non-Goals
- No fuzzy matching algorithm — simple substring search is sufficient
- No command execution history
- No custom keybinding configuration
- No inline previews of search results

## Technical Considerations
- Font: Work Sans
- Blink animation CSS: `@keyframes blink { 0%,100% { opacity:1 } 50% { opacity:0 } }` at `1s step-end infinite`
- Global keydown listener: register in RootLayout, clean up on unmount
- Portal rendering: palette renders in a React portal above all content
- Recent files: store `[{ type, id, title, metadata, timestamp }]` in localStorage

## Success Metrics
- Palette opens/closes via keyboard shortcut
- Search returns correct results across all entity types
- Keyboard navigation works end-to-end
- Commands execute correctly

## Open Questions
- Should search hit the backend or use client-side cache from TanStack Query?
[/PRD]
