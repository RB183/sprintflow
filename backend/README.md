# ⚡ SprintFlow Backend — Node.js, Express & Socket.io Real-Time API

> Enterprise-grade RESTful API, WebSocket event mesh, and MongoDB data persistence layer powering the SprintFlow agile project management suite.

[![Live Backend](https://img.shields.io/badge/Render-Backend%20Live-46e3b7?style=for-the-badge&logo=render&logoColor=black)](https://sprintflow-backend-knol.onrender.com)
[![Health Status](https://img.shields.io/badge/Health%20Check-HTTP%20200%20OK-brightgreen?style=for-the-badge)](https://sprintflow-backend-knol.onrender.com/health)
[![Node Version](https://img.shields.io/badge/Node.js-v20%2B%20LTS-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Database](https://img.shields.io/badge/MongoDB%20Atlas-Mongoose%20v8-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![WebSockets](https://img.shields.io/badge/Socket.io-v4.7-010101?style=for-the-badge&logo=socket.io&logoColor=white)](https://socket.io/)

---

## 🌐 Live Production Deployment

- **Base API URL:** [https://sprintflow-backend-knol.onrender.com](https://sprintflow-backend-knol.onrender.com)
- **Health Check Endpoint:** [https://sprintflow-backend-knol.onrender.com/health](https://sprintflow-backend-knol.onrender.com/health)
- **Hosting Platform:** Render Cloud Infrastructure
- **Status:** `HTTP 200 OK` (`{ "status": "healthy", "timestamp": "..." }`)

---

## 🌟 Key Architecture & Capabilities

- ⚡ **Dual-Channel Engine:** Handles transactional data queries via RESTful HTTP endpoints and collaborative real-time state synchronization via Socket.io rooms.
- 🏢 **Multi-Tenant Workspace Scoping:** Enforces organizational isolation across tasks, chat channels, whiteboard canvases, and member rosters.
- 🔐 **Dual-Mode Authentication:** Secure JWT-based session tokens with 7-day expiration and bcrypt password hashing (10 salt rounds), plus Google OAuth integration via Firebase Admin.
- 🛡️ **Multi-Tiered Security Guardrails:** Includes Helmet security headers, rate limiting on authentication routes (20 requests per 15 minutes), dynamic CORS whitelisting, and NoSQL query injection sanitization.
- 💾 **High-Concurrency Connection Pooling:** Configured with Mongoose connection pooling (10 to 50 concurrent sockets) with automatic reconnection handling.
- 🔄 **Real-Time Event Mesh:** Room-based socket isolation (`org_<orgId>` and channel rooms) for sub-50ms synchronized state broadcast.

---

## 🛠️ Technology Stack & Dependencies

| Package | Version | Purpose |
| :--- | :--- | :--- |
| **Node.js** | `>=20.0.0` | Asynchronous JavaScript runtime & event-driven I/O |
| **Express.js** | `^4.21.0` | Minimalist HTTP server framework and routing middleware |
| **Socket.io** | `^4.7.5` | Bidirectional real-time event broadcasting |
| **Mongoose** | `^8.6.2` | Object Data Modeling (ODM) for MongoDB Atlas |
| **jsonwebtoken** | `^9.0.2` | RFC 7519 cryptographic token signing and verification |
| **bcryptjs** | `^3.0.3` | Password hashing with adaptive Blowfish cipher & salts |
| **cors** | `^2.8.5` | Cross-Origin Resource Sharing with origin whitelists |
| **dotenv** | `^16.4.5` | Environment variable management |
| **firebase-admin** | `^14.5.0` | Server-side verification for Google OAuth ID tokens |
| **nodemon** | `^3.1.4` | Development hot-reloading file watcher |

---

## 📁 Source Code & Directory Layout

```
backend/
├── package.json                 # Scripts, dependencies, and project metadata
├── src/
│   ├── server.js                # Server entrypoint, HTTP & Socket.io initialization
│   ├── config/
│   │   ├── db.js                # Mongoose connection pooling & lifecycle listeners
│   │   ├── env.js               # Centralized environment variable validation
│   │   └── firebase.js          # Firebase Admin SDK initialization
│   ├── controllers/
│   │   ├── auth.controller.js   # User registration, login, JWT issuance, profile
│   │   ├── card.controller.js   # Kanban card CRUD, atomic reordering, comments
│   │   ├── chat.controller.js   # Channel messaging & history queries
│   │   ├── canvas.controller.js # Collaborative whiteboard vector snapshot persistence
│   │   ├── org.controller.js    # Space management, member invitations & roles
│   │   ├── user.controller.js   # User queries & personal aggregated tasks
│   │   ├── plan.controller.js   # Sprint plans & capacity tracking
│   │   ├── goal.controller.js   # OKR milestone goals
│   │   ├── notification.controller.js # User notifications & read states
│   │   └── app.controller.js    # Third-party integration management
│   ├── middleware/
│   │   ├── auth.middleware.js   # JWT signature verification & user attachment
│   │   ├── rateLimiter.js       # Express rate limiting for brute-force protection
│   │   ├── sanitize.js          # NoSQL query injection payload sanitizer
│   │   ├── securityHeaders.js   # Helmet HTTP security header defaults
│   │   └── errorHandler.js      # Global exception handling & JSON error formatter
│   ├── models/
│   │   ├── User.js              # User accounts & encrypted credentials
│   │   ├── Organization.js      # Multi-tenant spaces & member role arrays
│   │   ├── Card.js              # Kanban cards, checklists & comments
│   │   ├── Channel.js           # Chat channels scoped to organizations
│   │   ├── Message.js           # Real-time chat messages
│   │   ├── CanvasDocument.js    # Collaborative whiteboard vector snapshots
│   │   ├── Plan.js              # Sprint plans and execution schedules
│   │   ├── Goal.js              # Team OKRs and delivery milestones
│   │   ├── Notification.js      # Alerts and member invite triggers
│   │   └── Invite.js            # Workspace invitation tokens
│   ├── routes/
│   │   └── index.js             # Consolidated RESTful route router definitions
│   ├── scripts/
│   │   └── seed.js              # Enterprise database seeder script
│   └── sockets/
│       └── index.js             # Socket.io connection lifecycle & room event mesh
```

---

## 🚀 Setup & Execution Instructions

### 1. Prerequisites
- **Node.js:** `v20.0.0` or higher
- **npm:** `v10.0.0` or higher
- **MongoDB:** A free [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) cluster URI or local MongoDB instance (`mongodb://localhost:27017/sprintflow`)

---

### 2. Environment Variables Configuration

Create a `.env` file inside the `backend/` directory:

```ini
# In backend/.env
PORT=5000
NODE_ENV=development

# MongoDB Atlas Connection URI:
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/sprintflow?retryWrites=true&w=majority

# JWT Signing Secret:
JWT_SECRET=sprintflow_enterprise_jwt_secret_key_2026

# Allowed CORS Origins (comma-separated):
CLIENT_URL=http://localhost:5173,https://sprintflow-two.vercel.app
```

| Variable | Description | Example / Default |
| :--- | :--- | :--- |
| `PORT` | Local HTTP/WebSocket port | `5000` |
| `NODE_ENV` | Environment mode (`development` or `production`) | `development` |
| `MONGO_URI` | MongoDB connection URI with credentials | `mongodb+srv://...` |
| `JWT_SECRET` | Secret key used to sign and verify JSON Web Tokens | Any 32+ character secure string |
| `CLIENT_URL` | Whitelist of frontend domains allowed to connect | `http://localhost:5173` |

---

### 3. Installation

From the `backend/` directory:
```bash
npm install
```

---

### 4. Database Seeding

Populate MongoDB with default enterprise test data (4 users, 3 workspaces, Kanban cards with checklists, and team chat channels):

```bash
# Run from root or backend:
node src/scripts/seed.js

# Or using the root shortcut:
npm run seed
```

---

### 5. Running the Backend Server

#### Development Mode (with Nodemon hot-reloading):
```bash
npm run dev
```

#### Production Mode:
```bash
npm start
```

The server will start listening at:
👉 **`http://localhost:5000`**

---

### 6. Health Check Verification

Verify that the server and database connections are operational:
```bash
curl -i http://localhost:5000/health
```

Expected HTTP Response:
```json
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "status": "healthy",
  "timestamp": "2026-11-29T17:00:00.000Z"
}
```

---

## 📡 RESTful API Route Catalog

All routes below (except Public Auth and Health Check) require the `Authorization: Bearer <token>` header.

### 1. Health & Public Authentication
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Server health check (returns status: healthy) |
| `POST`| `/api/auth/register` | Register new user with email and password |
| `POST`| `/api/auth/login` | Authenticate with credentials and receive JWT |
| `POST`| `/api/auth/firebase` | Authenticate or register using Firebase Google OAuth token |
| `POST`| `/api/auth/logout` | Clear session cookie |

### 2. User Profile & Personal Feed
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/auth/me` | Fetch currently authenticated user profile |
| `PUT` | `/api/auth/profile` | Update user title, bio, or avatar |
| `GET` | `/api/users` | List all users across the organization |
| `GET` | `/api/users/me/tasks` | Fetch personal aggregated tasks across all spaces |

### 3. Organizations & Multi-Tenant Spaces
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/orgs` | List organizations the user belongs to |
| `POST`| `/api/orgs` | Create a new organization/space |
| `GET` | `/api/orgs/:orgId/members` | Get member roster and roles for a space |
| `POST`| `/api/orgs/:orgId/members` | Add or invite a user to a space |
| `DELETE`| `/api/orgs/:orgId/members/:userId` | Remove a member from space (Admin only) |
| `DELETE`| `/api/orgs/:orgId` | Delete space and cascade delete all child assets (Owner only) |

### 4. Kanban Cards
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/cards?orgId=<id>` | Retrieve all cards for a specific space |
| `POST`| `/api/cards` | Create a new card with key (e.g. `CYB-05`) |
| `PUT` | `/api/cards/:id` | Update card title, description, priority, or checklist |
| `PATCH`| `/api/cards/reorder` | Atomically reorder cards during drag-and-drop moves |
| `DELETE`| `/api/cards/:id` | Delete card permanently |
| `POST`| `/api/cards/:id/comments` | Post a threaded comment on a card |

### 5. Team Chat & Channels
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/orgs/:orgId/channels` | Retrieve channels for space (`general`, `engineering`) |
| `GET` | `/api/channels/:channelId/messages?orgId=...` | Retrieve message history for a channel |
| `POST`| `/api/channels/:channelId/messages` | Send message and broadcast via WebSockets |

### 6. Collaborative Whiteboard Canvas
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/orgs/:orgId/canvas` | Retrieve serialized SVG vector canvas snapshot |
| `POST`| `/api/orgs/:orgId/canvas/snapshot` | Persist canvas state snapshot for workspace |

### 7. Plans & OKR Goals
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/plans?orgId=<id>` | Retrieve sprint plans and capacity |
| `POST`| `/api/plans` | Create a new sprint plan |
| `GET` | `/api/goals?orgId=<id>` | Retrieve OKR goals and progress percentage |
| `POST`| `/api/goals` | Create a new OKR goal |

---

## ⚡ Real-Time WebSocket Mesh (Socket.io)

### Room Scoping Architecture
To ensure zero data leakage across different companies or project teams:
- Clients connect and join their active organization room: `socket.join(`org_${orgId}`)`.
- When entering team chat, clients join the channel room: `socket.join(channelId)`.

### Event Reference
| Event Name | Direction | Payload | Description |
| :--- | :--- | :--- | :--- |
| `space:join` | Client &rarr; Server | `{ spaceId }` | Joins client to the workspace room |
| `card:created` | Server &rarr; Room | `{ card }` | Broadcasts newly added card to peers |
| `card:updated` | Server &rarr; Room | `{ card }` | Broadcasts card edits or checklist toggles |
| `card:reordered`| Server &rarr; Room | `{ cardId, newStatus, newOrder }` | Synchronizes drag-and-drop moves |
| `card:deleted` | Server &rarr; Room | `{ cardId }` | Alerts peers to remove card from board |
| `chat:message` | Server &rarr; Room | `{ message }` | Delivers real-time chat message |
| `canvas:stroke` | Server &rarr; Room | `{ stroke }` | Low-latency broadcast of active drawing path |
| `canvas:snapshot`| Server &rarr; Room | `{ snapshotData }`| Synchronizes full canvas state |

---

## 🛡️ Security Architecture

1. **Authentication Middleware Guard (`auth.middleware.js`):**
   Extracts JWTs from either the `Authorization: Bearer <token>` header or `sprintflow_session` HttpOnly cookie. Cryptographically verifies signatures against `JWT_SECRET`.
2. **Password Cryptography (`bcryptjs`):**
   Hashes passwords with **10 salt rounds**. Stored with `select: false` so hashes are never accidentally returned in user queries.
3. **Brute Force Protection (`rateLimiter.js`):**
   Restricts authentication attempts to 20 requests per 15-minute window per IP.
4. **NoSQL Query Injection Prevention (`sanitize.js`):**
   Recursively sanitizes user inputs by stripping forbidden operators (e.g. `$gt`, `$where`, `$regex`).
5. **Helmet Security Suite:**
   Applies `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, and strict Content Security Policies.

---

## 🚢 Deployment (Render)

The backend is configured for deployment on the **Render Cloud Platform**:
- **Environment:** Node.js Web Service
- **Build Command:** `npm install`
- **Start Command:** `npm start`
- **Health Check Path:** `/health`
- **Auto-Deploy:** Enabled on commits to the `main` branch

---

## 📄 License
SprintFlow Backend is released under the **MIT License**.  
© 2026 RB183. All rights reserved.
