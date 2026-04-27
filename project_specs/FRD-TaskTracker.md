# Functional Requirements Document (FRD)
## Task Tracker App
**Project:** TaskTracker  
**Version:** 1.0  
**Date:** 2026-04-27  
**Source:** PRD-TaskTracker.md  
**Status:** Draft

---

## 1. Introduction

This Functional Requirements Document (FRD) provides detailed specifications for all features defined in the TaskTracker PRD. It expands each PRD feature (F0–F6) into precise functional requirements, data models, UI behaviors, validation rules, error handling, and API/state contracts.

TaskTracker v1 is a client-side-only Single Page Application (SPA). There is no backend server. All data operations occur in the browser using React component state synchronized to `localStorage`.

---

## 2. System Overview

### 2.1 Architecture Context

```
Browser
├── React SPA (Vite build)
│   ├── App Component (root state)
│   ├── TaskInput Component
│   ├── FilterBar Component
│   └── TaskList Component
│       └── TaskItem Component (×N)
└── localStorage (persistence layer)
    └── Key: "tasktracker_tasks" → JSON array of Task objects
    └── Key: "tasktracker_filter" → string ("all" | "active" | "completed")
```

### 2.2 Data Model

#### Task Object Schema

```typescript
interface Task {
  id: string;           // UUID v4, generated at creation time
  title: string;        // Required; 1–255 characters
  description: string;  // Optional; 0–1000 characters; default ""
  completed: boolean;   // false on creation
  createdAt: string;    // ISO 8601 timestamp (e.g. "2026-04-27T09:00:00.000Z")
  updatedAt: string;    // ISO 8601 timestamp; updated on every mutation
}
```

#### Filter State Schema

```typescript
type FilterState = "all" | "active" | "completed";
// Default: "all"
```

### 2.3 localStorage Schema

```
localStorage["tasktracker_tasks"]   → JSON.stringify(Task[])
localStorage["tasktracker_filter"]  → "all" | "active" | "completed"
```

---

## 3. Feature Specifications

---

### FR-F0: Task Creation

**PRD Reference:** F0 — Task Creation (P0)

#### FR-F0.1 — Input Form

The application shall render a task creation form at the top of the page containing:
- A text input field labeled "Task title" (or placeholder "What needs to be done?"), required
- A textarea field labeled "Description (optional)" with placeholder "Add details…", optional
- An "Add Task" submit button

#### FR-F0.2 — Submission Triggers

The form shall submit on:
- Click of the "Add Task" button
- Press of the Enter key when focus is in the title input field (description textarea shall NOT submit on Enter to allow multiline input)

#### FR-F0.3 — Title Validation

- The title field shall be required; submission with an empty or whitespace-only title shall be blocked
- An inline validation message "Title is required" shall appear below the title field on failed submission
- The title field shall enforce a maximum of 255 characters; characters beyond 255 shall not be entered
- Leading/trailing whitespace in the title shall be trimmed before saving

#### FR-F0.4 — Description Validation

- The description field shall be optional
- The description field shall enforce a maximum of 1000 characters
- A character counter (e.g., "0/1000") should be displayed below the description textarea
- Leading/trailing whitespace shall be trimmed before saving

#### FR-F0.5 — Task Creation Behavior

On successful submission:
1. Generate a new Task object with a UUID v4 `id`, `completed: false`, and the current timestamp for both `createdAt` and `updatedAt`
2. Prepend the new task to the tasks array (newest first)
3. Persist the updated tasks array to `localStorage["tasktracker_tasks"]`
4. Clear the title input and description textarea
5. Return focus to the title input field
6. The task list shall immediately display the new task at the top

#### FR-F0.6 — Loading State

The "Add Task" button shall be disabled during the synchronous localStorage write to prevent double-submission (write completes in < 5ms; spinner/disabled state displayed transiently).

---

### FR-F1: Task List View

**PRD Reference:** F1 — Task List View (P0)

#### FR-F1.1 — List Rendering

The application shall render a list of task items below the filter bar. The list shall display tasks in descending creation order (newest first) by default.

#### FR-F1.2 — Task Item Display

Each task item in the list shall display:
- A completion checkbox (or toggle) on the left
- The task title (full text, not truncated, with strikethrough if `completed: true`)
- The task description, if present (truncated to 120 characters with "…" if longer; full text revealed on expand or hover tooltip — v1 nice-to-have)
- An "Edit" button (pencil icon or text link)
- A "Delete" button (trash icon or text link)
- Visual muting (reduced opacity or gray text) for completed tasks

