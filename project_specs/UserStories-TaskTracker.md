# User Stories
## Task Tracker App
**Project:** TaskTracker  
**Version:** 1.0  
**Date:** 2026-04-27  
**Sources:** PRD-TaskTracker.md, FRD-TaskTracker.md, PERSONAS-TaskTracker.md, PROJECT.md

---

## Overview

This document contains all user stories for TaskTracker v1, organized by PRD feature. Each story follows the format:

> *As a [persona], I want to [action], so that [outcome].*

Stories include acceptance criteria (AC) and reference their source PRD feature ID. Persona names from PERSONAS-TaskTracker.md are used throughout.

**Personas referenced:**
- **Alex** = PER-01 Alex Chen (Focused Developer)
- **Maria** = PER-02 Maria Santos (Self-Employed Professional)
- **Jordan** = PER-03 Jordan Lee (Student)

---

## F0: Task Creation

### US-F0-01: Create a task with a title
**As Alex**, I want to type a task title and press Enter so that I can capture a new task instantly without reaching for the mouse.

**Acceptance Criteria:**
- [ ] A text input labeled "Task title" (or with placeholder "What needs to be done?") is present and focused on page load
- [ ] Pressing Enter while the title input is focused creates the task
- [ ] The new task appears at the top of the task list immediately
- [ ] The title input is cleared and re-focused after submission
- [ ] A task with only a title (no description) is created successfully

**PRD Feature:** F0 | **Priority:** P0

---

### US-F0-02: Create a task with a title and description
**As Maria**, I want to add a description when creating a task so that I can include context or client details that help me complete the work accurately later.

**Acceptance Criteria:**
- [ ] A description textarea is present below the title input on the creation form
- [ ] The description field is optional — the form submits without it
- [ ] The description is saved and displayed on the task item
- [ ] Pressing Enter in the description textarea does NOT submit the form (allows multiline input)
- [ ] The description textarea is cleared after successful submission

**PRD Feature:** F0 | **Priority:** P0

---

### US-F0-03: Prevent submission of an empty task
**As Jordan**, I want to be prevented from accidentally submitting a blank task so that my task list only contains real, meaningful items.

**Acceptance Criteria:**
- [ ] Submitting the form with an empty or whitespace-only title is blocked
- [ ] An inline error message "Title is required" appears below the title field on failed submission
- [ ] The form does not reset or close on validation failure
- [ ] Focus remains on the title input after a failed submission

**PRD Feature:** F0 | **Priority:** P0

---

### US-F0-04: Title character limit enforcement
**As any user**, I want the title input to stop accepting characters at 255 so that task data stays clean and predictable.

**Acceptance Criteria:**
- [ ] The title input enforces a maximum of 255 characters
- [ ] Characters beyond 255 cannot be typed into the title field
- [ ] No error message is required for this limit (input simply stops accepting input)

**PRD Feature:** F0 | **Priority:** P0

---

### US-F0-05: Description character counter and limit
**As Maria**, I want to see a character count for the description field so that I know when I'm approaching the limit.

**Acceptance Criteria:**
- [ ] A character counter (e.g., "0/1000") is displayed below the description textarea
- [ ] The counter updates in real time as the user types
- [ ] The description field enforces a maximum of 1000 characters
- [ ] Characters beyond 1000 cannot be entered

**PRD Feature:** F0 | **Priority:** P0

---

## F1: Task List View

### US-F1-01: View all tasks in a list
**As Alex**, I want to see all my tasks in a single scrollable list so that I always have a complete picture of my outstanding work.

**Acceptance Criteria:**
- [ ] All tasks are displayed in a list below the filter bar
- [ ] Tasks are ordered newest-first (by `createdAt`)
- [ ] Each task item shows its title and completion status
- [ ] The list is scrollable when tasks overflow the viewport

**PRD Feature:** F1 | **Priority:** P0

---

### US-F1-02: View task description in the list
**As Maria**, I want to see the description of a task in the list so that I can recall the context without opening or editing the task.

