# User Journey Maps
## Task Tracker App
**Project:** TaskTracker  
**Version:** 1.0  
**Date:** 2026-04-27  
**Sources:** PERSONAS-TaskTracker.md, JTBD-TaskTracker.md, PRD-TaskTracker.md, PROJECT.md

---

## Overview

This document maps the end-to-end user journeys for each TaskTracker persona across their primary usage scenarios. Each journey captures the step-by-step flow of touchpoints, user actions, thoughts, emotions, and pain points — providing the foundation for the Story Map and UX design.

**Journey ID Format:** `JRN-{PER}.{NN}` (e.g., JRN-01.01 = Persona 01, Journey 01)

---

## PER-01: Alex Chen (Focused Developer)

---

### JRN-01.01: Daily Task Capture During Coding Session

**Scenario:** Alex is deep in a coding session and realizes there are several subtasks and follow-ups that need to be tracked before the end of the sprint.

**JTBD Reference:** JOB-PER01-01 (Capture Tasks Without Breaking Flow)

**Touchpoints:** Browser (pinned TaskTracker tab), keyboard

---

| Step | Action | Thought | Emotion | Pain Point |
|------|--------|---------|---------|-----------|
| 1. Opens TaskTracker | Switches to pinned browser tab | "This should be fast — I just need to dump this quickly" | Neutral, slightly impatient | If page has to load slowly, breaks the flow mindset |
| 2. Sees task input | Notices title field is focused/ready | "Good — I can just start typing" | Relieved | Frustration if cursor isn't already in the input |
| 3. Types task title | Keyboard entry: "Fix null reference in auth middleware" | "That's the main thing" | Focused | — |
| 4. Presses Enter | Task submitted; input clears | "Done — didn't need to click anything" | Satisfied | Would be annoyed if had to use mouse to submit |
| 5. Sees task at top of list | New task appears immediately | "It's there — I can go back to coding" | Confident | Delay or lack of confirmation would create doubt |
| 6. Adds 2 more tasks | Types and presses Enter twice more | "Getting them all out while I remember" | In flow | Character limit hit mid-title would be jarring |
| 7. Returns to IDE | Switches back to code editor | "These are captured — I can focus now" | Relieved, focused | — |

**Journey Outcome:** 3 tasks captured in < 60 seconds without breaking focus. Alex is confident nothing will be forgotten.

**Key Moments:**
- ✅ Auto-focus on title input (Step 2) is a make-or-break moment for flow
- ✅ Enter-to-submit (Step 4) eliminates mouse requirement
- ⚠️ Slow render after task creation (Step 5) would break trust

---

### JRN-01.02: Mid-Day Progress Review and Filter to Active

**Scenario:** Alex takes a break from coding and wants to see what's left to do for the day. Several tasks have been completed; they want to see only what's outstanding.

**JTBD Reference:** JOB-PER01-02 (Review Daily Progress at a Glance)

**Touchpoints:** Browser (TaskTracker tab), mouse/keyboard

---

| Step | Action | Thought | Emotion | Pain Point |
|------|--------|---------|---------|-----------|
| 1. Opens TaskTracker | Switches to pinned tab | "Let me see where I am" | Curious, anticipatory | — |
| 2. Scans "All" view | Reads through task list | "I can see completed and active mixed together" | Slightly overwhelmed if list is long | Completed tasks cluttering the view |
| 3. Clicks "Active" filter | Selects Active filter tab | "I just want to see what's left" | Goal-oriented | If filter click requires two interactions, minor friction |
| 4. Sees filtered list | Active tasks only displayed | "3 tasks left — I know exactly what's next" | Focused, calm | Empty state must be encouraging, not alarming |
| 5. Reads active tasks | Scans titles | "PR review, deploy script, update docs — manageable" | Confident | Truncated titles that cut off key words |
| 6. Returns to work | Switches back to IDE | "I know my afternoon plan" | Motivated | — |

**Journey Outcome:** Alex has clarity on remaining work in < 30 seconds. Filtering is key to this journey.

**Key Moments:**
- ✅ "Active" filter (Step 3) is the primary UX interaction of this journey
- ✅ Real-time count in filter bar (Step 4) eliminates the need to count manually
- ⚠️ Filter state not persisting = Alex re-selects "Active" on every visit (friction)

---

## PER-02: Maria Santos (Self-Employed Professional)

---

### JRN-02.01: Capturing a Client Request and Updating Scope

**Scenario:** Maria receives an email from a client with a new design request. Mid-week, the client emails again with a scope change. Maria needs to capture and then update the task.

