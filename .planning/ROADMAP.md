# Roadmap: Task Tracker App

## Overview

A focused 5-phase build delivering a complete single-user task manager. Starting with project scaffolding and tooling, then building core CRUD operations, layering filtering and views, wiring up localStorage persistence, and finishing with quality validation (performance, accessibility, responsiveness). Each phase is independently verifiable and unblocks the next.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Foundation** - Project scaffolding, build tooling, and test infrastructure
- [ ] **Phase 2: Core Task CRUD** - Create, view, toggle, edit, and delete tasks
- [ ] **Phase 3: Filtering & Views** - Filter by status, empty states, and filter persistence
- [ ] **Phase 4: Data Persistence** - localStorage read/write with graceful error handling
- [ ] **Phase 5: Quality & Polish** - Performance, accessibility, responsiveness, and test coverage

## Phase Details

### Phase 1: Foundation
**Goal**: Project is scaffolded with a working build pipeline, linting, and test runner ready for feature development
**Depends on**: Nothing (first phase)
**Requirements**: NFR-04, NFR-05
**Success Criteria** (what must be TRUE):
  1. Running `npm run dev` serves the application in a browser with hot reload
  2. Running `npm run build` produces a production bundle ≤ 150KB gzipped
  3. Running `npm test` executes the test suite and reports results (0 tests pass initially)
  4. Linting and formatting tools run without errors on the initial codebase
**Plans**: TBD

Plans:
- [ ] 01-01: Scaffold project with chosen framework, build tool, and dev server
- [ ] 01-02: Configure linting, formatting, and test runner with coverage reporting

### Phase 2: Core Task CRUD
**Goal**: Users can create, view, toggle, edit, and delete tasks in a functional UI
**Depends on**: Phase 1
**Requirements**: TASK-01, TASK-02, TASK-03, TASK-04, TASK-05
**Success Criteria** (what must be TRUE):
  1. User can type a title (required, max 255 chars), optional description (max 1000 chars), and submit via button or Enter to add a task to the list
  2. All tasks appear in a scrollable list showing title, description preview, and completion status
  3. User can click a toggle on any task to mark it complete (strikethrough + muted styling) or incomplete, with immediate visual feedback
  4. User can click Edit on any task, modify title and/or description inline, and save or cancel the changes
  5. User can click Delete on any task, confirm via a prompt, and the task is permanently removed from the list
**Plans**: TBD

Plans:
- [ ] 02-01: Task data model and state management (add, toggle, edit, delete operations)
- [ ] 02-02: Task creation form UI (title, description, submit button/Enter key)
- [ ] 02-03: Task list UI with item display, toggle, edit mode, and delete with confirmation

### Phase 3: Filtering & Views
**Goal**: Users can filter tasks by status and receive clear feedback when the list is empty
**Depends on**: Phase 2
**Requirements**: VIEW-01, VIEW-02, VIEW-03
**Success Criteria** (what must be TRUE):
  1. User can click All | Active | Completed filter tabs and the task list updates immediately to show only matching tasks, with a count displayed per filter
  2. When the current filter has no matching tasks, a contextual empty state message is displayed (e.g., "No active tasks" or "No completed tasks")
  3. When the user reloads the page, the previously selected filter is still active (not reset to All)
**Plans**: TBD

Plans:
- [ ] 03-01: Filter state management and tab UI with per-filter task counts
- [ ] 03-02: Empty state component and filter persistence (sessionStorage or URL param)

### Phase 4: Data Persistence
**Goal**: Task data survives page refresh and browser restart, with safe handling of corrupted storage
**Depends on**: Phase 3
**Requirements**: DATA-01, DATA-02
**Success Criteria** (what must be TRUE):
  1. After creating or modifying tasks, reloading the page (or closing and reopening the browser) restores all tasks exactly as they were
  2. If localStorage contains corrupted or unrecognizable data, the app starts with an empty task list without crashing or showing an error to the user
**Plans**: TBD

Plans:
- [ ] 04-01: localStorage read/write integration with graceful corruption handling and reset-to-empty fallback

### Phase 5: Quality & Polish
**Goal**: Application meets performance, accessibility, and responsiveness standards and has verified test coverage
**Depends on**: Phase 4
**Requirements**: NFR-01, NFR-02, NFR-03
**Success Criteria** (what must be TRUE):
  1. Task list renders within 100ms for 500 tasks and all UI interactions (toggle, edit, delete) respond within 50ms
  2. All interactive elements are reachable and operable via keyboard alone; ARIA labels are present; color contrast meets WCAG 2.1 AA (≥ 4.5:1)
  3. The application is functional and readable at 320px viewport width and looks clean at 1440px with no horizontal scrolling or overflow
  4. Task state logic has ≥ 80% unit test coverage and all CRUD operations have passing integration tests
**Plans**: TBD

Plans:
- [ ] 05-01: Performance audit and optimization (render benchmarks, interaction timing)
- [ ] 05-02: Accessibility audit and fixes (keyboard nav, ARIA, contrast)
- [ ] 05-03: Responsive layout polish (320px–1440px viewport testing and fixes)
- [ ] 05-04: Test coverage audit — unit tests for state logic, integration tests for CRUD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundation | 0/2 | Not started | - |
| 2. Core Task CRUD | 0/3 | Not started | - |
| 3. Filtering & Views | 0/2 | Not started | - |
| 4. Data Persistence | 0/1 | Not started | - |
| 5. Quality & Polish | 0/4 | Not started | - |
