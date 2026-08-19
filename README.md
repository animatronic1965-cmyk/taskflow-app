# TaskFlow - Smart Task Manager

A responsive task management application built with React, Tailwind CSS, and LocalStorage for state persistence, developed with AI assistance.

## Features
- Task creation with priority tags (Low, Medium, High)
- Status tracking (All, Pending, Completed)
- LocalStorage persistence
- Clean, responsive UI with Tailwind CSS

---

## 1. Prompts Used During Development
1. **Scaffolding:** *"Create a modular React functional component for a Task Management app with status filtering (All, Pending, Completed), priority tagging, and localStorage persistence using clean Tailwind CSS styling."*
2. **Edge Cases:** *"How should I implement safe lazy state initialization for localStorage in React so JSON parsing errors do not crash the initial mount?"*
3. **State Management:** *"Refactor the state mutation functions (toggleStatus, deleteTask) to follow immutable state patterns and functional state updates."*

---

## 2. AI Assistance Reflection
- **Boilerplate & Speed:** AI quickly scaffolded the baseline layout, Tailwind utility classes, and Lucide icon mappings.
- **Component Architecture:** Suggested the filtering logic and status toggling workflows.
- **Edge Case Identification:** Assisted in handling form submission resets and safe JSON parsing from `localStorage`.

---

## 3. Manual Improvements & Refactoring
1. **Lazy Initialization:** Refactored direct `localStorage.getItem` execution into a lazy initialization function inside `useState(() => ...)` to avoid re-reading storage on every re-render.
2. **Functional Updates:** Replaced direct state array mutations with pure functional state updates (`setTasks(prev => ...)`) to prevent stale closures.
3. **Safe ID Generation:** Replaced `Math.random()` with `crypto.randomUUID()` for unique key safety.