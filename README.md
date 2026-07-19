# Markline

Studio workflow for interior design/build: structure approvals, revisions, site releases, and change orders so your team always knows what’s current on site and why.

Markline is a decision-and-change-control workspace for small interior studios. It makes approvals, site instructions, and changes auditable and explicit instead of being scattered across WhatsApp, emails, and PDFs. Interior design project tools increasingly focus on clarity of approvals, files, and cost/schedule impact; Markline is built specifically for that slice of the workflow. [web:149][web:165]

---

## Table of contents

- [Overview](#overview)
- [Core concepts](#core-concepts)
- [Architecture](#architecture)
- [System architecture diagram](#system-architecture-diagram)
- [Core workflow diagram](#core-workflow-diagram)
- [Data model diagram](#data-model-diagram)
- [Key features](#key-features)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Development setup](#development-setup)
- [Planned AI helpers](#planned-ai-helpers)

---

## Overview

Markline is not a generic project management tool. Instead, it focuses on one problem:

> Every site instruction must trace back to a specific approved decision, with visible cost and schedule impact and an auditable revision history.

This is common in interior project-management software: the most valuable layer is often the structured decision log and clear approvals, rather than task boards. [web:149][web:165]

---

## Core concepts

Markline’s domain model:

- **Workspace** – a studio account containing projects and members.
- **Project** – a single interior job (e.g., “Patna Apartment – Living & Kitchen”).
- **Location** – a named area within a project (“Master Bedroom”, “Kitchen”).
- **ApprovalPacket** – a decision that needs formal approval (e.g., wardrobe layout).
- **ApprovalRevision** – a version of that packet, with scope, evidence, and impact.
- **ApprovalResponse** – the client or internal decision on a revision.
- **SiteRelease** – a site-facing instruction derived from an approved revision.
- **ChangeOrder** – a structured post-approval change with cost/schedule deltas.
- **FileAsset** – drawings, renders, quotes, site photos attached to decisions.
- **ActivityEvent** – immutable audit events for all key actions.

This maps directly to the workflows interior studios care about: clear approvals, site instructions, changes, and disputes. [web:82][web:88][web:165]

---

## Architecture

High-level architecture:

- **Backend:** Django 5+ monolith, modular apps for accounts, projects, approvals, execution, changes, files, activity, notifications, search, ai.
- **Frontend:** Django templates + HTMX for partial updates (editor, readiness, diffs).
- **Database:** PostgreSQL for multi-tenant, relational data.
- **Storage:** S3-compatible object storage for file uploads.
- **Async:** Django-Q2 / Huey for emails, exports, and (later) AI agent tasks.
- **AI (later):** Scoped agents (Summary, Diff, Impact, Search) with strict JSON schemas and evaluation metrics.

GitHub supports Mermaid for diagrams in Markdown via fenced ` ```mermaid ` code blocks, which is used below for architecture, workflow, and ER diagrams. [web:158][web:162]

---

## System architecture diagram

```mermaid
flowchart TB
    subgraph CLIENT["🖥️ Client Layer"]
        direction LR
        WEB["Web App<br/>(Django Templates + HTMX)"]
        MOBILE["Client Approval Page<br/>(Signed Link, Mobile-first)"]
    end

    subgraph APP["⚙️ Application Layer — Django Monolith"]
        direction TB
        ACCOUNTS["accounts<br/>Users · Workspaces · Roles"]
        PROJECTS["projects<br/>Project · Location · Participants"]
        APPROVALS["approvals<br/>Packets · Revisions · Responses"]
        EXECUTION["execution<br/>SiteReleases"]
        CHANGES["changes<br/>ChangeOrders"]
        FILES["files<br/>FileAssets · FileLinks"]
        ACTIVITY["activity<br/>ActivityEvents (audit log)"]
        SEARCH["search<br/>Cross-object search"]
        AI["ai<br/>Agents · Requests · Evaluations"]
    end

    subgraph ASYNC["🔄 Background Workers"]
        QUEUE["Django-Q2 / Huey"]
        NOTIFY["Email Notifications"]
        EXPORT["CSV / PDF Export"]
        AITASK["AI Agent Tasks<br/>(planned)"]
    end

    subgraph DATA["🗄️ Data Layer"]
        DB[("PostgreSQL")]
        S3[("Object Storage (S3/MinIO)")]
    end

    WEB --> APP
    MOBILE --> APPROVALS

    ACCOUNTS --> DB
    PROJECTS --> DB
    APPROVALS --> DB
    EXECUTION --> DB
    CHANGES --> DB
    FILES --> DB
    FILES --> S3
    ACTIVITY --> DB
    SEARCH --> DB
    AI --> DB

    APPROVALS --> QUEUE
    EXECUTION --> QUEUE
    CHANGES --> QUEUE
    QUEUE --> NOTIFY
    QUEUE --> EXPORT
    QUEUE --> AITASK
    AITASK --> AI

    classDef client fill:#F6F3EE,stroke:#24211D,stroke-width:1.5px,color:#24211D
    classDef app fill:#2C6A6A,stroke:#183838,stroke-width:1.5px,color:#FFFFFF
    classDef async fill:#A78446,stroke:#5E4A28,stroke-width:1.5px,color:#2A2110
    classDef data fill:#7C4258,stroke:#3E212B,stroke-width:1.5px,color:#FFFFFF

    class WEB,MOBILE client
    class ACCOUNTS,PROJECTS,APPROVALS,EXECUTION,CHANGES,FILES,ACTIVITY,SEARCH,AI app
    class QUEUE,NOTIFY,EXPORT,AITASK async
    class DB,S3 data
```

- Beige = client UI.
- Teal = core Django apps.
- Amber = background jobs.
- Wine = persistent storage.

---

## Core workflow diagram

This is the main “decision → approval → site release → change” flow:

```mermaid
flowchart LR
    A["📝 Designer creates<br/>ApprovalPacket + Revision"] --> B["✅ Readiness check<br/>(title, location, evidence, impact, approver)"]
    B --> C{"Ready to send?"}
    C -- "No, incomplete" --> A
    C -- "Yes" --> D["📨 Sent for approval<br/>(internal or client)"]
    D --> E["👤 Client reviews<br/>via secure link"]
    E --> F{"Client decision"}
    F -- "Approve" --> G["🟢 Revision Approved<br/>(immutable record)"]
    F -- "Reject" --> H["🔴 Revision Rejected"]
    F -- "Request revision" --> A
    G --> I["🚀 Release to Site<br/>SiteRelease created"]
    I --> J["👷 Site Lead<br/>acknowledges & executes"]
    J --> K{"Change needed<br/>after approval?"}
    K -- "No" --> L["✔️ Completed"]
    K -- "Yes" --> M["⚠️ ChangeOrder created<br/>cost + schedule delta"]
    M --> N["🟠 Linked SiteReleases<br/>marked Stale"]
    N --> O["📨 Change sent for approval"]
    O --> F

    classDef draft fill:#EFEAE2,stroke:#8B857C,color:#24211D
    classDef decision fill:#F6F3EE,stroke:#24211D,color:#24211D,stroke-width:2px
    classDef approved fill:#6D7563,stroke:#3A3F32,color:#FFFFFF
    classDef rejected fill:#7C4258,stroke:#3E212B,color:#FFFFFF
    classDef release fill:#2C6A6A,stroke:#183838,color:#FFFFFF
    classDef change fill:#9A5B3E,stroke:#502F20,color:#FFFFFF
    classDef stale fill:#A78446,stroke:#5E4A28,color:#2A2110

    class A,D draft
    class B,C,F,K decision
    class G,L approved
    class H rejected
    class I,J release
    class M,O change
    class N stale
```

This matches best practices for approval workflows: explicit states, clear responsibilities, and a visible audit trail.[17][16]

---

## Data model diagram

```mermaid
erDiagram
    WORKSPACE ||--o{ PROJECT : contains
    PROJECT ||--o{ LOCATION : has
    PROJECT ||--o{ APPROVAL_PACKET : has
    APPROVAL_PACKET ||--o{ APPROVAL_REVISION : has_versions
    APPROVAL_REVISION ||--o{ APPROVAL_RESPONSE : receives
    APPROVAL_REVISION ||--o| SITE_RELEASE : releases_to
    APPROVAL_REVISION ||--o{ CHANGE_ORDER : source_of_change
    CHANGE_ORDER ||--o{ SITE_RELEASE : marks_stale
    APPROVAL_REVISION ||--o{ FILE_ASSET : has_evidence
    PROJECT ||--o{ ACTIVITY_EVENT : logs_events
```

This ER-style Mermaid diagram shows how objects relate and makes it easier for others to understand the schema quickly.[6][2]

---

## Key features

### Workspace & projects

- Multi-tenant **Workspaces** with role-based membership.
- **Projects** scoped by workspace, each with **Locations** (rooms/areas).

### Approval editor

- Structured **ApprovalPacket** editor:
  - Project & location context.
  - Decision summary (title, summary, type, scope).
  - Revision metadata and notes.
  - Evidence upload and file list (drawings, renders, quotes).
  - Cost and schedule impact fields.
  - Roles & routing (requester, reviewers, approver, due date).
  - Conditions checklist.
  - Readiness panel (completeness checks).

### Client approvals

- Signed approval links (no login for clients).
- Client-facing approval page:
  - Summary and visual preview.
  - Cost/schedule impact explanation.
  - Optional “compare with previous revision”.
- Actions: Approve, Reject, Request revision with notes.

### Site releases

- Create **SiteRelease** from approved revisions.
- Site release list and detail views for site leads.
- Statuses: ready, released, stale, blocked, completed.
- Site lead acknowledges instructions.

### Change orders

- **ChangeOrder** objects for post-approval changes.
- Links to previous revisions and (optionally) new revision.
- Cost and schedule delta fields.
- Automatically mark affected SiteReleases stale/blocked.

### Audit & search

- **ActivityEvent** log for all significant actions.
- Project activity timeline.
- Search across projects, packets, revisions, releases, changes.

These features align with what good interior project tools emphasize: clear approvals, change tracking, and evidence.[10][7]

---

## Tech stack

| Layer      | Choice              | Reason |
|-----------|---------------------|--------|
| Backend   | Django 5+           | Mature, fast to ship, great ORM |
| Frontend  | Django templates + HTMX | Server-driven UI, simple partial updates |
| Database  | PostgreSQL          | Strong relational model for revisions/audits |
| Async     | Django-Q2 / Huey    | Lightweight job runner, no heavy infra needed |
| Storage   | S3-compatible       | Durable file storage with signed URLs |
| Styling   | Tailwind CSS (planned) | Utility-first, fits design system tokens |

GitHub recommends including a clear tech stack section and diagrams to make repos easier to understand.[20][21]

---

## Project structure

```text
markline/
  config/
    settings.py
    urls.py
    wsgi.py
    asgi.py
  apps/
    accounts/        # users, workspaces, memberships
    projects/        # projects, locations, participants
    approvals/       # packets, revisions, responses
    execution/       # site releases
    changes/         # change orders
    files/           # file assets and links
    activity/        # activity events (audit log)
    notifications/   # email templates, notification logs
    search/          # cross-object search
    ai/              # AI requests, responses, evaluations
  templates/
  static/
  docs/
    PRD.md
    Architecture.md
    Tasks.md
    DesignSystem.md
    LandingIA.md
    AppIA.md
    ScreenInventoryAndFlows.md
    ApprovalEditor_Components.md
    ApprovalEditor_WireframeSpec.md
    FigmaLayers_ApprovalEditor.md
    AutoLayout_DecisionSummary.md
    AutoLayout_ReadinessPanel.md
    AI_evaluate.md
    Agents.md
  README.md
  manage.py
```

This layout follows common GitHub best practices: README, docs, clear app boundaries, and diagrams.[22][20]

---

## Development setup

1. **Clone and install**

   ```bash
   git clone https://github.com/your-username/markline.git
   cd markline
   python -m venv venv
   source venv/bin/activate  # or venv\Scripts\activate on Windows
   pip install -r requirements.txt
   ```

2. **Configure environment**

   - Create `.env` with:
     - `SECRET_KEY`
     - `DATABASE_URL` (PostgreSQL)
     - `S3_*` variables (if using S3)
     - `EMAIL_*` variables (for notifications)

3. **Run migrations and server**

   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   python manage.py runserver
   ```

4. **Open in browser**

   - App: `http://localhost:8000/app/home/`
   - Landing: `http://localhost:8000/`

---

## Planned AI helpers

Markline includes specs for future AI helpers (see `docs/AI_evaluate.md` and `docs/Agents.md`):

- **SummaryAgent** – drafts revision summaries from structured fields + evidence.
- **DiffAgent** – highlights differences between revisions.
- **ImpactAgent** – extracts cost/schedule impacts from quotes/notes.
- **SearchAgent** – answers scoped questions like “latest approved wardrobe finish”.

Each agent:

- Has a defined data scope (models/fields).
- Uses strict JSON schemas.
- Logs evaluations (accuracy, grounding, completeness, uncertainty).

This matches best practices for AI in complex systems: scoped, auditable, and never fully autonomous.[17][18][19]

---

## Status

Markline is currently an MVP-level blueprint and implementation-in-progress:

- Domain, IA, design system, and PRDs are defined.
- Architecture and build plan are documented.
- Models, views, and editors can be implemented directly against these docs.

