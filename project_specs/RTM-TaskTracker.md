# Requirements Traceability Matrix (RTM)
## Task Tracker App
**Project:** TaskTracker  
**Version:** 1.0  
**Date:** 2026-04-27  
**Sources:** PRD-TaskTracker.md, FRD-TaskTracker.md, TechArch-TaskTracker.md, UserStories-TaskTracker.md, PERSONAS-TaskTracker.md, JTBD-TaskTracker.md, JOURNEYS-TaskTracker.md, STORY-MAP-TaskTracker.md

---

## 1. Overview

This Requirements Traceability Matrix (RTM) provides bidirectional traceability linking all TaskTracker v1 requirements across every specification document. It demonstrates that:
- Every PRD feature is specified in the FRD
- Every FRD requirement is implemented in TechArch
- Every PRD feature has associated User Stories
- Every User Story maps to a JTBD job and persona
- Every requirement has observable acceptance criteria

---

## 2. Traceability Matrix — Feature Level

| PRD Feature | FRD Spec Section | TechArch Component | User Stories | JTBD Jobs | Journey Steps | Story Map Epic |
|------------|-----------------|-------------------|-------------|-----------|--------------|---------------|
| **F0** Task Creation | FR-F0 (§3 FR-F0.1–FR-F0.6) | `TaskInput` component; `ADD_TASK` reducer action; `usePersistence` hook | US-F0-01, US-F0-02, US-F0-03, US-F0-04, US-F0-05 | JOB-PER01-01, JOB-PER02-01, JOB-PER03-01 | JRN-01.01 Steps 2–5, JRN-02.01 Steps 3–5, JRN-03.01 Steps 2–8 | EPIC-02 |
| **F1** Task List View | FR-F1 (§3 FR-F1.1–FR-F1.5) | `TaskList` component; `EmptyState` component; `App` state (tasks[]) | US-F1-01, US-F1-02, US-F1-03, US-F1-04 | JOB-PER01-02, JOB-PER02-03, JOB-PER03-03 | JRN-01.02 Steps 2–5, JRN-02.02 Steps 2–4, JRN-03.02 Steps 1–2 | EPIC-03 |
| **F2** Completion Toggle | FR-F2 (§3 FR-F2.1–FR-F2.4) | `TaskItem` checkbox; `TOGGLE_TASK` reducer action | US-F2-01, US-F2-02, US-F2-03, US-F2-04 | JOB-PER01-02, JOB-PER01-03, JOB-PER03-03 | JRN-01.02 (implied), JRN-02.02 Step 3, JRN-03.02 Steps 6–7 | EPIC-05 |
| **F3** Task Editing | FR-F3 (§3 FR-F3.1–FR-F3.5) | `TaskItem` edit mode (local state); `EDIT_TASK` reducer action | US-F3-01, US-F3-02, US-F3-03, US-F3-04, US-F3-05 | JOB-PER02-02 | JRN-02.01 Steps 7–10 | EPIC-06 |
| **F4** Task Deletion | FR-F4 (§3 FR-F4.1–FR-F4.4) | `TaskItem` delete confirm UI; `DELETE_TASK` reducer action | US-F4-01, US-F4-02 | JOB-PER02-04 | JRN-02.02 Step 5 | EPIC-07 |
| **F5** Status Filtering | FR-F5 (§3 FR-F5.1–FR-F5.5) | `FilterBar` component; `SET_FILTER` reducer action; `filteredTasks` derived state | US-F5-01, US-F5-02, US-F5-03 | JOB-PER01-02, JOB-PER02-03, JOB-PER03-02 | JRN-01.02 Steps 3–4, JRN-02.02 Step 2, JRN-03.02 Steps 2–4 | EPIC-04 |
| **F6** Data Persistence | FR-F6 (§3 FR-F6.1–FR-F6.5) | `usePersistence` hook; `storage.ts` utils; `LOAD_STATE` action; `App` useEffect | US-F6-01, US-F6-02, US-F6-03, US-F1-04, US-F5-03 | JOB-PER01-01, JOB-PER01-03, JOB-PER02-01, JOB-PER02-02, JOB-PER03-01, JOB-PER03-02 | JRN-01.01 Step 9 (implied), JRN-03.01 Step 9 | EPIC-01 |

