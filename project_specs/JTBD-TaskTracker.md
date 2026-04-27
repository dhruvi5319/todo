# Jobs-To-Be-Done (JTBD) Document
## Task Tracker App
**Project:** TaskTracker  
**Version:** 1.0  
**Date:** 2026-04-27  
**Sources:** PERSONAS-TaskTracker.md, PRD-TaskTracker.md, PROJECT.md

---

## 1. Introduction

This document defines the outcome-driven job statements for each TaskTracker persona. Using the Jobs-To-Be-Done framework, we capture what each persona is trying to accomplish — independent of the solution — and define the hiring criteria (what makes them "hire" TaskTracker) and success measures for each job.

**JTBD Statement Format:**  
*When [situation], I want to [motivation/job], so I can [expected outcome].*

---

## 2. Jobs — PER-01: Alex Chen (Focused Developer)

### JOB-PER01-01: Capture Tasks Without Breaking Flow

**Job Statement:**  
When I'm in the middle of coding and a new task or subtask surfaces in my mind, I want to capture it instantly without switching mental context, so I can stay focused on my current work while ensuring the new item isn't forgotten.

**Situation:** Actively coding; a new thought, bug, or to-do surfaces mid-session  
**Motivation:** Zero-friction capture that doesn't interrupt flow state  
**Expected Outcome:** The new task is safely recorded and retrievable; cognitive load is offloaded  

**Hiring Criteria (why Alex hires TaskTracker for this job):**
- Task creation requires ≤ 2 keystrokes to reach the input field
- Form submits on Enter key (no mouse required)
- Input is immediately cleared and ready for the next task
- The tab stays in the background without demanding attention

**Success Measures:**
- Task successfully created within 5 seconds of thought arising
- Zero tasks lost due to browser refresh or tab closure
- No context switch required to open or use the tool

**PRD Features:** F0 (Task Creation), F6 (Data Persistence)

---

### JOB-PER01-02: Review Daily Progress at a Glance

**Job Statement:**  
When I want to assess what I've accomplished and what remains, I want to see a clear, filtered view of active vs. completed tasks, so I can feel confident about my progress and prioritize what to tackle next.

**Situation:** Mid-day check-in or end-of-day review  
**Motivation:** Quick status scan without reading through every task  
**Expected Outcome:** Clear visibility into done vs. not-done; actionable focus on remaining work  

**Hiring Criteria:**
- Filter to "Active" view shows only incomplete tasks in one click
- Completed tasks are visually distinct (strikethrough, muted) but not hidden in "All" view
- Task count visible per filter without counting manually

**Success Measures:**
- Active task count is accurate and reflects real state in < 100ms
- Filter switch requires exactly 1 interaction
- No completed tasks appear in "Active" filter view

**PRD Features:** F1 (Task List View), F2 (Completion Toggle), F5 (Status Filtering)

---

### JOB-PER01-03: Close Out Completed Work

**Job Statement:**  
When I finish a coding task or subtask, I want to mark it as complete with minimal friction, so I can experience a sense of progress and keep my list focused on remaining work.

**Situation:** Just finished a piece of work  
**Motivation:** Immediate, satisfying acknowledgment of completion  
**Expected Outcome:** Task is visually marked done; list reflects true current state  

**Hiring Criteria:**
- Completion toggle is reachable via keyboard (Tab + Space)
- Visual change is immediate (< 50ms)
- Completed state persists across tab reloads

**Success Measures:**
- Toggle completes in ≤ 1 interaction
- Completed state visible without scrolling or navigating
- State persists after browser refresh

**PRD Features:** F2 (Completion Toggle), F6 (Data Persistence)

---

## 3. Jobs — PER-02: Maria Santos (Self-Employed Professional)

### JOB-PER02-01: Capture Client Requests Without Losing Details

**Job Statement:**  
When a client emails or calls with a new request, I want to capture the task with enough context (title + description) quickly, so I can reference it accurately later without relying on memory or searching my inbox.