**Acceptance Criteria:**
- [ ] The task description is displayed below the task title in the list item (if present)
- [ ] Long descriptions are truncated to 120 characters with "…"
- [ ] Tasks without a description display no description area (no empty space or placeholder)

**PRD Feature:** F1 | **Priority:** P0

---

### US-F1-03: See empty state when no tasks exist
**As Jordan**, I want to see a helpful message when my task list is empty so that I understand the app is working correctly and know how to get started.

**Acceptance Criteria:**
- [ ] When no tasks exist and filter is "all": "No tasks yet — add one above" is displayed
- [ ] When filter is "active" and no active tasks: "No active tasks — everything is done! 🎉" is displayed
- [ ] When filter is "completed" and no completed tasks: "No completed tasks yet" is displayed
- [ ] The empty state message is centered and visually distinct from the task list

**PRD Feature:** F1 | **Priority:** P0

---

### US-F1-04: Task list loads from localStorage on startup
**As Alex**, I want my tasks to still be there when I reload the page so that I never lose work that I've already captured.

**Acceptance Criteria:**
- [ ] Tasks saved in a previous session are displayed immediately on page load
- [ ] The task list is populated before the user interacts with anything
- [ ] If localStorage is empty, the empty state is displayed (not an error)

**PRD Feature:** F1 | **F6 cross-ref** | **Priority:** P0

---

## F2: Task Completion Toggle

### US-F2-01: Mark a task as complete
**As Jordan**, I want to check off a task when I finish it so that I can experience the satisfaction of progress and keep my list focused.

**Acceptance Criteria:**
- [ ] Each task item has a visible checkbox or toggle button
- [ ] Clicking the checkbox marks the task as complete (`completed: true`)
- [ ] Completed tasks display with strikethrough text and muted/grayed styling immediately
- [ ] The change persists to localStorage

**PRD Feature:** F2 | **Priority:** P0

---

### US-F2-02: Mark a completed task as active again
**As Alex**, I want to uncheck a completed task so that I can reopen work that was marked done prematurely.

**Acceptance Criteria:**
- [ ] Clicking the checkbox on a completed task reverts it to incomplete (`completed: false`)
- [ ] The strikethrough and muted styling are removed immediately
- [ ] The task appears in "Active" filter view after unchecking
- [ ] The change persists to localStorage

**PRD Feature:** F2 | **Priority:** P0

---

### US-F2-03: Toggle is keyboard accessible
**As Alex**, I want to toggle task completion using the keyboard so that I can operate the app without switching to my mouse.

**Acceptance Criteria:**
- [ ] The completion checkbox is reachable via Tab key navigation
- [ ] Pressing Space or Enter while the checkbox is focused toggles the completion state
- [ ] The checkbox has an accessible label: "Mark '[task title]' as complete/incomplete"

**PRD Feature:** F2 | **Priority:** P0

---

### US-F2-04: Filter counts update when toggling
**As Maria**, I want the filter bar counts to update immediately when I toggle a task so that I always see accurate progress metrics.

**Acceptance Criteria:**
- [ ] Active count decrements by 1 when a task is marked complete
- [ ] Completed count increments by 1 when a task is marked complete
- [ ] Counts reverse correctly when unchecking a completed task
- [ ] Total count in "All" filter never changes on toggle

**PRD Feature:** F2 | **F5 cross-ref** | **Priority:** P0

---

## F3: Task Editing

### US-F3-01: Edit a task's title
**As Maria**, I want to edit the title of an existing task so that I can update it when client scope changes without deleting and recreating the task.

**Acceptance Criteria:**
- [ ] An "Edit" button is visible on each task item
- [ ] Clicking "Edit" switches the task item to edit mode
- [ ] The title renders as an editable input pre-populated with the current title
- [ ] Clicking "Save" updates the task title in the list and in localStorage
- [ ] The task item returns to read-only mode after saving

**PRD Feature:** F3 | **Priority:** P0

---

### US-F3-02: Edit a task's description
**As Maria**, I want to edit the description of a task so that I can add, update, or remove context as the work evolves.