---

## 3. User Story → Full Traceability

| Story ID | Story Title | PRD Feature | FRD Req | Persona | JTBD Job | Journey | Epic |
|---------|------------|------------|---------|---------|---------|---------|------|
| US-F0-01 | Create task with title | F0 | FR-F0.1, FR-F0.2, FR-F0.5 | PER-01 Alex | JOB-PER01-01 | JRN-01.01 | EPIC-02 |
| US-F0-02 | Create task with title + description | F0 | FR-F0.1, FR-F0.4, FR-F0.5 | PER-02 Maria | JOB-PER02-01 | JRN-02.01 | EPIC-02 |
| US-F0-03 | Prevent empty task submission | F0 | FR-F0.3 | PER-03 Jordan | JOB-PER03-01 | JRN-03.01 | EPIC-02 |
| US-F0-04 | Title character limit enforcement | F0 | FR-F0.3 | All | JOB-PER01-01, JOB-PER02-01, JOB-PER03-01 | — | EPIC-02 |
| US-F0-05 | Description character counter + limit | F0 | FR-F0.4 | PER-02 Maria | JOB-PER02-01 | JRN-02.01 | EPIC-02 |
| US-F1-01 | View all tasks in list | F1 | FR-F1.1, FR-F1.2 | PER-01 Alex | JOB-PER01-02 | JRN-01.02 | EPIC-03 |
| US-F1-02 | View task description in list | F1 | FR-F1.2 | PER-02 Maria | JOB-PER02-03 | JRN-02.02 | EPIC-03 |
| US-F1-03 | Empty state message | F1 | FR-F1.3 | PER-03 Jordan | JOB-PER03-01 | JRN-03.01 | EPIC-03 |
| US-F1-04 | Load tasks from localStorage on startup | F1, F6 | FR-F1.5, FR-F6.2 | PER-01 Alex | JOB-PER01-01 | JRN-01.01 | EPIC-01 |
| US-F2-01 | Mark task as complete | F2 | FR-F2.1, FR-F2.2 | PER-03 Jordan | JOB-PER03-03 | JRN-03.02 | EPIC-05 |
| US-F2-02 | Mark completed task as active again | F2 | FR-F2.1, FR-F2.2 | PER-01 Alex | JOB-PER01-03 | JRN-01.02 | EPIC-05 |
| US-F2-03 | Toggle is keyboard accessible | F2 | FR-F2.3 | PER-01 Alex | JOB-PER01-03 | JRN-01.01 | EPIC-05 |
| US-F2-04 | Filter counts update on toggle | F2, F5 | FR-F2.4, FR-F5.2 | PER-02 Maria | JOB-PER01-02, JOB-PER02-03 | JRN-02.02 | EPIC-05 |
| US-F3-01 | Edit task title | F3 | FR-F3.1, FR-F3.2, FR-F3.3 | PER-02 Maria | JOB-PER02-02 | JRN-02.01 | EPIC-06 |
| US-F3-02 | Edit task description | F3 | FR-F3.1, FR-F3.2, FR-F3.3 | PER-02 Maria | JOB-PER02-02 | JRN-02.01 | EPIC-06 |
| US-F3-03 | Cancel edit without saving | F3 | FR-F3.4 | PER-01 Alex | JOB-PER02-02 | JRN-02.01 | EPIC-06 |
| US-F3-04 | Edit validates title | F3 | FR-F3.3 | All | JOB-PER02-02 | JRN-02.01 | EPIC-06 |
| US-F3-05 | One task in edit mode at a time | F3 | FR-F3.2 | All | JOB-PER02-02 | JRN-02.01 | EPIC-06 |
| US-F4-01 | Delete a task | F4 | FR-F4.1, FR-F4.2, FR-F4.3 | PER-02 Maria | JOB-PER02-04 | JRN-02.02 | EPIC-07 |
| US-F4-02 | Confirmation prevents accidental deletion | F4 | FR-F4.2 | PER-03 Jordan | JOB-PER02-04 | JRN-02.02 | EPIC-07 |
| US-F5-01 | Filter tasks by status | F5 | FR-F5.1, FR-F5.2, FR-F5.3 | PER-01 Alex | JOB-PER01-02, JOB-PER03-02 | JRN-01.02, JRN-03.02 | EPIC-04 |
| US-F5-02 | Filter bar shows task counts | F5 | FR-F5.2 | PER-02 Maria | JOB-PER02-03 | JRN-02.02 | EPIC-04 |
| US-F5-03 | Filter persists across reloads | F5, F6 | FR-F5.4, FR-F6.1 | PER-03 Jordan | JOB-PER03-02 | JRN-03.02 | EPIC-04 |
| US-F6-01 | Tasks survive page refresh | F6 | FR-F6.1, FR-F6.2 | All | JOB-PER01-01, JOB-PER02-01, JOB-PER03-01 | JRN-03.01 | EPIC-01 |
| US-F6-02 | Corrupted storage handled gracefully | F6 | FR-F6.2, FR-F6.5 | All | — | — | EPIC-01 |
| US-F6-03 | Storage limit warning | F6 | FR-F6.3, FR-F6.4 | All | — | — | EPIC-01 |