#### FR-F1.3 — Empty State

When no tasks match the active filter, the list shall display:
- For "all" filter: "No tasks yet — add one above" with a call-to-action hint
- For "active" filter: "No active tasks — everything is done! 🎉"
- For "completed" filter: "No completed tasks yet"

#### FR-F1.4 — List Performance

The task list shall render ≤ 100ms with up to 500 tasks. Virtualization is not required for v1 but may be added if performance degrades.

#### FR-F1.5 — Initial Load

On application startup, the task list shall be populated from `localStorage["tasktracker_tasks"]`. If the key is absent or contains invalid JSON, the application shall initialize with an empty task array and log a console warning.

---

### FR-F2: Task Completion Toggle

**PRD Reference:** F2 — Task Completion Toggle (P0)

#### FR-F2.1 — Toggle Mechanism

Each task item shall include a checkbox (or visually equivalent toggle button) that reflects the task's `completed` state:
- Unchecked = `completed: false` (active task)
- Checked = `completed: true` (completed task)

#### FR-F2.2 — Toggle Behavior

On checkbox activation:
1. Flip the `completed` boolean on the target task
2. Update `updatedAt` to the current timestamp
3. Persist the updated tasks array to localStorage
4. Update the task item's visual style immediately (strikethrough text, muted color)

#### FR-F2.3 — Accessibility

The checkbox shall be a native `<input type="checkbox">` or an ARIA-compliant custom toggle with:
- `aria-label` = "Mark '[task title]' as [complete/incomplete]"
- Keyboard accessible via Tab and Space/Enter

#### FR-F2.4 — Filter Interaction

Toggling a task's completion status in a filtered view (e.g., "Active") shall:
- Remove the task from the current filtered view immediately (animated slide-out or fade — v1 nice-to-have)
- Update the filter counts in the filter bar

---

### FR-F3: Task Editing

**PRD Reference:** F3 — Task Editing (P0)

#### FR-F3.1 — Edit Trigger

A task's edit mode shall be triggered by:
- Clicking the "Edit" button on the task item

#### FR-F3.2 — Edit Mode UI

When a task enters edit mode:
- The task title renders as an editable text input, pre-populated with the current title
- The task description renders as an editable textarea, pre-populated with the current description
- A "Save" button and a "Cancel" button replace the "Edit" button
- All other task items remain in read-only state (only one task can be in edit mode at a time)

#### FR-F3.3 — Save Behavior

On "Save":
1. Apply the same validation rules as FR-F0.3 and FR-F0.4
2. If validation passes:
   - Update the task's `title` and `description` fields
   - Update `updatedAt` to the current timestamp
   - Persist the updated tasks array to localStorage
   - Return the task item to read-only display mode
3. If validation fails, display inline error message; remain in edit mode

#### FR-F3.4 — Cancel Behavior

On "Cancel":
- Discard all edits
- Return the task item to read-only display mode with the original values

#### FR-F3.5 — Keyboard Shortcuts

- Pressing Escape while in edit mode shall trigger Cancel
- Pressing Enter while focus is in the title input shall trigger Save

---

### FR-F4: Task Deletion

**PRD Reference:** F4 — Task Deletion (P0)

#### FR-F4.1 — Delete Trigger

A task's deletion shall be triggered by clicking the "Delete" button on the task item.

#### FR-F4.2 — Confirmation

Before deletion is executed, the application shall display a confirmation prompt:
- Text: "Delete '[task title]'? This cannot be undone."
- Two actions: "Delete" (confirm, destructive — styled red/danger) and "Cancel"
- The prompt may be implemented as a native `window.confirm()` dialog or an inline confirmation UI
- If the user cancels, no changes are made

#### FR-F4.3 — Deletion Behavior

On deletion confirmation:
1. Remove the task with the matching `id` from the tasks array
2. Persist the updated tasks array to localStorage
3. Remove the task item from the rendered list immediately
4. If the deleted task was in edit mode, discard the edit mode first

#### FR-F4.4 — Not Found Handling

If the task `id` is not found in the current tasks array (e.g., race condition), the application shall log a console warning and take no further action.

---

### FR-F5: Status Filtering

**PRD Reference:** F5 — Status Filtering (P0)

#### FR-F5.1 — Filter Options

The application shall render a filter bar with three mutually exclusive filter options:
- **All** — show all tasks regardless of completion status
- **Active** — show only tasks where `completed: false`
- **Completed** — show only tasks where `completed: true`

