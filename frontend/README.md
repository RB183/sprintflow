# ⚡ SprintFlow Frontend — Single Page Application (SPA)

> High-performance agile project management, real-time collaborative whiteboard, and team chat client built with **React 19**, **Vite 8**, **Tailwind CSS v4**, and **Socket.io**.

[![Live Application](https://img.shields.io/badge/Vercel-Live%20Deployment-black?style=for-the-badge&logo=vercel&logoColor=white)](https://sprintflow-two.vercel.app/)
[![React Version](https://img.shields.io/badge/React-19.2.8-61dafb?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Build Tool](https://img.shields.io/badge/Vite-8.3.0-646cff?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Styling](https://img.shields.io/badge/Tailwind_CSS-v4.3-38bdf8?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

---

## 🌐 Live Production Deployment

- **Production URL:** [https://sprintflow-two.vercel.app/](https://sprintflow-two.vercel.app/)
- **Hosting Platform:** Vercel Global Edge Network
- **Production Build:** Single-Page Application (SPA) with automated rewrites to `/index.html`

---

## 🌟 Key Modules & Capabilities

- 📋 **Hacker Kanban Board:** Accessible, drag-and-drop vertical and horizontal card movements powered by `@hello-pangea/dnd`. Supports priority tags, subtask checklists with progress indicators, threaded comments, and instant search/filtering.
- 🎨 **Live Collaborative Whiteboard (Canvas):** High-speed HTML5 2D Canvas engine for system architecture sketches, flowcharts, server/database vector nodes, and connectors. Features auto-save snapshots and instant PNG export.
- 💬 **Real-Time Team Chat:** WhatsApp-style team communication stream scoped to workspaces and channels (`#general`, `#engineering`). Features live typing indicators, peer online presence dots, and sender-aware chat bubbles.
- 🏢 **Multi-Tenant Spaces Switcher:** Create, switch, and manage team workspaces with role-based permissions (*Admin* vs *Member*), member rosters, and invite links.
- 👤 **Personal Workspace:** Aggregated cross-organizational personal feed displaying all cards assigned to the current user with single-click status progression.
- 🗺️ **Sprint Roadmap Timeline:** Visual epic milestones, execution timelines, and deliverable checklists.
- 🌗 **Adaptive Theming:** Zero-flicker light and dark mode toggles with high-contrast accessibility compliance.
- 🔐 **Dual Authentication:** Native email/password authentication alongside seamless Google OAuth 2.0 Single Sign-On via Firebase.

---

## 🛠️ Technology Stack & Dependencies

| Technology | Version | Purpose |
| :--- | :--- | :--- |
| **React** | `^19.2.8` | Core UI library using concurrent rendering & modern hooks |
| **Vite** | `^8.3.0` | Ultra-fast HMR build tool and Rollup bundler |
| **Tailwind CSS** | `^4.3.3` | Utility-first CSS styling using native CSS custom properties |
| **@hello-pangea/dnd** | `^18.0.1` | Touch- and keyboard-accessible physics drag-and-drop |
| **Lucide React** | `^1.46.0` | Clean, lightweight SVG icon suite |
| **Socket.io Client** | `^4.8.4` | Low-latency bidirectional WebSocket communication |
| **Axios** | Native fetch / API layer | Promise-based HTTP client with Bearer auth interceptors |
| **Firebase SDK** | `^12.19.0` | Google OAuth Single Sign-On integration |
| **Canvas Confetti** | `^1.9.4` | Micro-interaction celebrations on sprint/task completion |
| **Oxlint** | `^1.81.0` | Fast Rust-based JavaScript and JSX linter |

---

## 📁 Source Code & Directory Layout

```
frontend/
├── index.html                   # HTML5 entrypoint & Google Fonts preloads
├── package.json                 # Scripts, dependencies & engine constraints (Node 20+)
├── vite.config.js               # Vite build settings & Tailwind plugin
├── public/                      # Static web assets and icons
└── src/
    ├── main.jsx                 # React DOM root mounting
    ├── App.jsx                  # Main routing shell, navigation, and view switcher
    ├── App.css                  # Core layout animations and keyframes
    ├── index.css                # Tailwind CSS v4 directives & light/dark theme variables
    ├── components/
    │   ├── auth/                # AuthModal (Google SSO & Email/Password form)
    │   ├── board/               # HackerKanbanBoard, CardDetailModal, TaskFilters
    │   ├── canvas/              # WhiteboardCanvas, ToolPalette, NodeConnectors
    │   ├── chat/                # TeamChat, ChannelList, MessageItem, RosterModal
    │   ├── common/              # Navbar, Sidebar, Modal, ConfirmDialog, Badges
    │   ├── landing/             # Public landing page with features & workflows
    │   ├── personal/            # PersonalWorkspace aggregated task stream
    │   ├── roadmap/             # HackerRoadmap, MilestoneEpics, SprintCapacity
    │   └── team/                # TeamSpaceHeader, SpaceMembersModal, InviteModal
    ├── context/
    │   ├── AppContext.jsx       # Master global state, Socket listeners & space scoping
    │   ├── AuthContext.jsx      # Authentication session & user state
    │   ├── BoardContext.jsx     # Kanban column states, filtering & sorting logic
    │   ├── HackerContext.jsx    # Terminal aesthetics and command palette state
    │   ├── ThemeContext.jsx     # Light / Dark mode persistent theme toggle
    │   └── ToastContext.jsx     # Non-blocking animated toast notification alerts
    ├── services/
    │   ├── api.js               # Axios HTTP instance with JWT authorization headers
    │   ├── socketService.js     # Socket.io lifecycle, room subscriptions & event mesh
    │   └── cardFactory.js       # Dynamic task generators & status mapping
    └── data/                    # Initial fallback fixtures and default templates
```

---

## 🚀 Setup & Execution Instructions

### 1. Prerequisites
- **Node.js:** `v20.0.0` or higher (`< 23.0.0`)
- **npm:** `v10.0.0` or higher

Check your installed versions:
```bash
node -v
npm -v
```

---

### 2. Environment Variables Configuration

Create a `.env` file in the `frontend/` directory:

```bash
# In frontend/.env
# Point to local backend during development:
VITE_API_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000

# Or point to the live cloud backend:
# VITE_API_URL=https://sprintflow-backend-knol.onrender.com/api
# VITE_SOCKET_URL=https://sprintflow-backend-knol.onrender.com
```

| Variable | Description | Default (Local) |
| :--- | :--- | :--- |
| `VITE_API_URL` | Base URL for REST API endpoints (`/api`) | `http://localhost:5000/api` |
| `VITE_SOCKET_URL` | Base host for the real-time Socket.io server | `http://localhost:5000` |

---

### 3. Installation

From the `frontend/` directory:
```bash
npm install
```

---

### 4. Running the Development Server

Start the local Vite development server with Hot Module Replacement (HMR):
```bash
npm run dev
```

The application will be accessible at:
👉 **`http://localhost:5173`**

---

### 5. Production Build & Preview

Compile and minify the React application for production deployment:
```bash
# Generate optimized production bundle in frontend/dist/
npm run build

# Preview the production build locally
npm run preview
```

---

### 6. Linting & Code Quality

Run the high-speed Oxlint linter:
```bash
npm run lint
```

---

## 🔄 State Management & Architecture

### Global Application Context (`AppContext.jsx`)
SprintFlow uses a centralized React Context architecture that eliminates unnecessary prop-drilling:
- **`currentOrg` / `currentOrgIdStr`:** Controls the active tenant space. When switching spaces, channels and cards update immediately.
- **`channels` & `chatMessages`:** Dynamically scoped by organization ID (e.g. `<orgId>_general`) so messages never overlap across different spaces.
- **`optimisticUpdate`:** When moving cards or checking acceptance criteria, the UI updates local state immediately before the network request finishes. If the server request fails, state rolls back automatically.

### Real-Time Socket Integration (`socketService.js`)
- Initializes a single persistent WebSocket connection to the backend.
- Automatically joins tenant rooms:
  ```javascript
  socket.emit('space:join', { spaceId: activeOrgId });
  ```
- Subscribes to events:
  - `card:created`, `card:updated`, `card:deleted`, `card:reordered`
  - `chat:message`, `chat:typing`
  - `canvas:stroke`, `canvas:snapshot`
  - `user:presence`

---

## 🚢 Deployment (Vercel)

The frontend is configured for zero-configuration deployments on Vercel via [vercel.json](file:///c:/Users/comp/OneDrive/Desktop/kanban-app/vercel.json):

```json
{
  "buildCommand": "npm run build --prefix frontend",
  "outputDirectory": "frontend/dist",
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

Whenever commits are pushed to the `main` branch, Vercel automatically builds and promotes the deployment.

---

## 📄 License
SprintFlow Frontend is released under the **MIT License**.  
© 2026 RB183. All rights reserved.