---

## 4. FRD Requirement → Implementation Traceability

| FRD Section | Requirement | TechArch Component/Function | Test Coverage Target |
|------------|-------------|---------------------------|---------------------|
| FR-F0.1 | Input form with title + description fields | `TaskInput` component | US-F0-01, US-F0-02 |
| FR-F0.2 | Submit on Enter or button click | `TaskInput` `handleKeyDown` + `handleSubmit` | US-F0-01 |
| FR-F0.3 | Title required; max 255 chars | `TaskInput` validation logic | US-F0-03, US-F0-04 |
| FR-F0.4 | Description optional; max 1000 chars; counter | `TaskInput` `descriptionLength` state | US-F0-02, US-F0-05 |
| FR-F0.5 | Create Task action; prepend; clear form; refocus | `ADD_TASK` reducer; `TaskInput` post-submit | US-F0-01, US-F0-02 |
| FR-F0.6 | Button disabled during write | `TaskInput` disabled prop | US-F0-01 |
| FR-F1.1 | List rendering newest-first | `TaskList` sorts by `createdAt` desc | US-F1-01 |
| FR-F1.2 | Task item: title, desc (truncated), status, buttons | `TaskItem` render | US-F1-01, US-F1-02 |
| FR-F1.3 | Empty state messages per filter | `EmptyState` component with `activeFilter` prop | US-F1-03 |
| FR-F1.4 | Render ≤ 100ms for 500 tasks | `TaskList` — no virtualization in v1; benchmark test | NFR: Performance |
| FR-F1.5 | Load from localStorage on startup | `App` init + `LOAD_STATE` dispatch | US-F1-04 |
| FR-F2.1 | Checkbox reflects `completed` state | `TaskItem` checkbox controlled by `task.completed` | US-F2-01, US-F2-02 |
| FR-F2.2 | Toggle → flip boolean; update `updatedAt`; persist | `TOGGLE_TASK` reducer | US-F2-01, US-F2-02 |
| FR-F2.3 | Accessible checkbox with ARIA label | `TaskItem` `aria-label` on checkbox | US-F2-03 |
| FR-F2.4 | Filter interaction on toggle | `filteredTasks` derived in `TaskList`; counts in `FilterBar` | US-F2-04 |
| FR-F3.1 | Edit triggered by "Edit" button | `TaskItem` `isEditing` local state | US-F3-01 |
| FR-F3.2 | Edit mode: pre-populated inputs; Save/Cancel | `TaskItem` edit form render | US-F3-01, US-F3-02, US-F3-05 |
| FR-F3.3 | Save: validate → update → persist → read mode | `EDIT_TASK` reducer; `TaskItem` `handleSave` | US-F3-01, US-F3-04 |
| FR-F3.4 | Cancel: discard → read mode | `TaskItem` `handleCancel` | US-F3-03 |
| FR-F3.5 | ESC = cancel; Enter in title = save | `TaskItem` `handleKeyDown` | US-F3-03 |
| FR-F4.1 | Delete button on each task | `TaskItem` delete button | US-F4-01 |
| FR-F4.2 | Confirmation before delete | `TaskItem` confirm state / window.confirm | US-F4-01, US-F4-02 |
| FR-F4.3 | Delete → remove from array; persist | `DELETE_TASK` reducer | US-F4-01 |
| FR-F4.4 | Not found handling | `DELETE_TASK` reducer — filter returns original if no match | — |
| FR-F5.1 | Three filter options | `FilterBar` three `FilterButton` children | US-F5-01 |
| FR-F5.2 | Active filter highlighted; counts shown | `FilterBar` `activeFilter` prop; `taskCounts` prop | US-F5-01, US-F5-02 |
| FR-F5.3 | Filter → re-render list; persist to localStorage | `SET_FILTER` reducer; `usePersistence` hook | US-F5-01 |
| FR-F5.4 | Filter restored on startup | `App` init reads `localStorage["tasktracker_filter"]` | US-F5-03 |
| FR-F5.5 | Empty state per filter | `EmptyState` with `activeFilter` | US-F1-03 |
| FR-F6.1 | Synchronous write on every mutation | `usePersistence` useEffect | US-F6-01 |
| FR-F6.2 | Read on startup with error handling | `storage.ts` `loadState()` with try/catch | US-F1-04, US-F6-02 |
| FR-F6.3 | QuotaExceededError handling + rollback | `usePersistence` catch block; error state | US-F6-03 |
| FR-F6.4 | Task count warning at 900/1000 | `App` computed `taskCount`; warning banner component | US-F6-03 |
| FR-F6.5 | All localStorage reads in try/catch | `storage.ts` wraps all operations | US-F6-02 |

