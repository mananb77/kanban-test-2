# Build a Full-Stack Project Status Tracker

## Summary

Build a simple, production-grade project status tracking dashboard. Users can create projects, update their status, add timeline notes, and filter/sort the dashboard. The app should have a clean, modern UI with a TypeScript REST API backend and persistent storage. No auth required for v1.

## How It Works

1. **View dashboard** — A user visits the home page and sees all projects displayed as cards with status indicators, priority badges, and due dates
2. **Create a project** — They click "New Project", fill in the name, description, status, priority, owner, and due date, then hit "Create"
3. **Update status** — Click on a project card to open its detail view, then change the status (Planning → In Progress → Review → Done / Blocked)
4. **Add timeline notes** — In the project detail view, add status update notes that appear as a chronological timeline
5. **Filter & sort** — Use the dashboard controls to filter by status and priority, or sort by name, due date, priority, or status
6. **Edit & delete** — Edit any project's details or delete projects no longer needed

No login, no accounts. Just create, track, update, and manage projects.

## Motivation

This project is a test harness for evaluating agent-driven software development workflows. It covers key concerns of a real full-stack TypeScript app — routing, state management, API design, database modeling with an ORM, and UI — while remaining small enough to build in a single sprint.

## Tech Stack

- **Frontend:** React 18 with TypeScript, Vite, and Tailwind CSS
- **Backend:** Node.js with Express and TypeScript
- **ORM:** Prisma
- **Database:** SQLite — no external DB setup required
- **Testing:** Vitest
- **Monorepo:** Single repo with `client/` and `server/` directories

## Requirements

### Backend (`server/`)

1. **GET `/api/projects`** — List all projects
   - Supports query params: `?status=in_progress&priority=high&sort=due_date&order=asc`
   - Returns array of project objects with their latest status update
2. **POST `/api/projects`** — Create a new project
   - Request body: `{ "name": string, "description": string, "status": string, "priority": string, "owner": string, "dueDate": string }`
   - Returns the created project object with a unique `id`
3. **GET `/api/projects/:id`** — Fetch a project by ID
   - Returns the project with all its status updates (timeline)
4. **PUT `/api/projects/:id`** — Update a project's details
   - Request body: partial project fields to update
   - Returns the updated project
5. **DELETE `/api/projects/:id`** — Delete a project
   - Returns `204 No Content`
6. **POST `/api/projects/:id/updates`** — Add a status update note
   - Request body: `{ "content": string }`
   - Returns the created status update
7. **GET `/api/health`** — Health check endpoint
   - Returns `{ "status": "ok" }`

### Database Schema (Prisma)

```prisma
model Project {
  id           String         @id @default(uuid())
  name         String
  description  String?
  status       String         @default("planning")  // planning, in_progress, review, done, blocked
  priority     String         @default("medium")     // low, medium, high, critical
  owner        String?
  dueDate      DateTime?
  progress     Int            @default(0)            // 0-100 percentage
  createdAt    DateTime       @default(now())
  updatedAt    DateTime       @updatedAt
  updates      StatusUpdate[]
}

model StatusUpdate {
  id        String   @id @default(uuid())
  content   String
  projectId String
  project   Project  @relation(fields: [projectId], references: [id], onDelete: Cascade)
  createdAt DateTime @default(now())
}
```

### Frontend (`client/`)

1. **Dashboard page (`/`)** — Project overview
   - Grid of project cards showing name, status badge, priority indicator, owner, due date, and progress bar
   - Filter controls: dropdown for status, dropdown for priority
   - Sort controls: dropdown for sort field (name, due date, priority, status) with asc/desc toggle
   - "New Project" button that opens a creation form/modal
   - Project count indicator
2. **Project detail page (`/project/:id`)** — Single project view
   - Full project information with editable fields
   - Status selector with visual state transitions (Planning → In Progress → Review → Done / Blocked)
   - Timeline of status updates displayed chronologically
   - Form to add new status update notes
   - Edit and Delete buttons
3. **Create/Edit form** — Modal or dedicated page
   - Text inputs for name, description, owner
   - Dropdown selectors for status and priority
   - Date picker for due date
   - Progress slider (0-100%)
   - Validation: name is required, due date must be in the future for new projects

### Non-Functional

- The server should serve the built frontend in production mode (single `npm start`)
- Include a root-level `package.json` with scripts to install, build, and run the full app
- Include basic input validation (non-empty name, valid status/priority values, valid date format)
- TypeScript strict mode enabled for both client and server
- No authentication required
- Responsive UI that works on desktop and mobile

## Acceptance Criteria

- [ ] Running `npm install && npm run build && npm start` from the repo root starts the full app on a single port
- [ ] Dashboard displays all projects as cards with status indicators and priority badges
- [ ] A user can create a new project with all required fields
- [ ] A user can edit a project's details
- [ ] A user can update a project's status through the workflow (Planning → In Progress → Review → Done / Blocked)
- [ ] A user can add status update notes that appear as a timeline in the project detail view
- [ ] Filters by status and priority work correctly on the dashboard
- [ ] Sorting by name, due date, priority, or status works correctly
- [ ] A user can delete a project
- [ ] App runs with a single `npm run dev` command during development
- [ ] The UI is responsive and visually clean with Tailwind CSS

## Out of Scope

- User accounts / authentication
- Real-time WebSocket updates (polling or manual refresh is fine)
- Deployment / CI/CD configuration
- Rate limiting
- File uploads or attachments
- Email notifications
