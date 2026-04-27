# Story Map
## Task Tracker App
**Project:** TaskTracker  
**Version:** 1.0  
**Date:** 2026-04-27  
**Sources:** PERSONAS-TaskTracker.md, JTBD-TaskTracker.md, JOURNEYS-TaskTracker.md, UserStories-TaskTracker.md, PRD-TaskTracker.md

---

## 1. Overview

The Story Map organizes all user stories by activity backbone (left-to-right user workflow) and release priority (top-to-bottom). It maps persona journeys to epics and stories, with Natural Acceptance Criteria (NaC) derived from JTBD outcome statements.

**Backbone (User Activities, left to right):**
1. Open App → 2. Create Task → 3. View Tasks → 4. Filter Tasks → 5. Complete Task → 6. Edit Task → 7. Delete Task

---

## 2. Story Map Grid

### Backbone Level 1: Activities

```
[Open App] → [Create Task] → [View Tasks] → [Filter Tasks] → [Complete Task] → [Edit Task] → [Delete Task]
```

### Backbone Level 2: Epics

| Activity | Epic |
|----------|------|
| Open App | EPIC-01: App Initialization & Data Load |
| Create Task | EPIC-02: Task Creation |
| View Tasks | EPIC-03: Task List Display |
| Filter Tasks | EPIC-04: Status Filtering |
| Complete Task | EPIC-05: Task Completion |
| Edit Task | EPIC-06: Task Editing |
| Delete Task | EPIC-07: Task Deletion |

---

## 3. Epics & Stories with NaC

---

### EPIC-01: App Initialization & Data Load
**PRD Feature:** F6  
**JTBD Outcome:** Users trust that tasks captured in previous sessions are still available

**Natural Acceptance Criteria (NaC):**
> A user can close and reopen the browser, return to TaskTracker, and find their tasks exactly as they left them — titles, descriptions, completion states, and active filter all restored.

**Stories:**

| Story ID | Story | Persona | Release |
|----------|-------|---------|---------|
| US-F1-04 | Tasks load from localStorage on startup | Alex | R1 |
| US-F6-01 | Tasks survive page refresh | All | R1 |
| US-F6-02 | Corrupted storage handled gracefully | All | R1 |
| US-F6-03 | Storage limit warning shown | All | R1 |
| US-F5-03 | Filter selection persists across reloads | Jordan | R1 |

---

### EPIC-02: Task Creation
**PRD Feature:** F0  
**JTBD Outcome:** Users can capture any task in under 10 seconds with zero setup

**Natural Acceptance Criteria (NaC):**
> A user can open TaskTracker, type a task title, press Enter, and see the task appear at the top of the list — all without using the mouse or navigating anywhere.

**Stories:**

| Story ID | Story | Persona | Release |
|----------|-------|---------|---------|
| US-F0-01 | Create a task with a title | Alex | R1 |
| US-F0-02 | Create a task with title and description | Maria | R1 |
| US-F0-03 | Prevent submission of empty task | Jordan | R1 |
| US-F0-04 | Title character limit enforcement | All | R1 |
| US-F0-05 | Description character counter and limit | Maria | R1 |

---

### EPIC-03: Task List Display
**PRD Feature:** F1  
**JTBD Outcome:** Users can see all their tasks and their status without any navigation

**Natural Acceptance Criteria (NaC):**
> A user can open TaskTracker and immediately see all their tasks in a single scrollable list, with each task's title, description (if any), and completion status clearly visible — including a meaningful message when no tasks exist.

**Stories:**

| Story ID | Story | Persona | Release |
|----------|-------|---------|---------|
| US-F1-01 | View all tasks in a list | Alex | R1 |
| US-F1-02 | View task description in the list | Maria | R1 |
| US-F1-03 | See empty state when no tasks exist | Jordan | R1 |

---

### EPIC-04: Status Filtering
**PRD Feature:** F5  
**JTBD Outcome:** Users can instantly narrow their view to only the tasks relevant to their current context

**Natural Acceptance Criteria (NaC):**
> A user can click "Active" and see only incomplete tasks, click "Completed" and see only done tasks, and see accurate counts for each — all updating in real time as tasks change.

**Stories:**

| Story ID | Story | Persona | Release |
|----------|-------|---------|---------|
| US-F5-01 | Filter tasks by status | Alex | R1 |
| US-F5-02 | Filter bar shows task counts | Maria | R1 |
| US-F5-03 | Filter selection persists across reloads | Jordan | R1 |

---

### EPIC-05: Task Completion
**PRD Feature:** F2  
**JTBD Outcome:** Users can mark a task done and see immediate, satisfying visual confirmation

**Natural Acceptance Criteria (NaC):**
> A user can check off a task and see it immediately styled as completed (strikethrough, muted), with the filter counts updating — and uncheck it to revert if needed. The change persists across page reloads.

