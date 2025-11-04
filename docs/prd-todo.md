# Product Requirements Document (PRD) - Todo App Upgrade: Due Dates, Priorities, and Filters

## 1. Overview

We are upgrading the existing minimal TODO application (currently supporting only a title and completed status) to improve task organization and urgency signaling. The enhancement introduces optional due dates, simple priority levels, and quick filters so users can focus on what’s due today or what’s overdue. This is intentionally lightweight—no backend changes or advanced features—so it remains teachable and fast to implement while laying groundwork for future improvements.

---

## 2. MVP Scope

In scope for the initial release (MVP):
- Data Model
  - `title`: required (non-empty string)
  - `priority`: enum `"P1" | "P2" | "P3"`, default `"P3"`
  - `dueDate`: optional ISO date string `YYYY-MM-DD`; invalid/parsable errors → treat as absent
  - `completed`: existing boolean retained
- Task Creation & Editing
  - User can create a task with title (required), optional due date, selectable priority (defaults to P3)
  - User can edit title, priority, and due date
- Filtering Views
  - All: shows every task (completed + incomplete)
  - Today: shows only incomplete tasks with `dueDate` matching current local date
  - Overdue: shows only incomplete tasks where `dueDate` < today
- Persistence
  - Uses local (browser) storage only; no server or external integration
- Validation & Behavior
  - Empty title rejected
  - Invalid date input ignored (task stored without a due date)
  - Priority defaults correctly when not chosen
- Non-functional
  - Keep UI simple; no advanced accessibility beyond basic HTML semantics
  - Performance suitable for small personal task lists

---

## 3. Post-MVP Scope

Planned enhancements after MVP (not in initial release):
- Visual overdue highlighting (e.g., red text/background accent for overdue tasks)
- Color-coded priority badges:
  - P1: red
  - P2: orange
  - P3: gray
- Sorting rules applied to list views:
  1. Overdue tasks first
  2. Then by priority (P1 → P2 → P3)
  3. Then by due date ascending
  4. Tasks without a due date last

---

## 4. Out of Scope

Explicitly excluded from both MVP and Post-MVP:
- Notifications / reminders
- Recurring tasks
- Multi-user / accounts
- Keyboard navigation enhancements / advanced accessibility features
- External or server-side storage (remain local-only)
- Any additional views beyond All / Today / Overdue