**JTBD Reference:** JOB-PER02-01 (Capture Client Requests), JOB-PER02-02 (Update Task Scope)

**Touchpoints:** Browser (TaskTracker alongside email client), keyboard + mouse

---

| Step | Action | Thought | Emotion | Pain Point |
|------|--------|---------|---------|-----------|
| 1. Receives client email | Reads new design request in email client | "I need to track this — can't just leave it in my inbox" | Slightly anxious | Email will get buried if not captured now |
| 2. Opens TaskTracker | New browser tab or switches to existing | "No login — good, just straight to the app" | Relieved | Login walls would cause drop-off at this moment |
| 3. Types task title | "Design homepage hero section for Acme Co" | "That's the short version" | Focused | — |
| 4. Types description | "Per email 27 Apr: 1920×600 banner, 3 variants (light/dark/vibrant), deliver by Friday" | "I need the email details here for reference" | Organized | Character limit too short would truncate important context |
| 5. Clicks "Add Task" | Task created and displayed | "Done — it's captured with all the details" | Confident | — |
| 6. Mid-week: client changes scope | Reads updated email: "Only 2 variants needed now" | "I need to update that task" | Mildly stressed | If edit is hard to find, task details go stale |
| 7. Finds task in list | Scans task list | "There it is" | — | Long list without search = slow scan (v1 acceptable with < 50 tasks) |
| 8. Clicks "Edit" | Enters edit mode | "Pre-populated — I just change what's different" | Efficient feeling | If edit mode is a new page/modal, context is lost |
| 9. Updates description | Changes "3 variants" to "2 variants" | "Quick update" | — | — |
| 10. Clicks "Save" | Task updated in list | "Now my task reflects reality" | Satisfied | — |

**Journey Outcome:** Client request captured with context, later updated to reflect scope change. Task remains the single source of truth.

**Key Moments:**
- ✅ No-login experience (Step 2) is critical for Maria's workflow
- ✅ Description field (Step 4) is essential for this persona — title alone is insufficient
- ✅ Inline edit mode (Step 8) keeps Maria in context vs. a separate edit page

---

### JRN-02.02: End-of-Day Work Review

**Scenario:** Maria finishes her workday and reviews her task list to assess what was accomplished and plan for tomorrow.

**JTBD Reference:** JOB-PER02-03 (End-of-Day Work Review)

**Touchpoints:** Browser (TaskTracker), mouse

---

| Step | Action | Thought | Emotion | Pain Point |
|------|--------|---------|---------|-----------|
| 1. Opens TaskTracker | End of workday | "Let me see how the day went" | Anticipatory, reflective | — |
| 2. Views "All" filter | Scans full task list | "I can see what's done and what carried over" | Reflective | If completed tasks look the same as active, no sense of progress |
| 3. Reads completed tasks | Sees strikethrough styling | "I delivered 4 things today — good" | Accomplished | Visual distinction critical here |
| 4. Reads active tasks | Notes remaining items | "Two things carry over to tomorrow — manageable" | Organized | — |
| 5. Deletes irrelevant task | Client cancelled one project | Clicks "Delete" → confirms | Decisive | If delete is hidden or requires many steps, stale tasks accumulate |
| 6. Closes browser | Ends workday | "Tomorrow's list is clean and accurate" | Satisfied, calm | — |

**Journey Outcome:** Maria has a clear end-of-day picture and a clean task list for tomorrow. Deletion is a key closing ritual.

---

## PER-03: Jordan Lee (Student)

---

### JRN-03.01: Quick Task Dump Between Classes

**Scenario:** Jordan is between lectures and thinks of several assignments and errands they need to handle. They have 2 minutes before the next class starts.

**JTBD Reference:** JOB-PER03-01 (Dump Tasks Quickly)

**Touchpoints:** Laptop browser, keyboard

---

| Step | Action | Thought | Emotion | Pain Point |
|------|--------|---------|---------|-----------|
| 1. Opens browser, navigates to TaskTracker | Between classes | "Fast — I only have 2 minutes" | Slightly rushed | Slow page load kills the moment |
| 2. Sees empty input, ready | Title field is focused | "Just start typing" | Efficient | If cursor isn't in input, one extra click = friction |
| 3. Types first task | "Stats assignment — due Friday" | "Get it out of my head" | Relieved | — |
| 4. Presses Enter | Task created | "Next one" | In rhythm | — |
| 5. Types second task | "Buy groceries" | "Different type of task — same list is fine" | — | — |
| 6. Presses Enter | Task created | — | — | — |
| 7. Types third task | "Reply to Prof Chen email" | — | — | — |
| 8. Presses Enter | Task created | "3 tasks in under a minute" | Satisfied | — |
| 9. Closes laptop | Leaves for class | "They're saved — I'll deal with them later" | Confident | If persistence fails, tasks lost on close = trust destroyed |