**Situation:** New client request arrives via email, call, or message  
**Motivation:** Reliable capture of task scope details to prevent miscommunication  
**Expected Outcome:** Task exists with title and description; retrievable when needed  

**Hiring Criteria:**
- Description field available on task creation (not just title)
- No login or account setup required to start capturing
- App loads in < 2 seconds
- Data persists without requiring manual save

**Success Measures:**
- Task with title + description created in under 30 seconds
- Task retrievable after browser restart
- Description field supports at least 500 characters

**PRD Features:** F0 (Task Creation), F6 (Data Persistence)

---

### JOB-PER02-02: Update Task Scope as Work Evolves

**Job Statement:**  
When client requirements change mid-project, I want to edit an existing task's title and description in place, so I always have an accurate, up-to-date record of what I need to deliver.

**Situation:** Client revises scope or adds detail after initial task capture  
**Motivation:** Keep tasks accurate without deleting and recreating them  
**Expected Outcome:** Task reflects current scope; history of changes is not needed for v1  

**Hiring Criteria:**
- Edit mode is accessible from the task list without navigation
- Edit form pre-populates with existing content
- Save commits changes immediately to localStorage
- Cancel discards changes without data loss

**Success Measures:**
- Edit initiated in ≤ 2 interactions
- Updated title and description visible immediately after save
- Original content preserved if user cancels

**PRD Features:** F3 (Task Editing), F6 (Data Persistence)

---

### JOB-PER02-03: Conduct an End-of-Day Work Review

**Job Statement:**  
When I finish my workday, I want to quickly review all my tasks — completed and pending — so I can assess what was accomplished, decide what carries over, and prepare for the next day.

**Situation:** End of workday; winding down  
**Motivation:** Structured closure; confidence that nothing was missed  
**Expected Outcome:** Clear overview of day's output; action items identified for tomorrow  

**Hiring Criteria:**
- "All" filter shows every task with completion status visible at a glance
- Completed tasks visually distinguished from active ones
- Task list loads instantly without wait time

**Success Measures:**
- All tasks visible in single scrollable list under "All" filter
- Completion status unambiguous for every task
- Review complete in < 2 minutes for up to 20 tasks

**PRD Features:** F1 (Task List View), F5 (Status Filtering)

---

### JOB-PER02-04: Remove Stale or Irrelevant Tasks

**Job Statement:**  
When a project is cancelled, a task becomes irrelevant, or a client request is withdrawn, I want to permanently remove the task from my list, so my task list stays clean and only reflects current, real work.

**Situation:** Task is no longer applicable  
**Motivation:** Reduce noise; keep the task list a trusted, minimal source of truth  
**Expected Outcome:** Task is gone; list reflects only active, relevant items  

**Hiring Criteria:**
- Delete action is reachable from the task list
- Confirmation prevents accidental deletion
- Deletion is immediate and permanent

**Success Measures:**
- Task deleted in ≤ 2 interactions (click delete + confirm)
- Task absent from list and localStorage after deletion
- No undo required (confirmation dialog is sufficient safeguard)

**PRD Features:** F4 (Task Deletion)

---

## 4. Jobs — PER-03: Jordan Lee (Student)

### JOB-PER03-01: Dump Tasks Quickly as They Occur

**Job Statement:**  
When a new obligation, assignment, or errand comes to mind, I want to add it to my task list instantly without any setup, so I can stop worrying about forgetting it and return to what I was doing.

**Situation:** Random moment when a to-do surfaces — in class, at work, at home  
**Motivation:** Zero-overhead capture; offload cognitive load  
**Expected Outcome:** Task captured in < 10 seconds; forgetting risk eliminated  

**Hiring Criteria:**
- No login, signup, or workspace creation required
- Title field is focused/ready immediately on page load
- Enter key submits the task
- No mandatory description — title alone is sufficient

**Success Measures:**
- New task created in ≤ 3 interactions (click/tab to input → type → Enter)
- Zero onboarding steps required before first task creation
- Task persists after closing and reopening the browser

**PRD Features:** F0 (Task Creation), F6 (Data Persistence)

