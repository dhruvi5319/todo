# Personas Document
## Task Tracker App
**Project:** TaskTracker  
**Version:** 1.0  
**Date:** 2026-04-27  
**Source:** PRD-TaskTracker.md §2.2, PROJECT.md

---

## Overview

TaskTracker v1 targets individual users who need a lightweight, frictionless task management system. Based on PRD analysis, three distinct personas have been identified, each representing a meaningful segment of the target audience with distinct motivations, frustrations, and feature priorities.

---

## PER-01: The Focused Developer

**Name:** Alex Chen  
**Role:** Software Developer (Individual Contributor)  
**Age:** 28  
**Context:** Works at a mid-size tech company; manages daily dev tasks, bug fixes, and small feature work alongside standup commitments

### Background
Alex spends most of the day in a code editor and browser. Task tracking has always been an afterthought — tickets live in Jira (too heavyweight for personal subtasks), quick notes land in Slack DMs to self, and mental lists evaporate between context switches. Alex wants a browser tab that acts like a scratchpad but with real status tracking.

### Goals
- Capture micro-tasks quickly during coding sessions without breaking flow
- Know at a glance what's done and what's left for the day
- Mark tasks complete with minimal friction as work gets done

### Frustrations
- Jira and Notion are overkill for personal daily tasks
- Slack message reminders get buried and forgotten
- Mental task lists break down under cognitive load

### Technical Comfort
High — comfortable with web apps, keyboard shortcuts, and browser developer tools

### Typical Usage Pattern
Opens TaskTracker in a pinned browser tab. Adds 3–8 tasks at the start of the day. Toggles tasks complete throughout the day. Filters to "Active" view to see remaining work. Clears completed tasks periodically.

### Feature-Priority Mapping
| Feature | Relevance |
|---------|----------|
| F0 Task Creation | ★★★★★ — Core daily habit |
| F1 Task List View | ★★★★★ — Persistent reference |
| F2 Completion Toggle | ★★★★★ — Primary workflow action |
| F3 Task Editing | ★★★☆☆ — Occasional refinement |
| F4 Task Deletion | ★★★☆☆ — Periodic cleanup |
| F5 Status Filtering | ★★★★☆ — "Active" view daily |
| F6 Data Persistence | ★★★★★ — Must survive tab reload |

---

## PER-02: The Self-Employed Professional

**Name:** Maria Santos  
**Role:** Freelance Designer / Consultant  
**Age:** 35  
**Context:** Manages multiple client projects simultaneously; uses a laptop and alternates between browsers and devices throughout the day

### Background
Maria juggles client deliverables, invoices, follow-up emails, and creative work. She's tried Trello and Notion but finds them too complex for quick task capture. She wants something that loads instantly, doesn't require login, and just works. Her task list is a mix of billable work items and personal reminders.

### Goals
- Have one reliable place to capture all outstanding action items
- Distinguish between what's done and what still needs attention
- Edit tasks as scope or wording changes with clients

### Frustrations
- Login walls and account setup friction in every productivity app
- Tools that require a "workspace" or "project" before creating a single task
- Losing tasks when a browser tab crashes or gets closed accidentally

### Technical Comfort
Medium — comfortable with web apps but prefers interfaces that don't require explanation

### Typical Usage Pattern
Opens TaskTracker at the start and end of each workday. Creates tasks as client requests come in. Edits task titles to reflect updated scope. Marks tasks complete as deliverables are sent. Reviews "All" view at end of day to assess progress.

### Feature-Priority Mapping
| Feature | Relevance |
|---------|----------|
| F0 Task Creation | ★★★★★ — Capture incoming requests fast |
| F1 Task List View | ★★★★★ — Daily review anchor |
| F2 Completion Toggle | ★★★★★ — Closing out deliverables |
| F3 Task Editing | ★★★★★ — Scope changes are frequent |
| F4 Task Deletion | ★★★★☆ — Remove stale items |
| F5 Status Filtering | ★★★★☆ — End-of-day review |
| F6 Data Persistence | ★★★★★ — Must not lose tasks |

---

## PER-03: The Student

**Name:** Jordan Lee  
**Role:** University Student (Final Year)  
**Age:** 22  
**Context:** Balances coursework, part-time job, and personal projects; primarily uses a laptop on campus and at home

### Background
Jordan has tried multiple productivity apps but always abandons them when they become more work to maintain than the tasks themselves. Wants something that requires zero onboarding: open it, type a task, done. Uses it for assignment deadlines, study sessions, and personal errands. Doesn't need categories or due dates — just a live list that's always there.

### Goals
- Quick capture of tasks without any app setup or account creation
- Simple visual feedback on what's been completed
- Filter to see only what's left to do when focusing on study sessions

### Frustrations
- Apps that require signup before creating the first task
- Overloaded UIs with features that aren't needed
- Tasks disappearing on browser refresh (apps without persistence)

### Technical Comfort
Medium-high — daily browser user, comfortable with SPAs, but prefers intuitive interfaces

### Typical Usage Pattern
Opens TaskTracker sporadically throughout the day. Dumps tasks as they occur to them. Filters to "Active" during study/work sprints. Marks tasks complete as a satisfying ritual. Deletes old tasks weekly.

### Feature-Priority Mapping
| Feature | Relevance |
|---------|----------|
| F0 Task Creation | ★★★★★ — Frictionless capture |
| F1 Task List View | ★★★★★ — Quick scan |
| F2 Completion Toggle | ★★★★★ — Satisfying progress ritual |
| F3 Task Editing | ★★☆☆☆ — Rare |
| F4 Task Deletion | ★★★☆☆ — Periodic cleanup |
| F5 Status Filtering | ★★★★☆ — Focus mode |
| F6 Data Persistence | ★★★★★ — Non-negotiable |

---

## Feature–Persona Matrix

| Feature | PER-01 Alex | PER-02 Maria | PER-03 Jordan |
|---------|:-----------:|:------------:|:-------------:|
| F0 Task Creation | ★★★★★ | ★★★★★ | ★★★★★ |
| F1 Task List View | ★★★★★ | ★★★★★ | ★★★★★ |
| F2 Completion Toggle | ★★★★★ | ★★★★★ | ★★★★★ |
| F3 Task Editing | ★★★☆☆ | ★★★★★ | ★★☆☆☆ |
| F4 Task Deletion | ★★★☆☆ | ★★★★☆ | ★★★☆☆ |
| F5 Status Filtering | ★★★★☆ | ★★★★☆ | ★★★★☆ |
| F6 Data Persistence | ★★★★★ | ★★★★★ | ★★★★★ |

**All three personas rate F0, F1, F2, and F6 as maximum priority**, confirming these as the irreducible MVP core. F3 (Editing) and F5 (Filtering) are high-value for two of three personas and remain P0 in the PRD.

---

## Persona Summary

| ID | Name | Role | Primary Need | Key Differentiator |
|----|------|------|-------------|-------------------|
| PER-01 | Alex Chen | Software Developer | Fast daily task capture during coding | Keyboard-driven, tab-pinned workflow |
| PER-02 | Maria Santos | Freelance Designer | Reliable task management across client work | Edit-heavy, data durability focus |
| PER-03 | Jordan Lee | University Student | Zero-friction capture and focus filtering | Simplicity-first, sporadic usage |

---

*Document generated by Pivota Spec Personas Generator | TaskTracker v1.0*
