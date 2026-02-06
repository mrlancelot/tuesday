[PRD]
# PRD: Markdown Sync Interface

## Overview
The sync view (`/sync`) provides a split-panel markdown editor and change preview system. The left panel is a full markdown editor for `tasks.md`, the right panel shows a live diff of detected changes with validation warnings. Users edit, preview, and commit changes to the database.

Reference: `UX/markdown_sync_interface/screen.png`

## Goals
- Provide a full-featured markdown editor for the sync file format
- Show a real-time change preview with additions, modifications, and removals
- Enforce active goal limit with clear warning messages
- Enable commit (apply) and discard workflows

## Quality Gates
Manual browser verification for every user story:
- Visually verify in browser that the component matches the Figma screen
- Test edit, preview, and commit flows visually

## User Stories

### US-001: Build SyncHeader component
**Description:** As a user, I want a header bar showing the file name, sync status, and utility buttons.

**Acceptance Criteria:**
- [ ] `bg-white border-b-2 border-black sticky top-0`
- [ ] Left: terminal icon (`size-10 border-2 shadow-retro-sm`) + "tasks.md" title (`text-xl font-bold`) + "SYNC INTERFACE" subtitle (`text-xs uppercase tracking-widest text-gray-500`)
- [ ] Right: "Last edited: Just now" badge (`font-mono text-xs border-2 shadow-retro-sm` with yellow pulse dot) + settings button + help button
- [ ] Settings and help buttons: `size-10 border-2 shadow-retro-sm` with hover press animation

### US-002: Build MarkdownEditor panel
**Description:** As a user, I want a markdown editor with toolbar, textarea, and status bar.

**Acceptance Criteria:**
- [ ] Container: `flex-1 bg-white border-2 border-black shadow-retro`
- [ ] Toolbar: `border-b-2 border-black bg-gray-50` with buttons: Bold, Italic, List, Checklist | divider | Link — each `p-1.5 hover:bg-gray-200 hover:border-black`
- [ ] "Markdown" label on right of toolbar
- [ ] Textarea: `w-full h-full font-mono text-sm leading-relaxed resize-none border-0 focus:ring-0` with no spellcheck
- [ ] Faint edit_note icon watermark in top-right (`opacity-10`)
- [ ] Status bar: `border-t-2 border-black bg-gray-50` showing "Ln {line}, Col {col}" left and "UTF-8" right
- [ ] Textarea must be pre-populated via Export button or manual typing
- [ ] Export button: populates textarea from `GET /sync/export`

### US-003: Build ChangePreview panel
**Description:** As a user, I want to see a live preview of what will change when I commit.

**Acceptance Criteria:**
- [ ] Width: `w-[480px]` on large screens, full width on mobile
- [ ] Header: "CHANGE PREVIEW" (`text-sm font-bold uppercase`) + addition counter (`text-green-700 border-2 border-green-700 shadow-green`) + removal counter (`text-red-700 border-2 border-red-700 shadow-red`)
- [ ] Scrollable body with `space-y-6`
- [ ] Data populated by calling `POST /sync/preview` with current textarea content

### US-004: Build GoalLimitWarning component
**Description:** As a user, I want a clear warning when my changes would exceed the active goal limit.

**Acceptance Criteria:**
- [ ] Container: `bg-retro-error border-2 border-black shadow-retro-sm p-4` (red background)
- [ ] White text: warning icon + "ACTIVE GOAL LIMIT" heading (`font-bold text-base uppercase`)
- [ ] Description: explains the limit exceeded situation and asks user to defer a goal
- [ ] Only shown when `SyncPreviewResponse.errors` contains limit violation

### US-005: Build ChangeCard component (New Goal variant)
**Description:** As a user, I want to see new goals detected in the diff.