---

### JOB-PER03-02: Enter Focus Mode During Study or Work Sprints

**Job Statement:**  
When I sit down to study or work, I want to see only my incomplete tasks, so I can focus on what's left without being distracted by already-completed items.

**Situation:** Beginning a focused study or work session  
**Motivation:** Reduce visual noise; create a clean, focused view of remaining work  
**Expected Outcome:** Only active tasks visible; completed tasks hidden from view  

**Hiring Criteria:**
- "Active" filter reduces list to incomplete tasks only
- Filter switch requires 1 click
- Active filter persists if browser is refreshed during the session

**Success Measures:**
- Zero completed tasks visible when "Active" filter is selected
- Filter selection preserved on page reload
- Transition to filtered view takes < 100ms

**PRD Features:** F5 (Status Filtering), F6 (Data Persistence)

---

### JOB-PER03-03: Experience Progress as Tasks Are Completed

**Job Statement:**  
When I finish a task, I want to mark it done and see it visually acknowledged, so I can feel the satisfaction of progress and maintain motivation to continue working.

**Situation:** Just completed a task or assignment  
**Motivation:** Positive reinforcement; visible progress  
**Expected Outcome:** Task marked done; visual change signals accomplishment  

**Hiring Criteria:**
- Completion toggle is prominent and easy to reach (one click)
- Visual change is immediate and satisfying (strikethrough, green check, or similar)
- Completed tasks remain visible in "All" view as evidence of accomplishment

**Success Measures:**
- Toggle activates on single click or Space key press
- Visual feedback appears in ≤ 50ms
- Completed task count increments correctly in filter bar

**PRD Features:** F2 (Completion Toggle), F1 (Task List View)

---

## 5. Job Index

| Job ID | Persona | Job Name | PRD Features |
|--------|---------|----------|-------------|
| JOB-PER01-01 | PER-01 Alex | Capture Tasks Without Breaking Flow | F0, F6 |
| JOB-PER01-02 | PER-01 Alex | Review Daily Progress at a Glance | F1, F2, F5 |
| JOB-PER01-03 | PER-01 Alex | Close Out Completed Work | F2, F6 |
| JOB-PER02-01 | PER-02 Maria | Capture Client Requests Without Losing Details | F0, F6 |
| JOB-PER02-02 | PER-02 Maria | Update Task Scope as Work Evolves | F3, F6 |
| JOB-PER02-03 | PER-02 Maria | Conduct an End-of-Day Work Review | F1, F5 |
| JOB-PER02-04 | PER-02 Maria | Remove Stale or Irrelevant Tasks | F4 |
| JOB-PER03-01 | PER-03 Jordan | Dump Tasks Quickly as They Occur | F0, F6 |
| JOB-PER03-02 | PER-03 Jordan | Enter Focus Mode During Study/Work Sprints | F5, F6 |
| JOB-PER03-03 | PER-03 Jordan | Experience Progress as Tasks Are Completed | F2, F1 |

---

## 6. Feature → Job Coverage

| Feature | Jobs Served |
|---------|------------|
| F0 Task Creation | JOB-PER01-01, JOB-PER02-01, JOB-PER03-01 |
| F1 Task List View | JOB-PER01-02, JOB-PER02-03, JOB-PER03-03 |
| F2 Completion Toggle | JOB-PER01-02, JOB-PER01-03, JOB-PER03-03 |
| F3 Task Editing | JOB-PER02-02 |
| F4 Task Deletion | JOB-PER02-04 |
| F5 Status Filtering | JOB-PER01-02, JOB-PER02-03, JOB-PER03-02 |
| F6 Data Persistence | JOB-PER01-01, JOB-PER01-03, JOB-PER02-01, JOB-PER02-02, JOB-PER03-01, JOB-PER03-02 |

All PRD features (F0–F6) are covered by at least one JTBD job statement. F6 (Data Persistence) underlies the most jobs, confirming its foundational importance.

---

*Document generated by Pivota Spec JTBD Generator | TaskTracker v1.0*
