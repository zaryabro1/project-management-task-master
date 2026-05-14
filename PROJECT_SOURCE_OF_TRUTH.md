# Project source of truth

**Purpose:** Canonical product brief for this repository. Task Master and contributors should treat this document as the single source of truth for scope and requirements unless explicitly superseded by an updated version here.

**Product:** A web application for **project management**—teams organize work in projects, break work into tasks, assign ownership, track status, and log time.

---

## Vision

Deliver a multi-user project management tool where authenticated users create projects, collaborate with other users on those projects, manage tasks with clear ownership, and record effort against assigned work.

---

## Requirements

### Authentication

- Users must **sign up / sign in** (authentication is required to use the app).
- Sessions or tokens (exact mechanism TBD by implementation) must protect all non-public endpoints and UI.

### Projects

- An authenticated user can **create one or more projects**.
- A project owner or privileged member can **invite or add other users** to a project so they become project participants.

### Tasks (within a project)

- Inside each project, users can **create tasks**.
- Tasks can be **assigned to other users** who are members of that project (or eligible participants—same project scope).

### Task lifecycle and time

- The **assignee** (assigned user) can **update the status** of a task they are assigned to (e.g. open, in progress, done—exact states TBD).
- The **assignee** can **log time spent** on that task (duration or start/end—exact model TBD).

### Tech stack

- **Frontend:** Next.js
- **Backend:** Express on Node.js (JavaScript)
- **Database / ORM:** Mongoose (MongoDB)

---

## Out of scope (unless added here later)

- Billing, invoicing, or client portals
- Full portfolio / program management across many orgs
- Mobile-native apps (unless explicitly added)

---

## Open decisions (to refine during design)

- Identity provider (email/password, OAuth, etc.)
- Permissions model (roles per project: admin, member, viewer)
- Task fields (title, description, due date, priority, comments)
- Time entry granularity and editing rules
- Deployment and hosting

---

## Document control

- **Location:** `PROJECT_SOURCE_OF_TRUTH.md` (repository root)
- **Task Master PRD path:** `.taskmaster/docs/prd.txt` is a symlink to this file so `task-master parse-prd` and MCP flows use the same brief.
- **Changes:** Update this file when scope changes; reference the commit or date in PR descriptions when material requirements shift.
