# Technical Architecture Document
## Task Tracker App
**Project:** TaskTracker  
**Version:** 1.0  
**Date:** 2026-04-27  
**Sources:** PRD-TaskTracker.md, FRD-TaskTracker.md, PROJECT.md

---

## 1. Architectural Approach

### 1.1 Architecture Summary

TaskTracker v1 is a **client-side-only Single Page Application (SPA)**. There is no backend server, no database server, and no authentication infrastructure. All application logic runs in the browser; all data persists in the browser's `localStorage`.

This is an intentional architectural choice aligned with the PRD constraint: *"No authentication required for v1 (local/session-based or single-user assumed)"* and the goal of quick delivery. A server introduces deployment complexity, operational costs, and infrastructure overhead that are unnecessary for a single-user task tracker.

### 1.2 Architecture Pattern

**Pattern:** Component-based SPA with unidirectional data flow  
**State Management:** React `useState` / `useReducer` at the `App` root component (no external state library required for v1)  
**Persistence:** Synchronous `localStorage` reads/writes on every state mutation  
**Build:** Vite for fast development and optimized production builds  

### 1.3 Technology Stack

| Layer | Technology | Version | Rationale |
|-------|-----------|---------|-----------|
| UI Framework | React | 18.x | Component model; wide ecosystem; Vite support |
| Language | TypeScript | 5.x | Type safety for Task interface and state |
| Build Tool | Vite | 5.x | Fast HMR, small bundle output |
| Styling | CSS Modules | — | Scoped styles; no runtime CSS-in-JS overhead |
| Testing (Unit) | Vitest | 1.x | Native Vite integration; Jest-compatible API |
| Testing (Component) | React Testing Library | 14.x | Behavior-driven component tests |
| Accessibility | axe-core | 4.x | Automated WCAG 2.1 AA scanning in CI |
| Deployment | Netlify / Vercel / GitHub Pages | — | Static hosting; zero server infrastructure |
| UUID Generation | `crypto.randomUUID()` | Web API | Browser-native; no external dependency |

### 1.4 Non-Architecture (Explicitly Excluded)

- No backend API server (Node.js, Express, etc.)
- No database (PostgreSQL, SQLite, etc.)
- No authentication layer (JWT, OAuth, sessions)
- No state management library (Redux, Zustand, MobX) — overkill for v1 scope
- No server-side rendering (Next.js, Remix) — static SPA is sufficient
- No real-time features (WebSockets, SSE)

---

## 2. Data Model

### 2.1 Core Types

```typescript
// Task entity — the central data object of the application
interface Task {
  id: string;           // UUID v4 via crypto.randomUUID()
  title: string;        // Required; trimmed; 1–255 chars
  description: string;  // Optional; trimmed; 0–1000 chars; default ""
  completed: boolean;   // false on creation; toggled by user
  createdAt: string;    // ISO 8601 UTC timestamp
  updatedAt: string;    // ISO 8601 UTC timestamp; updated on every mutation
}

// Filter state
type FilterState = "all" | "active" | "completed";

// Application state shape (managed in App component)
interface AppState {
  tasks: Task[];
  activeFilter: FilterState;
}

// Action types for useReducer pattern
type AppAction =
  | { type: "ADD_TASK"; payload: { title: string; description: string } }
  | { type: "TOGGLE_TASK"; payload: { id: string } }
  | { type: "EDIT_TASK"; payload: { id: string; title: string; description: string } }
  | { type: "DELETE_TASK"; payload: { id: string } }
  | { type: "SET_FILTER"; payload: { filter: FilterState } }
  | { type: "LOAD_STATE"; payload: AppState };
```

### 2.2 localStorage Schema

```
Key: "tasktracker_tasks"
Value: JSON.stringify(Task[])
Example: '[{"id":"abc123","title":"Write tests","description":"","completed":false,"createdAt":"2026-04-27T09:00:00.000Z","updatedAt":"2026-04-27T09:00:00.000Z"}]'

Key: "tasktracker_filter"
Value: "all" | "active" | "completed"
Example: "active"
```