**Journey Outcome:** 3 tasks captured in < 90 seconds. Zero friction. Jordan leaves class knowing nothing was forgotten.

**Key Moments:**
- ✅ Enter-to-submit (Steps 4, 6, 8) enables rapid-fire capture
- ✅ Data persistence (Step 9) is the silent hero — Jordan must trust tasks survive tab close
- ⚠️ If auto-focus fails (Step 2), one extra click breaks the rhythm

---

### JRN-03.02: Focus Mode During Study Sprint

**Scenario:** Jordan sits down for a 2-hour study session. They want to see only what's outstanding so they can pick the next task without being distracted by already-completed items.

**JTBD Reference:** JOB-PER03-02 (Enter Focus Mode)

**Touchpoints:** Browser (TaskTracker), mouse

---

| Step | Action | Thought | Emotion | Pain Point |
|------|--------|---------|---------|-----------|
| 1. Opens TaskTracker | Beginning of study session | "What do I still need to do?" | Focused, purposeful | — |
| 2. Sees "All" view | Views full task list with completed items | "There are completed tasks in here — I want to focus" | Slightly cluttered feeling | Completed tasks mixed in create visual noise |
| 3. Clicks "Active" filter | Switches to Active view | "Now I just see what's left" | Focused | — |
| 4. Reads active tasks | "3 tasks — stats, groceries, email" | "Stats is the priority" | Decisive | — |
| 5. Works on stats assignment | Leaves TaskTracker tab; returns periodically | "I'll check back when I finish each task" | In flow | — |
| 6. Marks stats task complete | Returns to TaskTracker; clicks checkbox | "Done! That felt good" | Accomplished | If toggle is fiddly or misclicks, frustrating |
| 7. Task removed from Active view | Active filter hides completed task | "Active list shrinks — making progress" | Motivated | If completed task stays visible in Active filter, confusing |
| 8. Continues working | Repeats for remaining tasks | "Two more to go" | Energized | — |

**Journey Outcome:** Jordan completes the study session with clear visibility into progress. Filtering + completion toggle work in tandem to create a motivating flow.

**Key Moments:**
- ✅ "Active" filter (Step 3) transforms the tool from a dump to a focus aid
- ✅ Task disappearing from Active view on completion (Step 7) provides satisfying visual feedback
- ✅ Filter persists across reloads (not shown, but critical if Jordan refreshes mid-session)

---

## Journey Summary

| Journey ID | Persona | Scenario | Primary JTBD | Key Features |
|-----------|---------|----------|-------------|-------------|
| JRN-01.01 | PER-01 Alex | Daily task capture during coding | JOB-PER01-01 | F0, F6 |
| JRN-01.02 | PER-01 Alex | Mid-day progress review | JOB-PER01-02 | F1, F5 |
| JRN-02.01 | PER-02 Maria | Capture + update client request | JOB-PER02-01, JOB-PER02-02 | F0, F3, F6 |
| JRN-02.02 | PER-02 Maria | End-of-day work review | JOB-PER02-03 | F1, F2, F4, F5 |
| JRN-03.01 | PER-03 Jordan | Quick task dump between classes | JOB-PER03-01 | F0, F6 |
| JRN-03.02 | PER-03 Jordan | Focus mode during study sprint | JOB-PER03-02, JOB-PER03-03 | F2, F5 |

**All 3 personas have at least 2 journeys. All 7 PRD features (F0–F6) are exercised across the journeys.**

---

## Critical UX Moments (Synthesized)

These are the highest-stakes UX moments across all journeys — where a failure creates immediate trust damage:

1. **Auto-focus on title input** (JRN-01.01, JRN-03.01) — required for keyboard-driven, no-mouse capture
2. **Enter-to-submit** (JRN-01.01, JRN-03.01) — eliminates mouse dependency for power users
3. **Data persistence across reload** (JRN-01.01, JRN-03.01) — trust-critical; losing tasks = immediate abandonment
4. **Inline edit mode** (JRN-02.01) — modal/page navigation for editing breaks context
5. **Active filter removing completed tasks in real time** (JRN-03.02) — core motivational mechanic
6. **No login required** (JRN-02.01) — Maria's adoption depends on zero setup friction

---

*Document generated by Pivota Spec Journeys Generator | TaskTracker v1.0*
