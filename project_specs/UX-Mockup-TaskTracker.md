# UX Mockups & Design Specifications
## Task Tracker App
**Project:** TaskTracker  
**Version:** 1.0  
**Date:** 2026-04-27  
**Sources:** UserStories-TaskTracker.md, JOURNEYS-TaskTracker.md, PRD-TaskTracker.md, FRD-TaskTracker.md

---

## 1. Design Principles

TaskTracker UX follows three core design principles derived from persona needs and journey analysis:

- **Frictionless capture:** The most common action (creating a task) must require the fewest possible interactions
- **Clarity over features:** Visual hierarchy communicates status without labels or icons wherever possible
- **Trust through persistence:** The UI must signal that data is safe — no "Save" button anxiety, no loading states for routine operations

---

## 2. Information Architecture

```
TaskTracker (Single Page Application)
└── Main View (single screen, no navigation)
    ├── Header / App Title
    ├── Task Creation Form
    │   ├── Title Input (auto-focused)
    │   ├── Description Textarea (optional)
    │   └── "Add Task" Button
    ├── Filter Bar
    │   ├── "All (N)" Tab
    │   ├── "Active (N)" Tab
    │   └── "Completed (N)" Tab
    └── Task List
        ├── [Empty State] — when no tasks match filter
        └── Task Item (×N)
            ├── Completion Checkbox
            ├── Task Title
            ├── Task Description (truncated)
            ├── Edit Button
            └── Delete Button
```

There is no navigation, routing, or multi-page flow. The entire application exists on a single view. This directly serves JRN-01.01, JRN-03.01 — zero navigation overhead for task capture.

---

## 3. Screen Wireframes

---

### Screen 1: Main View — Default State (Active Tasks Present)