---

## 5. Non-Functional Requirements Traceability

| NFR | PRD §6 | TechArch Decision | Test Method |
|-----|--------|------------------|-------------|
| Performance ≤ 100ms (500 tasks) | PRD §6: Performance | No external state lib; synchronous renders; TechArch §6 | Vitest benchmark; browser DevTools |
| WCAG 2.1 AA accessibility | PRD §6: Accessibility | Native HTML elements; ARIA labels; TechArch §6 | axe-core in CI; manual keyboard test |
| Responsive 320px–1440px | PRD §6: Responsiveness | CSS Modules with breakpoints; TechArch §6; UX-Mockup §6 | Browser resize testing; BrowserStack |
| No data loss on refresh | PRD §6: Reliability | `usePersistence` synchronous writes; TechArch §3.4 | US-F6-01 automated test |
| Browser support (Chrome/FF/Safari/Edge 110+) | PRD §6: Browser Support | No cutting-edge APIs; `crypto.randomUUID()` supported; TechArch §1.3 | Cross-browser CI matrix |
| Bundle ≤ 150KB gzipped | PRD §6: Bundle Size | Vite tree-shaking; no CSS-in-JS; TechArch §1.3 | `vite build` + `gzip -l dist/*.js` |
| ≥ 80% test coverage | PRD §6: Testability | Reducer as pure function (100% testable); RTL component tests | `vitest --coverage` |

---

## 6. Persona × Requirement Coverage

| Requirement Area | PER-01 Alex | PER-02 Maria | PER-03 Jordan |
|-----------------|:-----------:|:------------:|:-------------:|
| F0: Task Creation | US-F0-01 | US-F0-01, US-F0-02, US-F0-05 | US-F0-01, US-F0-03 |
| F1: Task List View | US-F1-01, US-F1-04 | US-F1-01, US-F1-02 | US-F1-01, US-F1-03 |
| F2: Completion Toggle | US-F2-01, US-F2-02, US-F2-03 | US-F2-04 | US-F2-01 |
| F3: Task Editing | US-F3-03 | US-F3-01, US-F3-02 | — |
| F4: Task Deletion | — | US-F4-01 | US-F4-02 |
| F5: Status Filtering | US-F5-01 | US-F5-02 | US-F5-01, US-F5-03 |
| F6: Data Persistence | US-F6-01 | US-F6-01 | US-F6-01, US-F6-03 |

