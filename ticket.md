# Project Status Tracker

**Priority:** P1
**Type:** Feature
**Assignee:** Manan Bhargava
**Created:** 2026-04-07

---

## Summary

Build a simple, production-grade project status tracking dashboard. Users can create projects, update their status, add timeline notes, and filter/sort the dashboard. No auth required for v1.

---

## User Stories

- **US-1:** As a user, I can see a dashboard of all projects with status, priority, owner, and due date.
- **US-2:** As a user, I can create a new project with name, description, status, priority, owner, and due date.
- **US-3:** As a user, I can edit a project's details.
- **US-4:** As a user, I can update a project's status (Planning → In Progress → Review → Done / Blocked).
- **US-5:** As a user, I can add status update notes to a project's timeline.
- **US-6:** As a user, I can filter projects by status and priority.
- **US-7:** As a user, I can sort projects by name, due date, priority, or status.
- **US-8:** As a user, I can delete a project.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS |
| Backend | Node.js, Express, TypeScript |
| ORM | Prisma |
| Database | SQLite |
| Testing | Vitest |

---

## Data Model

- **projects** — id, name, description, status, priority, owner, due_date, progress, created_at, updated_at
- **status_updates** — id, project_id (FK projects), content, created_at

---

## Acceptance Criteria

1. Dashboard displays all projects as cards with status indicators.
2. CRUD operations work end-to-end.
3. Status updates appear in project detail view as a timeline.
4. Filters and sorting work correctly.
5. App runs with a single `npm run dev` command.