### 2.3 Derived Data (Computed, Not Stored)

These values are computed from the tasks array at render time:
- `activeTasks` = `tasks.filter(t => !t.completed)`
- `completedTasks` = `tasks.filter(t => t.completed)`
- `filteredTasks` = derived from `tasks` + `activeFilter`
- `activeCount` = `activeTasks.length`
- `completedCount` = `completedTasks.length`
- `totalCount` = `tasks.length`

---

## 3. Component Architecture

### 3.1 Component Tree

```
App (root)
├── TaskInput
│   ├── <input> title field
│   ├── <textarea> description field
│   └── <button> "Add Task"
├── FilterBar
│   ├── FilterButton (All)
│   ├── FilterButton (Active)
│   └── FilterButton (Completed)
└── TaskList
    ├── EmptyState (rendered when filteredTasks.length === 0)
    └── TaskItem (×N, one per filtered task)
        ├── <input type="checkbox"> completion toggle
        ├── TaskTitle (read or edit mode)
        ├── TaskDescription (read or edit mode)
        ├── <button> Edit / Save / Cancel
        └── <button> Delete
```

### 3.2 Component Specifications

#### `App` (Root)

- **State:** `tasks: Task[]`, `activeFilter: FilterState`  
- **Responsibilities:** Initialize state from localStorage on mount; provide dispatch/handlers to child components; sync state to localStorage after every dispatch  
- **Hooks:** `useReducer(appReducer, initialState)`, `useEffect` for localStorage sync on state change  
- **Does NOT:** Render any UI directly — delegates entirely to child components  

#### `TaskInput`

- **Props:** `onAddTask: (title: string, description: string) => void`  
- **Local State:** `title: string`, `description: string`, `titleError: string | null`  
- **Responsibilities:** Controlled form inputs; client-side validation; calls `onAddTask` on valid submit; clears form on success  
- **Does NOT:** Know about tasks array or localStorage  

#### `FilterBar`

- **Props:** `activeFilter: FilterState`, `taskCounts: { all: number, active: number, completed: number }`, `onFilterChange: (filter: FilterState) => void`  
- **Responsibilities:** Render three filter buttons with counts; highlight active filter; call `onFilterChange` on click  
- **Does NOT:** Maintain its own state  

#### `TaskList`

- **Props:** `tasks: Task[]`, `activeFilter: FilterState`, `onToggle`, `onEdit`, `onDelete`  
- **Responsibilities:** Filter tasks based on `activeFilter`; render `TaskItem` list or `EmptyState`  
- **Does NOT:** Manage edit mode state (delegated to TaskItem)  

#### `TaskItem`

- **Props:** `task: Task`, `onToggle: (id: string) => void`, `onEdit: (id: string, title: string, desc: string) => void`, `onDelete: (id: string) => void`  
- **Local State:** `isEditing: boolean`, `editTitle: string`, `editDescription: string`, `editError: string | null`  
- **Responsibilities:** Display task in read or edit mode; manage local edit state; call parent handlers on commit  
- **Keyboard:** Escape → cancel; Enter in title field → save  

### 3.3 State Reducer