**User Story References:** US-F0-01, US-F1-01, US-F2-01, US-F5-01

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  ✓ Task Tracker                                             │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ What needs to be done?                          [⌨] │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Add details… (optional)                             │   │
│  │                                              0/1000 │   │
│  └─────────────────────────────────────────────────────┘   │
│  [   + Add Task   ]                                         │
│                                                             │
│  ─────────────────────────────────────────────────────     │
│  [ All (5) ] [ Active (3) ] [ Completed (2) ]               │
│  ─────────────────────────────────────────────────────     │
│                                                             │
│  ☑ ~~Fix null reference in auth middleware~~               │  ← Completed: strikethrough + muted
│    ~~Investigated in auth.ts line 42~~          [✏] [🗑]  │
│                                                             │
│  □ Write unit tests for TaskInput component                 │  ← Active
│    Cover validation edge cases                  [✏] [🗑]  │
│                                                             │
│  □ Review PR #47 — add pagination                           │
│                                           [✏] [🗑]        │
│                                                             │
│  ☑ ~~Update deployment docs~~                              │  ← Completed
│                                           [✏] [🗑]        │
│                                                             │
│  □ Set up CI pipeline                                       │
│    Add Vitest + axe-core steps             [✏] [🗑]       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Layout Notes:**
- Max content width: 640px, centered on page
- Background: white (#FFFFFF) or off-white (#FAFAFA)
- App title: small, top-left, not dominant
- Task creation form: top of content area, always visible (no scroll required)
- Filter bar: horizontal tabs, full content width, below form with divider
- Task list: below filter bar, scrollable

---

### Screen 2: Active Filter View

**User Story References:** US-F5-01, US-F5-02, US-F1-03 (no active tasks)

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  ✓ Task Tracker                                             │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ What needs to be done?                              │   │
│  └─────────────────────────────────────────────────────┘   │
│  [ + Add Task ]                                             │
│                                                             │
│  ─────────────────────────────────────────────────────     │
│  [ All (5) ] [▶ Active (3) ◀] [ Completed (2) ]            │  ← "Active" highlighted
│  ─────────────────────────────────────────────────────     │
│                                                             │
│  □ Write unit tests for TaskInput component                 │
│    Cover validation edge cases                  [✏] [🗑]  │
│                                                             │
│  □ Review PR #47 — add pagination                           │
│                                           [✏] [🗑]        │
│                                                             │
│  □ Set up CI pipeline                                       │
│    Add Vitest + axe-core steps             [✏] [🗑]       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Notes:** Completed tasks are hidden. Only 3 active tasks shown. Filter tab "Active" is visually highlighted (bold underline or filled background).

---

### Screen 3: Empty State (No Active Tasks)

**User Story References:** US-F1-03

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  ✓ Task Tracker                                             │
│                                                             │
│  [ Task input... ]  [ + Add Task ]                          │
│                                                             │
│  ─────────────────────────────────────────────────────     │
│  [ All (2) ] [▶ Active (0) ◀] [ Completed (2) ]            │
│  ─────────────────────────────────────────────────────     │
│                                                             │
│            ┌──────────────────────────────────┐            │
│            │                                  │            │
│            │   🎉 No active tasks —           │            │
│            │      everything is done!         │            │
│            │                                  │            │
│            └──────────────────────────────────┘            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Empty State Variants:**
- "All" filter, 0 tasks: "No tasks yet — add one above" (with subtle arrow pointing up toward input)
- "Active" filter, 0 active tasks: "🎉 No active tasks — everything is done!"
- "Completed" filter, 0 completed tasks: "No completed tasks yet"

---

### Screen 4: Task Creation — Validation Error State

**User Story References:** US-F0-03

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  ✓ Task Tracker                                             │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                                          ← red border│   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│  ⚠ Title is required                                        │  ← Red error text
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Add details…                                        │   │
│  └─────────────────────────────────────────────────────┘   │
│  [ + Add Task ]                                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Error State Design:**
- Title input border changes to red (#DC2626)
- Error message appears below input in red (#DC2626), font size slightly smaller
- Error clears as soon as user starts typing in the title field
- Form does not reset; description field content preserved

---

### Screen 5: Task Item — Edit Mode

**User Story References:** US-F3-01, US-F3-02, US-F3-03, US-F3-04, US-F3-05

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  □ Write unit tests for TaskInput component                 │  ← Task above (read-only)
│    Cover validation edge cases                  [✏] [🗑]  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ ┌──────────────────────────────────────────────────┐ │  │
│  │ │ Review PR #47 — add pagination                   │ │  │  ← Editable title input
│  │ └──────────────────────────────────────────────────┘ │  │
│  │ ┌──────────────────────────────────────────────────┐ │  │
│  │ │ Needs review of pagination logic and test        │ │  │  ← Editable description
│  │ │ coverage                               45/1000   │ │  │
│  │ └──────────────────────────────────────────────────┘ │  │
│  │                                                      │  │
│  │  [   Save   ]  [ Cancel ]                            │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  □ Set up CI pipeline                                       │  ← Task below (read-only)
│    Add Vitest + axe-core steps             [✏] [🗑]       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Edit Mode Design:**
- Edit mode replaces the task item's read-only display inline (no modal, no page navigation)
- Slight background shading or border distinguishes the edit card from adjacent read-only tasks
- "Save" button: primary style (blue/brand color)
- "Cancel" button: secondary/ghost style
- Other task items remain read-only and non-interactive (or visually dimmed)
- ESC key triggers Cancel; Enter in title field triggers Save

---

### Screen 6: Task Deletion — Confirmation State

**User Story References:** US-F4-01, US-F4-02

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  □ Review PR #47 — add pagination                           │
│    ┌───────────────────────────────────────────────────┐   │
│    │ Delete "Review PR #47 — add pagination"?          │   │
│    │ This cannot be undone.                            │   │
│    │                                                   │   │
│    │   [ Delete ]   [ Cancel ]                         │   │
│    └───────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Confirmation Design:**
- Inline confirmation banner appears below the task item (or replaces Edit/Delete buttons area)
- Task title quoted in confirmation text
- "Delete" button: destructive red styling (#DC2626)
- "Cancel" button: ghost/secondary
- Clicking anywhere outside the confirmation does NOT cancel (must explicitly click Cancel)

---

### Screen 7: Storage Warning Banner

**User Story References:** US-F6-02, US-F6-03

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  ⚠ Previous task data could not be loaded. Starting fresh. │  ← Yellow/amber banner, dismissible
│                                                             │
│  ✓ Task Tracker                                             │
│  ...                                                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Banner Variants:**
- **Corrupted data:** Amber (#F59E0B) banner at top: "Previous task data could not be loaded. Starting fresh."
- **900 task warning:** Amber banner below filter bar: "You have 900 tasks. Maximum is 1,000."
- **1000 task limit:** Red (#DC2626) banner: "Task limit reached (1,000). Delete some tasks to add new ones." + Add Task button disabled

---

## 4. Interaction Patterns

### Pattern 1: Keyboard-First Task Creation
**Referenced Journeys:** JRN-01.01, JRN-03.01

1. Page load → title input auto-focused (no click required)
2. User types title → optional Tab to description → Enter submits
3. On success → input clears → focus returns to title input automatically
4. Next task can be typed immediately

**Design constraint:** This pattern must work without mouse interaction from step 1 to step 4.

---

### Pattern 2: Completion Toggle Feedback
**Referenced Journeys:** JRN-01.02, JRN-03.02

1. User clicks checkbox
2. Immediate visual update: title gains strikethrough + muted color (CSS transition ≤ 150ms)
3. If filter is "Active": task fades out and is removed from list (CSS fade-out ≤ 300ms)
4. Filter counts update in sync

**Design constraint:** No delay, no loading indicator. The response must feel instant.

---

### Pattern 3: Inline Edit Flow
**Referenced Journey:** JRN-02.01

1. User clicks "Edit" button
2. Task item expands inline to show editable fields
3. Other tasks remain visible and read-only
4. User edits → clicks Save (or presses Enter in title) → task updates inline
5. Or: presses ESC / clicks Cancel → reverts to original without animation

**Design constraint:** Never navigate away from the task list view. Edit must feel like editing a spreadsheet cell, not opening a form page.

---

### Pattern 4: Filter Tab Switching
**Referenced Journey:** JRN-01.02, JRN-03.02

1. User clicks filter tab
2. Task list instantly re-renders with filtered subset (no loading state needed — synchronous)
3. Active tab visually highlighted
4. Counts always visible on all tabs (even non-active ones)

---

## 5. State Designs

### Per-Component State Matrix

| Component | Default | Loading | Success | Error | Empty |
|-----------|---------|---------|---------|-------|-------|
| Task Creation Form | Input ready, auto-focused | Button disabled during write | Form clears, task appears | "Title is required" inline | — |
| Task List | Tasks rendered newest-first | Skeleton loader (optional) | — | Storage error banner | Empty state message |
| Filter Bar | "All" active, counts shown | — | Counts update instantly | — | Count shows (0) |
| Task Item | Title + desc + buttons | — | Edit saves → read mode | Validation error inline | — |
| Delete Confirm | Hidden | — | Task removed | — | — |

---

## 6. Responsive Considerations

TaskTracker is web-first (PRD §3.3) but must be usable at 320px–1440px viewport widths.

| Breakpoint | Layout Changes |
|-----------|---------------|
| 320px–479px (mobile) | Single column; Edit/Delete buttons always visible (no hover); description truncated shorter (80 chars); filter tabs may wrap to 2 rows |
| 480px–767px (large mobile) | Same as mobile but with slightly more padding; filter tabs fit on one row |
| 768px–1023px (tablet) | Content max-width 560px centered; Edit/Delete revealed on hover/focus |
| 1024px+ (desktop) | Content max-width 640px centered; full layout as wireframed above |

**Touch interactions:**
- All touch targets ≥ 44×44px (WCAG 2.1 AA minimum)
- Delete and Edit buttons always visible on mobile (no hover-reveal)
- Swipe-to-delete is a v2 enhancement, not v1

---

## 7. Accessibility Notes

| Requirement | Implementation |
|------------|---------------|
| WCAG 2.1 AA color contrast (4.5:1) | Minimum contrast on all text/background pairs; tested with color contrast analyzer |
| Keyboard navigation | All interactive elements reachable via Tab; logical tab order follows visual order |
| ARIA labels | Checkbox: `aria-label="Mark '[title]' as complete/incomplete"`; Edit button: `aria-label="Edit task: [title]"`; Delete button: `aria-label="Delete task: [title]"` |
| Focus management | After task creation: focus returns to title input. After task deletion: focus moves to next/previous task item. After edit cancel/save: focus returns to the task's Edit button. |
| Screen reader announcements | Completion toggle: announce state change ("marked as complete"). Task deletion: announce removal. |
| Motion sensitivity | CSS transitions respect `prefers-reduced-motion` media query — all animations disabled for users who prefer reduced motion |
| Error announcement | Validation errors announced via `aria-live="polite"` region |
| Form labels | All inputs have visible labels or aria-label; placeholder text is supplementary, not the only label |

---

## 8. User Flow Diagrams

### Flow 1: Create Task (Happy Path)
```
[Page Load] → [Title Input Auto-Focused] → [User Types Title]
    → [User Presses Enter] → [Validation: Title non-empty?]
        → YES → [Task Created] → [Input Cleared] → [Task Visible at Top of List]
        → NO  → [Error: "Title is required"] → [User Fixes Title] → [Retry]
```

### Flow 2: Complete and Filter Task
```
[Task List Visible] → [User Clicks Checkbox] → [Task Styled as Complete]
    → [Filter Counts Update] → [If Active Filter: Task Fades Out]
    → [User Can Uncheck to Revert]
```

### Flow 3: Edit Task
```
[User Clicks Edit] → [Task Enters Inline Edit Mode] → [User Edits Title/Description]
    → [User Clicks Save OR Presses Enter in Title]
        → [Validation Passes?]
            → YES → [Task Updated] → [Read-Only Mode Restored]
            → NO  → [Error Shown] → [Edit Mode Remains]
    → [OR User Clicks Cancel / Presses ESC] → [Changes Discarded] → [Read-Only Mode]
```

### Flow 4: Delete Task
```
[User Clicks Delete] → [Confirmation Prompt Shown]
    → [User Clicks Confirm "Delete"] → [Task Removed from List and Storage]
    → [OR User Clicks Cancel] → [Task Unchanged]
```

---

## 9. Design Token Reference

| Token | Value | Usage |
|-------|-------|-------|
| `--color-primary` | `#2563EB` (blue) | "Add Task" button, "Save" button, active filter highlight |
| `--color-danger` | `#DC2626` (red) | "Delete" confirm button, error text, error borders |
| `--color-warning` | `#F59E0B` (amber) | Storage warning banner |
| `--color-success` | `#16A34A` (green) | Completion checkbox fill |
| `--color-text-muted` | `#9CA3AF` (gray) | Completed task text, description text |
| `--color-bg` | `#FFFFFF` (white) | Page background |
| `--color-border` | `#E5E7EB` (light gray) | Input borders, dividers |
| `--border-radius` | `6px` | Inputs, buttons, cards |
| `--font-size-base` | `16px` | Body text |
| `--font-size-sm` | `14px` | Description text, character counter, error messages |

---

*Document generated by Pivota Spec UX Designer | TaskTracker v1.0*
