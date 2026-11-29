# 🚀 SprintFlow Enterprise — Complete Technical & Project Documentation

> **Comprehensive Technical Architecture, Database Schemas, Authentication Systems, CRUD Operations, and Setup Guide**

---

## 📌 Executive Summary & Project Metadata

| Item | Details |
| :--- | :--- |
| **Project Name** | SprintFlow Enterprise |
| **GitHub Repository** | [https://github.com/RB183/sprintflow](https://github.com/RB183/sprintflow) |
| **Live Web App (Frontend)** | [https://sprintflow-two.vercel.app/](https://sprintflow-two.vercel.app/) |
| **Live REST API (Backend)** | [https://sprintflow-backend-knol.onrender.com](https://sprintflow-backend-knol.onrender.com) |
| **Live Health Check Endpoint** | [https://sprintflow-backend-knol.onrender.com/health](https://sprintflow-backend-knol.onrender.com/health) |
| **Primary Architecture** | MERN Stack (MongoDB, Express.js, React 19, Node.js) + Socket.io Real-Time Mesh |
| **Authentication Modes** | Dual-Engine: JSON Web Tokens (JWT) + Bcrypt & Firebase Google OAuth 2.0 |
| **License** | MIT License |

---

## 📑 Table of Contents

1. [Technologies Used & Architectural Stack](#1-technologies-used--architectural-stack)
2. [System Architecture & Coding Logic](#2-system-architecture--coding-logic)
3. [Database Structure, Schemas & Database Files (MongoDB & SQL)](#3-database-structure-schemas--database-files-mongodb--sql)
4. [Database Connectivity & Connection Lifecycle](#4-database-connectivity--connection-lifecycle)
5. [Authentication & Security Implementation](#5-authentication--security-implementation)
6. [Comprehensive CRUD Operations Reference](#6-comprehensive-crud-operations-reference)
7. [Complete Project Setup & Execution Instructions](#7-complete-project-setup--execution-instructions)
8. [Live Demonstration & Verification Protocol](#8-live-demonstration--verification-protocol)

---

## 1. Technologies Used & Architectural Stack

SprintFlow is engineered with an enterprise-grade decoupled monorepo structure. Below is a detailed breakdown of all technologies used and why each was selected:

### 1.1 Frontend Technologies
- **React 19 (`frontend/src/`):** Utilizes React's latest concurrent rendering engine, optimized hooks (`useMemo`, `useCallback`, `useContext`), and component composition.
- **Vite 8:** Lightning-fast HMR (Hot Module Replacement) build tool with Rollup-based production chunking and code-splitting.
- **Tailwind CSS v4:** Utility-first CSS framework configured with native CSS variables for seamless real-time light/dark mode toggling.
- **`@hello-pangea/dnd`:** Accessible, high-performance drag-and-drop library powering the Kanban board with smooth physics-based card movements.
- **Lucide React:** Consistent SVG iconography across dashboards, sidebars, and contextual menus.
- **HTML5 2D Canvas API (`frontend/src/components/canvas/`):** Powers the Live Drawing Whiteboard for real-time architectural diagramming, freehand sketching, and instant PNG rasterization.
- **Socket.io Client (`socket.io-client`):** WebSocket client maintaining low-latency bidirectional event communication with the server.
- **Axios:** Promise-based HTTP client with interceptors for bearer token injection and centralized error handling.

### 1.2 Backend Technologies
- **Node.js (v20+ LTS):** Asynchronous, event-driven JavaScript runtime executing server-side logic and non-blocking I/O.
- **Express.js (v4.x):** Minimalist web application framework for routing RESTful endpoints and structuring middleware pipelines.
- **Socket.io (Server):** Real-time engine enabling event-driven room broadcasting, presence detection, and sub-50ms synchronized state propagation.
- **Mongoose ODM (v8.x):** Schema-based object modeling for MongoDB, enforcing data validation, casting, sub-document nesting, and query indexing.
- **JSON Web Token (`jsonwebtoken`):** Industry-standard RFC 7519 tokens for stateless, cryptographically signed user sessions.
- **Bcrypt.js (`bcryptjs`):** Adaptive cryptographic hash function using blowfish cipher with 10 salt rounds for secure password storage.
- **Helmet:** HTTP header security suite protecting against XSS, clickjacking, and MIME-type sniffing.
- **CORS (`cors`):** Cross-Origin Resource Sharing middleware configured with dynamic domain whitelists (supporting localhost and production edge domains).
- **Rate Limiting (`express-rate-limit`):** Prevents brute-force credential stuffing by throttling authentication requests to 20 attempts per 15 minutes.
- **Mongo Sanitize (`express-mongo-sanitize`):** Strips prohibited `$` and `.` operators from request payloads to prevent NoSQL query injection attacks.

### 1.3 Cloud & DevOps Infrastructure
- **Vercel:** Hosts the Single-Page Application (SPA) on a global Edge Content Delivery Network (CDN) with automatic URL rewriting to `/index.html`.
- **Render Cloud Infrastructure:** Hosts the Node.js/Express server and WebSocket daemon with auto-deployment from GitHub and SSL termination.
- **MongoDB Atlas:** Multi-region, managed cloud database cluster with automated failover, TLS encryption in-transit, and automated backups.

---

## 2. System Architecture & Coding Logic

### 2.1 High-Level Architecture Diagram

```mermaid
flowchart TD
    Client["Client (React 19 + Tailwind CSS)"]
    VercelEdge["Vercel Global Edge Network"]
    RenderServer["Render Backend (Node.js + Express)"]
    SocketMesh["Socket.io Real-Time Room Mesh"]
    MongoAtlas[("MongoDB Atlas Database Cluster")]
    FirebaseAuth["Firebase Authentication (Google OAuth)"]

    Client -->|"HTTPS Request"| VercelEdge
    Client -->|"REST API Calls (Bearer JWT)"| RenderServer
    Client <-->|"Bidirectional WebSockets"| SocketMesh
    Client -->|"Google Single Sign-On"| FirebaseAuth
    FirebaseAuth -->|"ID Token Verification"| RenderServer
    RenderServer -->|"Mongoose Pool (10-50)"| MongoAtlas
    SocketMesh <--> RenderServer
```

### 2.2 Dual-Channel Communication Pattern
SprintFlow executes all network actions through a coordinated **Dual-Channel architecture**:
1. **Transactional REST Channel (HTTP/HTTPS):**
   - Standard Create, Read, Update, and Delete operations for database persistence.
   - Guaranteed atomic execution, input validation, and HTTP status codes (`200 OK`, `201 Created`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`).
2. **Collaborative WebSocket Mesh (WSS):**
   - Ephemeral, high-velocity events requiring instantaneous synchronization across multiple connected team members (card dragging, whiteboard strokes, live team chat, member presence).
   - Socket connections join workspace-specific rooms: `socket.join(`org_${orgId}`)` and channel rooms `socket.join(channelId)`.

### 2.3 Optimistic UI Updates & State Synchronization
To deliver sub-10ms perceived latency for users:
- When a user drags a card across Kanban columns or checks an acceptance criteria item, the React application updates the local state in `AppContext.jsx` immediately before dispatching the HTTP/WebSocket request.
- If the background request succeeds, the state remains confirmed.
- If the request encounters a network error, the local state automatically rolls back to the previous snapshot, and an error toast notification alerts the user.

### 2.4 Multi-Tenant Space Isolation Logic
To ensure that projects and organizations remain strictly isolated:
- Every organization represents an autonomous multi-tenant space with an immutable MongoDB `_id` (or slug).
- All cards, plans, goals, chat channels, and whiteboard documents contain an indexed `orgId` foreign key.
- Team chat channels are prefixed with the organization ID (e.g., `<orgId>_general`, `<orgId>_engineering`) so messages and socket broadcasts never leak between different team spaces.
- When a user switches workspaces, the application cleanly switches active rooms, leaves previous socket channels, and queries documents filtered by `orgId`.

### 2.5 Collaborative Whiteboard Vector Math
The live drawing whiteboard does not send bulky bitmap images across the network. Instead, it serializes vector path definitions:
- Freehand strokes capture `{ type: 'freehand', points: [{x, y}, ...], color, strokeWidth }`.
- System shapes (Databases, Servers, Gateways, Arrows) calculate dynamic bounding boxes and connector anchors in real time.
- Whiteboard updates broadcast over `canvas:stroke` and `canvas:snapshot` events, allowing smooth multi-user collaboration with minimal bandwidth consumption.

---

## 3. Database Structure, Schemas & Database Files (MongoDB & SQL)

SprintFlow is natively powered by **MongoDB** via **Mongoose**. For evaluators, examiners, and relational database integrations, an exact **ANSI SQL / PostgreSQL / MySQL Relational Schema** is also provided in the repository.

### 3.1 Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS ||--o{ ORGANIZATION_MEMBERS : "has role in"
    ORGANIZATIONS ||--o{ ORGANIZATION_MEMBERS : "contains"
    USERS ||--o{ ORGANIZATIONS : "owns"
    ORGANIZATIONS ||--o{ CARDS : "contains"
    ORGANIZATIONS ||--o{ CHANNELS : "contains"
    ORGANIZATIONS ||--o{ CANVAS_DOCUMENTS : "owns"
    ORGANIZATIONS ||--o{ PLANS : "manages"
    ORGANIZATIONS ||--o{ GOALS : "tracks"
    CHANNELS ||--o{ MESSAGES : "contains"
    USERS ||--o{ MESSAGES : "authors"
    USERS ||--o{ CARDS : "assigned to"
    CARDS ||--o{ CARD_COMMENTS : "has"
    CARDS ||--o{ CARD_ACCEPTANCE_CRITERIA : "has"

    USERS {
        string id PK
        string name
        string email UK
        string password_hash
        string firebase_uid
        string avatar
        string title
    }

    ORGANIZATIONS {
        string id PK
        string name
        string slug UK
        string description
        string color
        string owner_id FK
    }

    CARDS {
        string id PK
        string org_id FK
        string card_key
        string title
        string description
        string status
        string priority
        string type
        int sort_order
        string assignee_id FK
        date due_date
    }

    CHANNELS {
        string id PK
        string org_id FK
        string name
        string topic
    }

    MESSAGES {
        string id PK
        string channel_id FK
        string org_id FK
        string sender_id FK
        string sender_name
        string text
        timestamp created_at
    }

    CANVAS_DOCUMENTS {
        string id PK
        string org_id FK
        string title
        text snapshot_data
    }
```

### 3.2 MongoDB / Mongoose Models (`backend/src/models/`)

#### 1. User Model (`backend/src/models/User.js`)
Stores authenticated user profiles, credentials, and OAuth identifiers.
```javascript
const userSchema = new mongoose.Schema({
  name: { type: String, required: true, trim: true },
  email: { type: String, required: true, unique: true, lowercase: true, trim: true },
  password: { type: String, select: false }, // Hashed with bcrypt, hidden from default queries
  firebaseUid: { type: String, unique: true, sparse: true },
  authProvider: { type: String, enum: ['local', 'firebase', 'google'], default: 'local' },
  avatar: { type: String, default: null },
  title: { type: String, default: 'Software Engineer', trim: true },
  bio: { type: String, default: '' },
  emailVerifiedAt: { type: Date, default: null },
}, { timestamps: true });

userSchema.index({ email: 1 });
userSchema.index({ firebaseUid: 1 });
```

#### 2. Organization / Space Model (`backend/src/models/Organization.js`)
Represents an isolated multi-tenant workspace with role-based member lists.
```javascript
const organizationSchema = new mongoose.Schema({
  name: { type: String, required: true, trim: true },
  slug: { type: String, required: true, unique: true, lowercase: true, trim: true },
  description: { type: String, default: '' },
  color: { type: String, default: '#0052cc' },
  ownerId: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  members: [{
    userId: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
    role: { type: String, enum: ['admin', 'member'], default: 'member' },
    joinedAt: { type: Date, default: Date.now },
  }],
}, { timestamps: true });

organizationSchema.index({ slug: 1 });
organizationSchema.index({ 'members.userId': 1 });
```

#### 3. Card / Kanban Task Model (`backend/src/models/Card.js`)
Represents an issue or story on the Kanban board with checklists and comments.
```javascript
const cardSchema = new mongoose.Schema({
  title: { type: String, required: true, trim: true },
  key: { type: String, required: true, uppercase: true }, // e.g. 'CYB-01'
  description: { type: String, default: '' },
  orgId: { type: mongoose.Schema.Types.ObjectId, ref: 'Organization', required: true },
  status: { type: String, enum: ['todo', 'in_progress', 'done'], default: 'todo' },
  priority: { type: String, enum: ['low', 'medium', 'high', 'urgent'], default: 'medium' },
  type: { type: String, enum: ['task', 'feature', 'bug', 'story'], default: 'task' },
  order: { type: Number, default: 0 },
  assigneeId: { type: mongoose.Schema.Types.ObjectId, ref: 'User', default: null },
  dueDate: { type: String, default: null },
  tags: [{ type: String, trim: true }],
  acceptanceCriteria: [{
    text: { type: String, required: true },
    done: { type: Boolean, default: false },
  }],
  comments: [{
    userId: { type: String, required: true },
    userName: { type: String, required: true },
    userAvatar: { type: String, default: null },
    text: { type: String, required: true },
    createdAt: { type: Date, default: Date.now },
  }],
}, { timestamps: true });

cardSchema.index({ orgId: 1, status: 1 });
cardSchema.index({ assigneeId: 1 });
```

#### 4. Chat Channel & Message Models (`backend/src/models/Message.js`)
Represents real-time team messages scoped to specific spaces and channels.
```javascript
const messageSchema = new mongoose.Schema({
  channelId: { type: String, required: true, index: true },
  orgId: { type: mongoose.Schema.Types.ObjectId, ref: 'Organization', default: null },
  senderId: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  senderName: { type: String, required: true },
  userAvatar: { type: String, default: null },
  role: { type: String, default: 'member' },
  text: { type: String, required: true, trim: true },
  attachments: [{ type: String }],
}, { timestamps: true });

messageSchema.index({ channelId: 1, createdAt: 1 });
```

#### 5. Live Whiteboard Canvas Model (`backend/src/models/CanvasDocument.js`)
Persists vectorized system architecture diagrams.
```javascript
const canvasDocumentSchema = new mongoose.Schema({
  orgId: { type: mongoose.Schema.Types.ObjectId, ref: 'Organization', required: true, unique: true },
  title: { type: String, default: 'System Architecture Board' },
  snapshotData: { type: String, default: '[]' }, // Serialized JSON vector nodes
  lastEditedBy: { type: mongoose.Schema.Types.ObjectId, ref: 'User', default: null },
}, { timestamps: true });
```

### 3.3 Relational SQL Schema (`database/schema.sql`)
For environments requiring standard SQL relational databases (PostgreSQL or MySQL 8.0+), the project includes [database/schema.sql](file:///c:/Users/comp/OneDrive/Desktop/kanban-app/database/schema.sql) and sample seed records in [database/seed.sql](file:///c:/Users/comp/OneDrive/Desktop/kanban-app/database/seed.sql):
- Strict primary and foreign key constraints (`ON DELETE CASCADE`, `ON DELETE SET NULL`).
- Composite unique constraints (e.g., `UNIQUE(org_id, card_key)`).
- Dedicated tables for sub-entities: `organization_members`, `card_acceptance_criteria`, and `card_comments`.

### 3.4 Automated Database Seeder (`backend/src/scripts/seed.js`)
Run anytime to populate MongoDB with a realistic enterprise development dataset:
```bash
npm run seed
```
This script creates:
- 4 default enterprise users (Lead Architect, Distributed Systems Engineer, Cryptography Engineer, Systems Architect).
- 3 distinct workspaces (*CyberCore Labs*, *AeroDynamics Platform*, *NeuralMesh AI*).
- Pre-populated Kanban boards with subtasks, acceptance criteria checklists, and activity comments.
- Synchronized chat channels and initial greetings.

---

## 4. Database Connectivity & Connection Lifecycle

Database connectivity is managed centrally in [backend/src/config/db.js](file:///c:/Users/comp/OneDrive/Desktop/kanban-app/backend/src/config/db.js).

### 4.1 Connection Pool Architecture
Mongoose is configured with connection pooling parameters designed for high concurrency:
```javascript
const mongoose = require('mongoose');
const { MONGO_URI } = require('./env');

const connectDB = async () => {
  try {
    const conn = await mongoose.connect(MONGO_URI, {
      maxPoolSize: 50,              // Maintains up to 50 concurrent socket connections to MongoDB
      minPoolSize: 10,              // Keeps 10 warm connections open to eliminate handshake latency
      serverSelectionTimeoutMS: 5000, // Fails fast within 5s if primary database node is unreachable
      socketTimeoutMS: 45000,       // Closes idle sockets after 45s of inactivity
    });
    console.log(`[MongoDB] Connected successfully (Pool: 10-50): ${conn.connection.host}`);
  } catch (error) {
    console.error(`[MongoDB Error] Connection failed: ${error.message}`);
  }
};
```

### 4.2 Lifecycle Event Handling & Graceful Shutdown
In `backend/src/server.js`, process termination listeners ensure clean socket closure:
- Listens for `SIGINT` (e.g., `Ctrl+C`) and `SIGTERM` (e.g., cloud platform container redeployment).
- Calls `await mongoose.connection.close(false)` to flush any pending write operations before shutting down the Node.js process.

---

## 5. Authentication & Security Implementation

SprintFlow features an enterprise-grade hybrid authentication system supporting both traditional local credentials and Google OAuth.

### 5.1 Authentication Flow Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User as User / Browser
    participant Client as React Client (AuthModal)
    participant Server as Express Server (/api/auth)
    participant DB as MongoDB Atlas
    participant Firebase as Firebase OAuth

    alt Option A: Email & Password
        User->>Client: Enters email and password
        Client->>Server: POST /api/auth/login { email, password }
        Server->>DB: Query User by email (+password)
        Server->>Server: bcrypt.compare(password, user.password)
    else Option B: Google Single Sign-On
        User->>Client: Clicks "Sign in with Google"
        Client->>Firebase: signInWithPopup(auth, googleProvider)
        Firebase-->>Client: Returns ID Token & User Info
        Client->>Server: POST /api/auth/firebase { idToken, name, email }
        Server->>DB: Find or Create User by firebaseUid
    end

    Server->>Server: jwt.sign({ id, email, role }, JWT_SECRET, { expiresIn: '7d' })
    Server-->>Client: HTTP 200 { user, token } + Set-Cookie sprintflow_session
    Client->>Client: Store token in memory/localStorage & configure Axios
    Client->>Server: Authenticated Request (Authorization: Bearer <token>)
    Server->>Server: authMiddleware verifies JWT signature
    Server-->>Client: HTTP 200 Response
```

### 5.2 Password Security & Hashing
- User passwords are encrypted using `bcryptjs` with **10 salt rounds**:
  ```javascript
  const salt = await bcrypt.genSalt(10);
  const hashedPassword = await bcrypt.hash(password, salt);
  ```
- The password hash is stored with `select: false` on the User schema, preventing accidental exposure in API queries.

### 5.3 Authentication Middleware Guard (`backend/src/middleware/auth.middleware.js`)
All protected endpoints pass through `authMiddleware`:
1. Checks for `Authorization: Bearer <token>` in the HTTP header.
2. Falls back to checking the HttpOnly `sprintflow_session` cookie if the header is absent.
3. Cryptographically verifies the token signature against `process.env.JWT_SECRET`.
4. Attaches the decoded payload (`req.user = decoded`) to the request object.
5. If invalid or expired, immediately halts execution with `HTTP 401 Unauthorized`.

### 5.4 Security Layers
- **NoSQL Injection Sanitization:** `express-mongo-sanitize` strips malicious `$where` or `$regex` operators from JSON inputs.
- **Brute-Force Rate Limiting:** `authRateLimiter` restricts IP addresses to 20 authentication requests per 15 minutes.
- **HTTP Security Headers:** `helmet` applies `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, and Content Security Policy headers.
- **Role-Based Space Permissions (RBAC):** Space owners hold `admin` privileges (permitting space deletion and member removal), while peers hold `member` privileges.

---

## 6. Comprehensive CRUD Operations Reference

All business entities follow standard RESTful semantics. Below is the complete CRUD catalog:

### 6.1 Kanban Cards CRUD

| Operation | Method & Endpoint | Payload / Params | Logic & Result |
| :--- | :--- | :--- | :--- |
| **Create Card** | `POST /api/cards` | `{ title, description, orgId, status, priority, type, assigneeId, dueDate }` | Generates unique card key (e.g. `CYB-05`), calculates column order, saves to MongoDB, and emits `card:created` via Socket.io. Returns `HTTP 201`. |
| **Read Cards** | `GET /api/cards?orgId=<id>` | Query parameter: `orgId` | Retrieves all cards belonging to the active workspace sorted by `order`. Returns `HTTP 200 [ { card1 }, ... ]`. |
| **Update Card** | `PUT /api/cards/:id` | `{ title, description, status, priority, assigneeId, acceptanceCriteria }` | Updates specified card fields. If status changes, updates completion timestamps and broadcasts `card:updated`. Returns `HTTP 200`. |
| **Reorder Cards** | `PATCH /api/cards/reorder` | `{ cardId, newStatus, newOrder, orgId }` | Atomically recalculates sibling card orders for drag-and-drop moves. Emits `card:reordered`. Returns `HTTP 200`. |
| **Delete Card** | `DELETE /api/cards/:id` | Path parameter: `id` | Validates membership, permanently deletes card document from MongoDB, and emits `card:deleted`. Returns `HTTP 200`. |
| **Add Comment** | `POST /api/cards/:id/comments`| `{ text }` | Appends comment sub-document with current user ID, name, avatar, and timestamp. Returns `HTTP 201`. |

### 6.2 Organizations / Spaces CRUD

| Operation | Method & Endpoint | Payload / Params | Logic & Result |
| :--- | :--- | :--- | :--- |
| **Create Space** | `POST /api/orgs` | `{ name, description, color }` | Creates space slug, sets creator as `admin` and owner, and creates default `#general` chat channel. Returns `HTTP 201`. |
| **Read Spaces** | `GET /api/orgs` | Headers: Bearer JWT | Queries all organizations where `members.userId == req.user.id`. Returns `HTTP 200`. |
| **Get Members** | `GET /api/orgs/:orgId/members` | Path parameter: `orgId` | Returns user roster, avatars, roles (`admin`/`member`), and email addresses for both admins and members. Returns `HTTP 200`. |
| **Invite Member**| `POST /api/orgs/:orgId/members`| `{ email, role }` | Finds user by email, appends to `members` array, and creates notification. Returns `HTTP 200`. |
| **Remove Member**| `DELETE /api/orgs/:orgId/members/:userId`| Path params: `orgId`, `userId` | Removes membership record (Admin-only privilege). Returns `HTTP 200`. |
| **Delete Space** | `DELETE /api/orgs/:orgId` | Path parameter: `orgId` | Verifies requesting user is space owner; cascades deletion of cards, chat messages, and canvas docs. Returns `HTTP 200`. |

### 6.3 Team Chat & Messaging CRUD

| Operation | Method & Endpoint | Payload / Params | Logic & Result |
| :--- | :--- | :--- | :--- |
| **Read Channels** | `GET /api/orgs/:orgId/channels` | Path parameter: `orgId` | Returns channels scoped to space (e.g. `general`, `engineering`). Returns `HTTP 200`. |
| **Read Messages** | `GET /api/channels/:channelId/messages?orgId=...` | Path parameter: `channelId` | Retrieves recent messages for active channel, sorted chronologically. Returns `HTTP 200`. |
| **Send Message** | `POST /api/channels/:channelId/messages` | `{ text, orgId }` | Validates text, attaches sender metadata, saves to MongoDB, and broadcasts `chat:message` event to room. Returns `HTTP 201`. |

### 6.4 Live Collaborative Canvas CRUD

| Operation | Method & Endpoint | Payload / Params | Logic & Result |
| :--- | :--- | :--- | :--- |
| **Get Canvas** | `GET /api/orgs/:orgId/canvas` | Path parameter: `orgId` | Returns active SVG/JSON vector canvas document for the workspace. Returns `HTTP 200`. |
| **Save Snapshot**| `POST /api/orgs/:orgId/canvas/snapshot` | `{ snapshotData, title }` | Upserts canvas document in MongoDB, updates `lastEditedBy`, and syncs connected peers. Returns `HTTP 200`. |

---

## 7. Complete Project Setup & Execution Instructions

Follow these exact steps to run the complete SprintFlow application locally from scratch:

### 7.1 Prerequisites
Ensure your local machine has the following tools installed:
- **Node.js:** `v20.x` or higher (verify via `node -v`)
- **npm:** `v10.x` or higher (verify via `npm -v`)
- **Git:** (verify via `git -v`)
- **MongoDB:** A free [MongoDB Atlas Cluster](https://www.mongodb.com/cloud/atlas) connection URI or a local MongoDB service running on `mongodb://localhost:27017/sprintflow`.

### 7.2 Clone Repository
```bash
git clone https://github.com/RB183/sprintflow.git
cd sprintflow
```

### 7.3 Environment Configuration

1. **Backend Environment File** (`backend/.env`):
   Create a file at `backend/.env` with the following configuration:
   ```ini
   PORT=5000
   NODE_ENV=development
   MONGO_URI=mongodb+srv://ronitbanerjee1235_db_user:Q9a8LR7Zl0iMYGbq@cluster0.8zoz9wb.mongodb.net/sprintflow?retryWrites=true&w=majority
   JWT_SECRET=sprintflow_enterprise_jwt_secret_key_2026
   CLIENT_URL=http://localhost:5173,https://sprintflow-two.vercel.app
   ```

2. **Frontend Environment File** (`frontend/.env`):
   Create a file at `frontend/.env` with the following configuration:
   ```ini
   # For local backend execution:
   VITE_API_URL=http://localhost:5000/api
   VITE_SOCKET_URL=http://localhost:5000

   # Or connect frontend directly to the live production cloud backend:
   # VITE_API_URL=https://sprintflow-backend-knol.onrender.com/api
   # VITE_SOCKET_URL=https://sprintflow-backend-knol.onrender.com
   ```

### 7.4 Dependency Installation
Run the root convenience script to install all packages for both the client and server:
```bash
# From the project root:
npm run install:all
```
*(Alternatively, run `npm install` inside both `backend/` and `frontend/` folders).*

### 7.5 Database Seeding
Populate your MongoDB database with enterprise demo data (users, cards, spaces, and channels):
```bash
npm run seed
```

### 7.6 Running Locally (Development Mode)
Launch both the frontend client and backend server concurrently with a single command:
```bash
npm run dev
```

- **Frontend Client Application:** Opens at [http://localhost:5173](http://localhost:5173)
- **Backend REST API:** Runs at [http://localhost:5000](http://localhost:5000)
- **Backend Health Check:** [http://localhost:5000/health](http://localhost:5000/health)

*(To start them in separate terminal windows, run `npm run dev:backend` and `npm run dev:frontend`).*

### 7.7 Production Build & Verification
To test the production build locally:
```bash
npm run build --prefix frontend
npm run preview --prefix frontend
```

---

## 8. Live Demonstration & Verification Protocol

Evaluators can immediately test and verify the live production platform without any local installation.

### 8.1 Production Deployment Endpoints

| Service | Live URL | Hosting Platform | Expected Response |
| :--- | :--- | :--- | :--- |
| **Frontend Web App** | [https://sprintflow-two.vercel.app/](https://sprintflow-two.vercel.app/) | Vercel Global Edge | HTTP 200 (Interactive React App) |
| **Backend REST API** | [https://sprintflow-backend-knol.onrender.com](https://sprintflow-backend-knol.onrender.com) | Render Cloud Platform | HTTP 200 |
| **Health Check URL** | [https://sprintflow-backend-knol.onrender.com/health](https://sprintflow-backend-knol.onrender.com/health) | Render Cloud Platform | `{"status":"healthy","timestamp":"..."}` |

### 8.2 Live Health Check Verification
Run the following command in any terminal to verify that the live backend is operational:
```bash
curl -i https://sprintflow-backend-knol.onrender.com/health
```

Expected Output:
```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "status": "healthy",
  "timestamp": "2026-11-28T20:45:00.000Z"
}
```

### 8.3 Multi-User Collaboration Demo Walkthrough
1. **Open Two Windows:** Open [https://sprintflow-two.vercel.app/](https://sprintflow-two.vercel.app/) in Window 1, and open the same URL in an Incognito Window (Window 2).
2. **Log In:** Log into both windows (or use Google Sign-In / demo credentials).
3. **Real-Time Kanban Sync:** In Window 1, drag a task card from *To Do* to *In Progress*. Observe Window 2 instantly update the card position without refreshing.
4. **Live Whiteboard Sync:** Open the *Live Drawing Whiteboard* in both windows. Sketch a diagram in Window 1 and observe synchronized vector strokes appearing in Window 2 in sub-50ms.
5. **Space-Scoped Team Chat:** Navigate to *Team Chat*. Send a message in Window 1. Observe the message appear in Window 2 with correct sender identification.
6. **Multi-Tenant Space Isolation:** Switch to a different space (e.g. *sort*). Notice that chat messages and cards remain strictly isolated to their respective spaces.

---

## 📄 License & Intellectual Property
SprintFlow Enterprise is released under the **MIT License**.  
© 2026 RB183. All rights reserved.