**Acceptance Criteria:**
- [ ] In edit mode, a textarea for description is shown pre-populated with the current description
- [ ] Saving an edited description updates the task item immediately
- [ ] The description can be cleared (saved as empty string)

**PRD Feature:** F3 | **Priority:** P0

---

### US-F3-03: Cancel an edit without saving
**As Alex**, I want to cancel an edit so that I can exit edit mode without accidentally changing a task.

**Acceptance Criteria:**
- [ ] A "Cancel" button is shown in edit mode alongside "Save"
- [ ] Clicking "Cancel" discards all edits and returns to read-only mode
- [ ] The original title and description are displayed unchanged after cancel
- [ ] Pressing Escape also cancels the edit

**PRD Feature:** F3 | **Priority:** P0

---

### US-F3-04: Editing validates the title
**As any user**, I want the edit form to prevent saving with an empty title so that all tasks maintain a meaningful, non-blank title.

**Acceptance Criteria:**
- [ ] Attempting to save with an empty or whitespace-only title is blocked
- [ ] An inline error message "Title is required" appears below the title input
- [ ] Edit mode remains open on validation failure
- [ ] Pressing Enter in the title input while editing triggers save with validation

**PRD Feature:** F3 | **Priority:** P0

---

### US-F3-05: Only one task can be in edit mode at a time
**As any user**, I want only one task to be editable at a time so that the interface stays clean and I don't accidentally edit the wrong task.

**Acceptance Criteria:**
- [ ] Opening edit mode on a second task while another is being edited is either blocked or auto-saves/cancels the first task
- [ ] The UI never shows two tasks in edit mode simultaneously

**PRD Feature:** F3 | **Priority:** P0

---

## F4: Task Deletion

### US-F4-01: Delete a task
**As Maria**, I want to delete a task that is no longer relevant so that my task list stays clean and only shows current, real work items.

**Acceptance Criteria:**
- [ ] Each task item has a "Delete" button (trash icon or text)
- [ ] Clicking "Delete" shows a confirmation prompt before deletion
- [ ] Confirming removes the task from the list and from localStorage immediately
- [ ] Cancelling the confirmation leaves the task unchanged

**PRD Feature:** F4 | **Priority:** P0

---

### US-F4-02: Confirmation prevents accidental deletion
**As Jordan**, I want a confirmation step before a task is deleted so that I don't accidentally lose a task by misclicking.

**Acceptance Criteria:**
- [ ] Confirmation prompt text reads: "Delete '[task title]'? This cannot be undone."
- [ ] Two actions are shown: "Delete" (destructive, styled prominently) and "Cancel"
- [ ] No task is deleted unless the user explicitly confirms
- [ ] The confirmation can be a native browser dialog or an inline UI element

**PRD Feature:** F4 | **Priority:** P0

---

## F5: Status Filtering

### US-F5-01: Filter tasks by status
**As Alex**, I want to switch between "All", "Active", and "Completed" views so that I can focus on just the work that matters for my current context.

**Acceptance Criteria:**
- [ ] Three filter options are rendered: "All", "Active", "Completed"
- [ ] Clicking "Active" shows only tasks with `completed: false`
- [ ] Clicking "Completed" shows only tasks with `completed: true`
- [ ] Clicking "All" shows all tasks regardless of status
- [ ] The active filter option is visually highlighted

**PRD Feature:** F5 | **Priority:** P0

---

### US-F5-02: Filter bar shows task counts
**As Maria**, I want to see the number of tasks in each filter so that I can assess my workload at a glance without counting tasks manually.

**Acceptance Criteria:**
- [ ] Each filter option displays the count of tasks it would show (e.g., "All (5)", "Active (3)", "Completed (2)")
- [ ] Counts update in real time as tasks are created, toggled, or deleted
- [ ] Counts are always accurate — no stale or wrong numbers

**PRD Feature:** F5 | **Priority:** P0

---