#### FR-F5.2 — Filter Bar Display

The filter bar shall display:
- Three tab/button elements for each filter option
- The currently active filter option visually highlighted (underline, background, or bold — consistent with design system)
- A task count adjacent to each option (e.g., "All (5)", "Active (3)", "Completed (2)")
- Counts shall update in real time as tasks are created, toggled, or deleted

#### FR-F5.3 — Filter Behavior

On filter selection:
1. Update the active filter state to the selected value
2. Re-render the task list to show only tasks matching the filter
3. Persist the selected filter to `localStorage["tasktracker_filter"]`

#### FR-F5.4 — Filter Persistence

On application startup, the active filter shall be restored from `localStorage["tasktracker_filter"]`. If the stored value is absent or invalid, default to "all".

#### FR-F5.5 — Empty State

When the filtered task list is empty, the appropriate empty state message from FR-F1.3 shall be displayed.

---

### FR-F6: Data Persistence

**PRD Reference:** F6 — Data Persistence (P0)

#### FR-F6.1 — Write Strategy

All mutations to the task array (create, update, delete, toggle) shall synchronously write the full tasks array to `localStorage["tasktracker_tasks"]` as a JSON string immediately after the in-memory state update.

#### FR-F6.2 — Read on Startup

On application mount, the application shall:
1. Attempt to read `localStorage["tasktracker_tasks"]`
2. If present and valid JSON, parse and set as the initial tasks state
3. If absent, initialize with an empty array `[]`
4. If present but invalid JSON (parse error), initialize with `[]` and display a non-blocking warning banner: "Previous task data could not be loaded. Starting fresh."
5. Attempt to read `localStorage["tasktracker_filter"]`; restore or default to "all"

#### FR-F6.3 — Storage Quota Handling

If a localStorage write fails due to a `QuotaExceededError`:
- The in-memory state shall NOT be updated (rollback)
- Display an error notification: "Storage limit reached. Delete some tasks to continue."
- Log the error to the console

#### FR-F6.4 — Task Count Warning

When the task count reaches 900, display a non-blocking informational banner: "You have 900 tasks. Maximum is 1,000." At 1,000 tasks, task creation shall be blocked with the message: "Task limit reached (1,000). Delete some tasks to add new ones."

#### FR-F6.5 — Data Integrity

All localStorage reads shall be wrapped in `try/catch` blocks. No unhandled exceptions shall propagate to the user from localStorage operations.

---

## 4. UI State Machine Summary

```
Application States:
├── LOADING       (reading from localStorage on mount)
├── READY         (normal operational state)
│   ├── TASK_EDIT_PENDING  (one task in edit mode)
│   └── TASK_DELETE_CONFIRM (delete confirmation shown)
└── ERROR         (localStorage corrupted — shows warning, initializes empty)
```

---

## 5. Validation Rules Summary

| Field | Rule | Error Message |
|-------|------|--------------|
| Task Title (create) | Required, non-empty after trim | "Title is required" |
| Task Title (create) | Max 255 characters | Input blocked at 255 chars |
| Task Description (create) | Optional, max 1000 characters | Input blocked at 1000 chars |
| Task Title (edit) | Same as create rules | "Title is required" |
| Task Description (edit) | Same as create rules | — |

---

## 6. Error Handling Summary

| Scenario | Behavior |
|----------|----------|
| localStorage read fails | Initialize empty state; show warning banner |
| localStorage write fails (quota) | Rollback in-memory state; show error notification |
| Task ID not found on delete | Log warning; no UI change |
| Invalid filter value in storage | Default to "all" |
| Task count ≥ 900 | Show informational banner |
| Task count = 1,000 | Block creation; show error message |

---

## 7. Component Responsibility Map

| Component | Responsibilities |
|-----------|----------------|
| `App` | Root state (tasks[], activeFilter); localStorage read on mount; pass handlers down |
| `TaskInput` | Controlled form; validation; calls `onAddTask(title, description)` |
| `FilterBar` | Renders filter tabs; displays counts; calls `onFilterChange(filter)` |
| `TaskList` | Filters tasks array; renders TaskItem list; renders empty state |
| `TaskItem` | Displays task; handles edit mode; calls `onToggle(id)`, `onEdit(id, title, desc)`, `onDelete(id)` |

---

*Document generated by Pivota Spec FRD Generator | TaskTracker v1.0*