```typescript
function appReducer(state: AppState, action: AppAction): AppState {
  switch (action.type) {
    case "ADD_TASK": {
      const newTask: Task = {
        id: crypto.randomUUID(),
        title: action.payload.title.trim(),
        description: action.payload.description.trim(),
        completed: false,
        createdAt: new Date().toISOString(),
        updatedAt: new Date().toISOString(),
      };
      return { ...state, tasks: [newTask, ...state.tasks] };
    }
    case "TOGGLE_TASK":
      return {
        ...state,
        tasks: state.tasks.map(t =>
          t.id === action.payload.id
            ? { ...t, completed: !t.completed, updatedAt: new Date().toISOString() }
            : t
        ),
      };
    case "EDIT_TASK":
      return {
        ...state,
        tasks: state.tasks.map(t =>
          t.id === action.payload.id
            ? { ...t, title: action.payload.title.trim(), description: action.payload.description.trim(), updatedAt: new Date().toISOString() }
            : t
        ),
      };
    case "DELETE_TASK":
      return { ...state, tasks: state.tasks.filter(t => t.id !== action.payload.id) };
    case "SET_FILTER":
      return { ...state, activeFilter: action.payload.filter };
    case "LOAD_STATE":
      return action.payload;
    default:
      return state;
  }
}
```

### 3.4 localStorage Persistence Hook

```typescript
// Custom hook: useLocalStorage
function usePersistence(state: AppState): void {
  useEffect(() => {
    try {
      localStorage.setItem("tasktracker_tasks", JSON.stringify(state.tasks));
      localStorage.setItem("tasktracker_filter", state.activeFilter);
    } catch (err) {
      if (err instanceof DOMException && err.name === "QuotaExceededError") {
        // Surface quota error to UI via separate error state
        console.error("localStorage quota exceeded", err);
      }
    }
  }, [state.tasks, state.activeFilter]);
}
```

---

## 4. File Structure

```
src/
├── main.tsx              # React DOM root render
├── App.tsx               # Root component; state management; localStorage init
├── reducer.ts            # appReducer + action types
├── types.ts              # Task, FilterState, AppState interfaces
├── hooks/
│   └── usePersistence.ts # localStorage sync effect
├── components/
│   ├── TaskInput/
│   │   ├── TaskInput.tsx
│   │   └── TaskInput.module.css
│   ├── FilterBar/
│   │   ├── FilterBar.tsx
│   │   └── FilterBar.module.css
│   ├── TaskList/
│   │   ├── TaskList.tsx
│   │   └── TaskList.module.css
│   ├── TaskItem/
│   │   ├── TaskItem.tsx
│   │   └── TaskItem.module.css
│   └── EmptyState/
│       ├── EmptyState.tsx
│       └── EmptyState.module.css
└── utils/
    └── storage.ts        # localStorage read/write helpers with try/catch
```

---

## 5. Build & Deployment

### 5.1 Development

```bash
npm create vite@latest tasktracker -- --template react-ts
npm install
npm run dev          # Vite dev server with HMR at localhost:5173
```

### 5.2 Production Build

```bash
npm run build        # Outputs to dist/
npm run preview      # Preview production build locally
```

### 5.3 CI Pipeline (Recommended)

```yaml
steps:
  - npm ci
  - npm run typecheck     # tsc --noEmit
  - npm run lint          # ESLint
  - npm run test          # Vitest
  - npm run test:a11y     # axe-core accessibility scan
  - npm run build         # Production build
```

### 5.4 Deployment Target

Static files from `dist/` deployed to Netlify, Vercel, or GitHub Pages. No server configuration required.

---

## 6. Non-Functional Architecture Decisions

| NFR | Architectural Decision |
|-----|----------------------|
| Performance ≤ 100ms | Synchronous state updates; no async rendering; React 18 concurrent features available if needed |
| Accessibility WCAG 2.1 AA | Native HTML elements preferred; ARIA labels on custom controls; axe-core in CI |
| Bundle ≤ 150KB gzipped | No heavyweight dependencies; tree-shaking via Vite; no CSS-in-JS runtime |
| Browser support (Chrome/FF/Safari/Edge 110+) | No cutting-edge APIs; `crypto.randomUUID()` supported in all targets |
| Test coverage ≥ 80% | Reducer tested in isolation (pure function); component tests via RTL |
| Data integrity | All localStorage I/O wrapped in try/catch; rollback on write failure |

---

*Document generated by Pivota Spec TechArch Generator | TaskTracker v1.0*