**Acceptance Criteria:**
- [ ] Container: `border-2 border-black shadow-retro-sm hover:translate-x-[1px] hover:translate-y-[1px] hover:shadow-none`
- [ ] Header row: green add_circle icon + "New Goal" label (`text-xs font-bold text-green-700 uppercase`) + line number badge (`text-[10px] font-mono bg-gray-200 border border-black`)
- [ ] Content: `pl-3 border-l-4 border-green-500` with `font-mono text-sm` showing the goal heading

### US-006: Build ChangeCard component (Modified variant)
**Description:** As a user, I want to see modifications as old/new diff pairs.

**Acceptance Criteria:**
- [ ] Header: blue edit icon + "Modified" label (`text-primary`) + line number badge
- [ ] Content: `border-l-4 border-primary`
- [ ] Old line: `font-mono text-xs text-gray-400 line-through decoration-retro-error decoration-2`
- [ ] New line: `font-mono text-sm bg-blue-50 border border-blue-100` with highlighted changes in `text-primary font-bold`

### US-007: Build ChangeCard component (Removed variant)
**Description:** As a user, I want to see items that will be removed.

**Acceptance Criteria:**
- [ ] Container: `bg-gray-50 border-2 border-gray-300 opacity-80 hover:opacity-100 hover:border-black`
- [ ] Header: red delete icon + "Removed" label (`text-retro-error`) + line number badge (gray)
- [ ] Content: `border-l-4 border-retro-error` with `font-mono text-sm text-gray-500 line-through decoration-2`

### US-008: Build CommitFooter component
**Description:** As a user, I want commit and discard buttons with a summary of changes.

**Acceptance Criteria:**
- [ ] Container: `p-6 border-t-2 border-black bg-gray-50`
- [ ] Stats row: "N files affected" left + "Diff size: N KB" right (`text-xs font-bold uppercase text-gray-600`)
- [ ] "COMMIT CHANGES" button: `w-full h-14 bg-primary text-white border-2 border-black shadow-retro` with save_as icon, full-width
- [ ] "Discard local changes" text link below: `text-xs text-gray-500 hover:text-retro-error hover:underline`
- [ ] Commit button calls `POST /sync/apply` with current markdown + `confirmed: true`

### US-009: Assemble SyncView page
**Description:** As a user, I want the full sync interface assembled and functional.

**Acceptance Criteria:**
- [ ] Route: `/sync` renders SyncView
- [ ] Layout: SyncHeader + (MarkdownEditor | ChangePreview) side by side
- [ ] Export button (in toolbar or header) calls `GET /sync/export` to populate editor
- [ ] On textarea change (debounced 500ms): call `POST /sync/preview` to update right panel
- [ ] Commit calls `POST /sync/apply`, on success shows confirmation and clears editor
- [ ] Discard resets editor to last exported state
- [ ] Copy to clipboard button copies textarea content

## Functional Requirements
- FR-1: Export must populate the editor with the current system state in sync format
- FR-2: Preview must run on every edit (debounced) and show changes + errors
- FR-3: Commit must only be enabled when preview shows zero errors
- FR-4: Goal limit violations must block commit with clear error message
- FR-5: Change cards must show line numbers matching the editor content
- FR-6: Addition/removal counters must update dynamically with preview

## Non-Goals
- No syntax highlighting in the markdown editor
- No split diff view (unified only)
- No undo/redo beyond browser native textarea
- No autosave to backend

## Technical Considerations
- Fonts: Inter (display) + JetBrains Mono (editor/code)
- Colors: `primary: #4A90E2`, `retro-error: #E94F37`, `retro-bg: #F9F4ED`
- Shadow: `4px 4px 0px 0px #000000`
- Debounce preview calls with 500ms delay to avoid API spam
- Line/column tracking via textarea `selectionStart` position

## Success Metrics
- Export populates correct markdown format
- Preview shows accurate diffs
- Goal limit warning appears when applicable
- Commit applies changes to database

## Open Questions
- Should the preview update automatically on edit or require a manual "Preview" button click?
[/PRD]