### US-F5-03: Filter selection persists across page reloads
**As Jordan**, I want the filter I selected to still be active after I refresh the page so that my focused "Active" view is preserved during a study session.

**Acceptance Criteria:**
- [ ] The active filter is saved to `localStorage["tasktracker_filter"]` on selection
- [ ] On page reload, the previously selected filter is restored
- [ ] If no filter is stored, "All" is the default

**PRD Feature:** F5 | **F6 cross-ref** | **Priority:** P0

---

## F6: Data Persistence

### US-F6-01: Tasks survive page refresh
**As any user**, I want my tasks to be there after I reload the page so that I never lose work I've captured.

**Acceptance Criteria:**
- [ ] All tasks visible before a page reload are still present and unchanged after reload
- [ ] Task titles, descriptions, completion states, and ordering are all preserved
- [ ] No task data is lost on browser reload, tab close, or browser restart

**PRD Feature:** F6 | **Priority:** P0

---

### US-F6-02: Corrupted storage is handled gracefully
**As any user**, I want the app to start fresh if my stored data is corrupted rather than showing an error page, so that the app remains usable even if something goes wrong.

**Acceptance Criteria:**
- [ ] If `localStorage["tasktracker_tasks"]` contains invalid JSON, the app starts with an empty task list
- [ ] A non-blocking warning banner is shown: "Previous task data could not be loaded. Starting fresh."
- [ ] No unhandled errors or blank screens result from corrupted localStorage

**PRD Feature:** F6 | **Priority:** P0

---

### US-F6-03: Storage limit warning
**As any user**, I want to be warned when approaching the task limit so that I can take action before task creation is blocked.

**Acceptance Criteria:**
- [ ] When 900 tasks exist, a non-blocking banner displays: "You have 900 tasks. Maximum is 1,000."
- [ ] When 1,000 tasks exist, the "Add Task" button is disabled with message: "Task limit reached (1,000). Delete some tasks to add new ones."
- [ ] The warning disappears when the task count drops below 900

**PRD Feature:** F6 | **Priority:** P0

---

## Story Summary

| Story ID | Feature | Persona | Priority |
|----------|---------|---------|---------|
| US-F0-01 | F0 Task Creation | Alex | P0 |
| US-F0-02 | F0 Task Creation | Maria | P0 |
| US-F0-03 | F0 Task Creation | Jordan | P0 |
| US-F0-04 | F0 Task Creation | All | P0 |
| US-F0-05 | F0 Task Creation | Maria | P0 |
| US-F1-01 | F1 Task List View | Alex | P0 |
| US-F1-02 | F1 Task List View | Maria | P0 |
| US-F1-03 | F1 Task List View | Jordan | P0 |
| US-F1-04 | F1 Task List View | Alex | P0 |
| US-F2-01 | F2 Completion Toggle | Jordan | P0 |
| US-F2-02 | F2 Completion Toggle | Alex | P0 |
| US-F2-03 | F2 Completion Toggle | Alex | P0 |
| US-F2-04 | F2 Completion Toggle | Maria | P0 |
| US-F3-01 | F3 Task Editing | Maria | P0 |
| US-F3-02 | F3 Task Editing | Maria | P0 |
| US-F3-03 | F3 Task Editing | Alex | P0 |
| US-F3-04 | F3 Task Editing | All | P0 |
| US-F3-05 | F3 Task Editing | All | P0 |
| US-F4-01 | F4 Task Deletion | Maria | P0 |
| US-F4-02 | F4 Task Deletion | Jordan | P0 |
| US-F5-01 | F5 Status Filtering | Alex | P0 |
| US-F5-02 | F5 Status Filtering | Maria | P0 |
| US-F5-03 | F5 Status Filtering | Jordan | P0 |
| US-F6-01 | F6 Data Persistence | All | P0 |
| US-F6-02 | F6 Data Persistence | All | P0 |
| US-F6-03 | F6 Data Persistence | All | P0 |

**Total: 26 user stories across 7 features and 3 personas.**

---

*Document generated by Pivota Spec UserStories Generator | TaskTracker v1.0*
