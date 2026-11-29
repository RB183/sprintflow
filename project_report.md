# SprintFlow Enterprise - Project Submission Report

**Project Name:** SprintFlow Enterprise  
**Live Frontend Application:** [sprintflow-two.vercel.app](https://sprintflow-two.vercel.app/)  
**Live Backend API Base:** [https://sprintflow-backend-knol.onrender.com](https://sprintflow-backend-knol.onrender.com)  
**Live Backend Health Check:** [https://sprintflow-backend-knol.onrender.com/health](https://sprintflow-backend-knol.onrender.com/health) (`status: healthy`, HTTP 200)  
**GitHub Repository:** [github.com/RB183/sprintflow](https://github.com/RB183/sprintflow)  
**Primary Stack:** React 19, Vite 8, Tailwind CSS v4, Node.js, Express, MongoDB (Mongoose), Socket.io, Firebase Auth

---

## 1. Complete Project Source Code (Frontend & Backend)

### Repository & File Organization
SprintFlow is organized as an enterprise-grade monorepo containing decoupled client and server workspaces:

```
kanban-app/
├── package.json                 # Monorepo workspace configuration & concurrently runner
├── frontend/                    # Single-Page Application (SPA)
│   ├── package.json             # React 19, Vite 8, Tailwind CSS v4, @hello-pangea/dnd
│   ├── vite.config.js           # Vite build & proxy settings
│   ├── index.html               # SPA entrypoint
│   └── src/
│       ├── main.jsx             # React DOM root mounting
│       ├── App.jsx              # Main routing & application shell
│       ├── components/
│       │   ├── auth/            # AuthModal (Google OAuth & Email/Password)
│       │   ├── board/           # HackerKanbanBoard, CardDetailModal
│       │   ├── canvas/          # Live Drawing Collaborative Whiteboard
│       │   ├── chat/            # TeamChat, ChannelList, MessageItem
│       │   ├── common/          # Navbar, Sidebar, Modals, Status Badges
│       │   └── roadmap/         # MilestoneEpics, SprintCapacity, OKR Goals
│       ├── context/             # AppContext (Global State & WebSocket handlers)
│       └── services/            # Axios API client, Socket mesh & Firebase SDK
└── backend/                     # Node.js + Express API & WebSocket Server
    ├── package.json             # Express, Mongoose, Socket.io, JWT, bcryptjs, Helmet
    └── src/
        ├── server.js            # HTTP + Socket.io Server Initialization
        ├── config/              # MongoDB connection & environment variables
        ├── controllers/         # Core business controllers (cards, auth, orgs, chat, canvas)
        ├── middleware/          # JWT auth guard, rate limiters, input sanitizers
        ├── models/              # Mongoose database models
        ├── routes/              # RESTful API router definitions
        ├── scripts/             # seed.js (Automated database population)
        └── sockets/             # Socket.io real-time event rooms & mesh
```

### Accessing the Source Code
- **Via GitHub:** Clone directly via `git clone https://github.com/RB183/sprintflow.git`
- **Via Offline ZIP:** `SprintFlow_Full_Project_Submission.zip` in your project folder.

---

## 2. Database Structure & MongoDB Schemas

SprintFlow uses **MongoDB** (NoSQL document store) through **Mongoose ODM**.

### Entity-Relationship Architecture

```mermaid
erDiagram
    USER ||--o{ ORGANIZATION : "owns / member of"
    ORGANIZATION ||--o{ CARD : "contains"
    ORGANIZATION ||--o{ CHANNEL : "contains"
    ORGANIZATION ||--o{ CANVAS_DOCUMENT : "owns"
    CHANNEL ||--o{ MESSAGE : "contains"
    USER ||--o{ MESSAGE : "sends"
    USER ||--o{ CARD : "assigned to"

    USER {
        ObjectId _id PK
        string name
        string email UK
        string password
        string firebaseUid
        string avatar
        string title
    }

    ORGANIZATION {
        ObjectId _id PK
        string name
        string slug UK
        ObjectId ownerId FK
        array members
    }

    CARD {
        ObjectId _id PK
        string key UK
        string title
        string description
        string status
        string priority
        string type
        ObjectId assigneeId FK
        array comments
        array acceptanceCriteria
    }

    CANVAS_DOCUMENT {
        ObjectId _id PK
        ObjectId orgId FK
        string title
        string snapshotData
    }

    MESSAGE {
        ObjectId _id PK
        string channelId FK
        string senderId FK
        string senderName
        string text
        date createdAt
    }
```

### Core Mongoose Schemas (Located in `backend/src/models/`)

1. **`User.js`**
   - Fields: `name`, `email` (unique index), `password` (bcrypt hashed), `firebaseUid` (sparse index), `authProvider`, `avatar`, `title`, `emailVerifiedAt`.
   - Security: Password field excluded from queries (`select: false`), hashed with salt rounds 10.

2. **`Organization.js`**
   - Fields: `name`, `slug` (unique index), `description`, `color`, `ownerId` (ref: User), `members: [{ userId, role: 'admin'|'member' }]`.
   - Indexes: Indexed on `members.userId` for fast multi-tenant authorization.

3. **`Card.js`**
   - Fields: `title`, `key` (e.g. `CYB-01`), `description`, `orgId`, `status` (`todo`, `in_progress`, `done`), `priority` (`low`, `medium`, `high`, `urgent`), `type` (`task`, `feature`, `story`, `bug`), `order`, `assigneeId`, `dueDate`, `comments[]`, `acceptanceCriteria[]`, `attachments[]`.
   - Sub-documents: Comments track author avatar, name, and timestamp. Acceptance criteria track completion checkboxes.

4. **`CanvasDocument.js`**
   - Fields: `orgId` (ref: Organization), `title`, `snapshotData` (SVG vectors/coordinates), `lastEditedBy`.

5. **`Message.js`**
   - Fields: `channelId` (indexed), `senderId`, `senderName`, `userAvatar`, `role`, `text`, `createdAt`.

### Database Seeding (`backend/src/scripts/seed.js`)
To populate MongoDB with realistic enterprise data:
```bash
npm run seed
```
This automatically generates 4 enterprise engineer users, 3 distinct spaces, pre-populated Kanban boards with subtasks, and real-time chat channels.

---

## 3. GitHub Repository Link

- **Repository:** [https://github.com/RB183/sprintflow](https://github.com/RB183/sprintflow)
- **Primary Branch:** `main`
- **Commit History:** Version controlled with conventional commit history tracking milestones and architecture refinements.

---

## 4. Screenshots of Major Modules & Functionalities

| Module | Core Functionality | Screenshot Description |
| :--- | :--- | :--- |
| **Authentication & Onboarding** | Google OAuth 2.0 via Firebase & Email/Password login | Clean enterprise modal with Google Single Sign-On and email credentials fields. |
| **Hacker Kanban Board** | Agile columns (`To Do`, `In Progress`, `Done`), card drag-and-drop, tags, priority badges, and search | Interactive drag-and-drop board with smooth animations and instant state persistence. |
| **Card Detail & Checklist Modal** | Sub-task checklist with progress bar, acceptance criteria, attachments, and threaded comments | Detailed drawer displaying issue metadata, assignees, checklists, and activity log. |
| **Live Collaborative Whiteboard** | Multi-user vector drawing, architecture presets (Database, Cache, Gateway), color picker | Dual-window side-by-side view demonstrating sub-50ms synchronized stroke rendering. |
| **Team Chat & Channel Roster** | Real-time chat with channel switching (`#general`, `#engineering`), member roster presence | WhatsApp-style sender-aware chat bubbles ("You" on right, peers on left) with live presence dots. |
| **Multi-Tenant Spaces Switcher** | Workspace creation, member invitations, and role management | Top navigation dropdown allowing seamless switching between projects and organizations. |

---

## 5. Complete Project Setup and Execution Instructions

### Prerequisites
- **Node.js:** `v20.x` or higher
- **npm:** `v10.x` or higher
- **MongoDB:** Local MongoDB daemon or MongoDB Atlas connection string

### Environment Configuration

1. **Backend Environment** (`backend/.env`):
   ```ini
   PORT=5000
   NODE_ENV=development
   MONGO_URI=mongodb+srv://ronitbanerjee1235_db_user:Q9a8LR7Zl0iMYGbq@cluster0.8zoz9wb.mongodb.net/sprintflow?retryWrites=true&w=majority
   JWT_SECRET=sprintflow_enterprise_jwt_secret_key_2026
   CLIENT_URL=http://localhost:5173,https://sprintflow-two.vercel.app
   ```

2. **Frontend Environment** (`frontend/.env`):
   ```ini
   VITE_API_URL=https://sprintflow-backend-knol.onrender.com/api
   VITE_SOCKET_URL=https://sprintflow-backend-knol.onrender.com
   ```

### Execution Steps
```bash
# 1. Clone repository
git clone https://github.com/RB183/sprintflow.git
cd sprintflow

# 2. Install all dependencies (both frontend and backend)
npm run install:all

# 3. Seed initial database data
npm run seed

# 4. Launch both frontend and backend concurrently
npm run dev
```

- **Frontend Application:** `http://localhost:5173`
- **Backend API:** `http://localhost:5000`

---

## 6. Live Demonstration & Production Endpoints

### Production Endpoints

| Component | Production URL | Status | Description |
| :--- | :--- | :---: | :--- |
| **Frontend Web App** | [https://sprintflow-two.vercel.app/](https://sprintflow-two.vercel.app/) | `ONLINE` | Hosted on Vercel Global Edge Network |
| **Backend REST API** | [https://sprintflow-backend-knol.onrender.com](https://sprintflow-backend-knol.onrender.com) | `ONLINE` | Hosted on Render Cloud Infrastructure |
| **Health Check URL** | [https://sprintflow-backend-knol.onrender.com/health](https://sprintflow-backend-knol.onrender.com/health) | `HEALTHY` | Returns JSON status `{ "status": "healthy", ... }` (HTTP 200 OK) |

### Health Check Verification
To verify the live backend operational status:
```bash
curl -i https://sprintflow-backend-knol.onrender.com/health
```

Expected HTTP Response:
```json
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "status": "healthy",
  "timestamp": "2026-11-26T19:37:13.513Z"
}
```

### Live Demo Protocol (for evaluators)
1. Open `https://sprintflow-two.vercel.app/` in two separate browser windows (or an Incognito window).
2. **Kanban Collaboration:** Drag any card from *To Do* to *In Progress* in Window 1 &rarr; observe immediate card movement in Window 2 without refreshing.
3. **Whiteboard Collaboration:** Open *Live Drawing Whiteboard* &rarr; sketch a diagram in Window 1 &rarr; observe synchronized vectors in Window 2 in sub-50ms.
4. **Team Chat:** Send a message in Window 1 &rarr; see message bubble appear in Window 2 with correct sender identification.

---

## 7. Technical Explanation

### 1. Technologies Used
- **Frontend:** React 19, Vite 8, Tailwind CSS v4, Lucide React, `@hello-pangea/dnd`, Canvas Confetti.
- **Backend:** Node.js, Express, Mongoose ODM, Socket.io, `jsonwebtoken`, `bcryptjs`, CORS, Helmet.
- **Cloud & Deployment:** Vercel (Frontend edge CDN), Render (Backend Cloud Server), MongoDB Atlas (Database).

### 2. Coding Logic & Architecture
- **Dual-Channel Architecture:** Standard CRUD operations use RESTful HTTP endpoints for reliability, while high-velocity collaborative operations (card movements, whiteboard strokes, chat messages) pass through WebSockets.
- **Optimistic UI:** When dragging cards or adding checklist items, the frontend immediately updates local state for zero-latency perceived performance, synchronizing with the backend asynchronously.

### 3. Database Connectivity
- MongoDB connection lifecycle is managed in `backend/src/config/db.js` using Mongoose connection pooling.
- Handlers automatically catch reconnection attempts, log connection state, and handle graceful shutdown signals (`SIGINT`, `SIGTERM`).

### 4. Authentication Flow
- **Hybrid Auth:** Supports both Firebase Google OAuth and traditional Email/Password login.
- Passwords are encrypted using `bcryptjs` with auto-generated salts.
- After validation, the server signs a JSON Web Token (JWT) containing `{ id, email, role }` with a 7-day expiration.
- Tokens are delivered via Authorization headers and HTTP cookies for secure, protected route access.

### 5. CRUD Operations Flow
- **Create:** `POST /api/cards` validates fields, assigns unique project key (e.g., `CYB-01`), saves to MongoDB, and broadcasts creation event.
- **Read:** `GET /api/cards?orgId=...` retrieves active cards filtered by workspace and status using indexed queries.
- **Update:** `PUT /api/cards/:id` and `PATCH /api/cards/reorder` apply atomic field updates and position recalculations.
- **Delete:** `DELETE /api/cards/:id` verifies membership permissions and permanently removes the document from MongoDB, alerting peers via socket event.