**Stories:**

| Story ID | Story | Persona | Release |
|----------|-------|---------|---------|
| US-F2-01 | Mark a task as complete | Jordan | R1 |
| US-F2-02 | Mark a completed task as active again | Alex | R1 |
| US-F2-03 | Toggle is keyboard accessible | Alex | R1 |
| US-F2-04 | Filter counts update when toggling | Maria | R1 |

---

### EPIC-06: Task Editing
**PRD Feature:** F3  
**JTBD Outcome:** Users can update a task's details in place without losing context or recreating the task

**Natural Acceptance Criteria (NaC):**
> A user can click "Edit" on any task, change the title or description in a pre-populated form, and save the changes — or cancel without losing the original content. Only one task can be edited at a time.

**Stories:**

| Story ID | Story | Persona | Release |
|----------|-------|---------|---------|
| US-F3-01 | Edit a task's title | Maria | R1 |
| US-F3-02 | Edit a task's description | Maria | R1 |
| US-F3-03 | Cancel an edit without saving | Alex | R1 |
| US-F3-04 | Editing validates the title | All | R1 |
| US-F3-05 | Only one task in edit mode at a time | All | R1 |

---

### EPIC-07: Task Deletion
**PRD Feature:** F4  
**JTBD Outcome:** Users can permanently remove a task after a confirmation step that prevents accidental deletion

**Natural Acceptance Criteria (NaC):**
> A user can delete a task, see a confirmation prompt with the task's name, and confirm to have it permanently removed from the list and storage — or cancel to keep it.

**Stories:**

| Story ID | Story | Persona | Release |
|----------|-------|---------|---------|
| US-F4-01 | Delete a task | Maria | R1 |
| US-F4-02 | Confirmation prevents accidental deletion | Jordan | R1 |

---

## 4. Release Plan

### Release 1 (R1) — Full MVP

All 26 user stories are in R1. There is no R2 for this release cycle (all features are P0; all are required for a functional MVP).

**R1 Scope:**
- All 7 epics (EPIC-01 through EPIC-07)
- All 26 user stories (US-F0-01 through US-F6-03)
- All 3 personas can complete at least one end-to-end journey

**R1 Persona Coverage:**

| Persona | Journeys Completable in R1 |
|---------|---------------------------|
| PER-01 Alex | JRN-01.01 (Task Capture), JRN-01.02 (Progress Review) |
| PER-02 Maria | JRN-02.01 (Capture + Edit), JRN-02.02 (End-of-Day Review) |
| PER-03 Jordan | JRN-03.01 (Quick Dump), JRN-03.02 (Focus Mode) |

All personas can complete all their journeys end-to-end with R1 stories.

---

## 5. Persona × Epic Coverage Matrix

| Epic | PER-01 Alex | PER-02 Maria | PER-03 Jordan |
|------|:-----------:|:------------:|:-------------:|
| EPIC-01: App Init | ✓ | ✓ | ✓ |
| EPIC-02: Task Creation | ✓ | ✓ | ✓ |
| EPIC-03: Task List | ✓ | ✓ | ✓ |
| EPIC-04: Filtering | ✓ | ✓ | ✓ |
| EPIC-05: Completion | ✓ | ✓ | ✓ |
| EPIC-06: Editing | ○ (low priority) | ✓ (critical) | ○ (rare) |
| EPIC-07: Deletion | ○ (periodic) | ✓ (important) | ○ (periodic) |

✓ = Primary use case for this persona | ○ = Secondary / occasional use

---

## 6. JTBD → NaC → Story Traceability

| JTBD Job | NaC Source Epic | Stories |
|----------|----------------|---------|
| JOB-PER01-01: Capture without breaking flow | EPIC-02 | US-F0-01 |
| JOB-PER01-02: Review daily progress | EPIC-03, EPIC-04 | US-F1-01, US-F5-01, US-F5-02 |
| JOB-PER01-03: Close out completed work | EPIC-05 | US-F2-01, US-F2-02 |
| JOB-PER02-01: Capture client requests | EPIC-02 | US-F0-01, US-F0-02 |
| JOB-PER02-02: Update task scope | EPIC-06 | US-F3-01, US-F3-02 |
| JOB-PER02-03: End-of-day review | EPIC-03, EPIC-04 | US-F1-01, US-F5-01 |
| JOB-PER02-04: Remove stale tasks | EPIC-07 | US-F4-01, US-F4-02 |
| JOB-PER03-01: Dump tasks quickly | EPIC-02 | US-F0-01, US-F0-03 |
| JOB-PER03-02: Enter focus mode | EPIC-04 | US-F5-01, US-F5-03 |
| JOB-PER03-03: Experience progress | EPIC-05 | US-F2-01, US-F2-04 |

---

*Document generated by Pivota Spec StoryMap Generator | TaskTracker v1.0*