---

## 7. Test Case Coverage Matrix

| Test Suite | Stories Covered | Coverage Method |
|-----------|----------------|----------------|
| `reducer.test.ts` — ADD_TASK | US-F0-01, US-F0-03, US-F0-04 | Unit: Vitest pure function |
| `reducer.test.ts` — TOGGLE_TASK | US-F2-01, US-F2-02, US-F2-04 | Unit: Vitest pure function |
| `reducer.test.ts` — EDIT_TASK | US-F3-01, US-F3-02, US-F3-04 | Unit: Vitest pure function |
| `reducer.test.ts` — DELETE_TASK | US-F4-01 | Unit: Vitest pure function |
| `reducer.test.ts` — SET_FILTER | US-F5-01, US-F5-03 | Unit: Vitest pure function |
| `reducer.test.ts` — LOAD_STATE | US-F1-04, US-F6-01 | Unit: Vitest pure function |
| `storage.test.ts` — load/save | US-F6-01, US-F6-02, US-F6-03 | Unit: Vitest with localStorage mock |
| `TaskInput.test.tsx` | US-F0-01, US-F0-02, US-F0-03, US-F0-05 | RTL component test |
| `TaskList.test.tsx` | US-F1-01, US-F1-02, US-F1-03 | RTL component test |
| `TaskItem.test.tsx` | US-F2-01, US-F2-02, US-F2-03, US-F3-01–F3-05, US-F4-01, US-F4-02 | RTL component test |
| `FilterBar.test.tsx` | US-F5-01, US-F5-02 | RTL component test |
| `App.test.tsx` — integration | US-F1-04, US-F5-03, US-F6-01, US-F6-02 | RTL integration test |
| `a11y.test.tsx` — axe scan | All accessibility NFRs | axe-core automated scan |

---

## 8. Document Reference Map

| This Document References | Referenced In |
|--------------------------|--------------|
| PRD-TaskTracker.md | All documents |
| FRD-TaskTracker.md | TechArch, UserStories, RTM |
| TechArch-TaskTracker.md | RTM |
| UserStories-TaskTracker.md | STORY-MAP, RTM |
| PERSONAS-TaskTracker.md | JTBD, JOURNEYS, UserStories, STORY-MAP |
| JTBD-TaskTracker.md | JOURNEYS, STORY-MAP, RTM |
| JOURNEYS-TaskTracker.md | STORY-MAP, UX-Mockup |
| STORY-MAP-TaskTracker.md | RTM |
| UX-Mockup-TaskTracker.md | (terminal document) |

---

## 9. Approval & Sign-Off

| Role | Name | Status | Date |
|------|------|--------|------|
| Product Owner | — | Pending | — |
| Tech Lead | — | Pending | — |
| QA Lead | — | Pending | — |
| Stakeholder | — | Pending | — |

---

## 10. RTM Quality Gate Checklist

- [x] All 7 PRD features (F0–F6) have FRD specifications (FR-F0 through FR-F6)
- [x] All 7 PRD features have at least one User Story
- [x] All 26 User Stories reference a PRD feature
- [x] All 26 User Stories are in the Story Map (mapped to epics)
- [x] All 10 JTBD jobs are referenced in at least one Journey
- [x] All 3 personas have at least one Journey (PER-01: 2, PER-02: 2, PER-03: 2)
- [x] All FRD sections map to a TechArch component or implementation detail
- [x] All NFRs have a TechArch decision and test method
- [x] All 7 Epics map back to PRD features
- [x] Test suite coverage maps to all 26 user stories
- [x] Approval section present

---

*Document generated by Pivota Spec RTM Generator | TaskTracker v1.0*
