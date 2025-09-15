# 💻 SKDF (Starter Kit Desktop-First)

## 📖 Overview

SKDF is a _desktop-first starter kit_ designed for productivity dashboards like _ChunkyAI_.  
The kit focuses on _multi-panel layouts, advanced RBAC, and OAuth integrations_.

---

## 🚀 Features

- _Auth:_ JWT-based (Iteration 1), OAuth providers (Iteration 2).
- _Layout:_ 3-panel desktop shell (left nav, center content, right utility sidebar).
- _Modules:_
  - Profile CRUD
  - Settings + permissions
- _DB:_ MongoDB Atlas (with Postgres Neon option later)
- _Deployment:_ Vercel

---

## 🛠 Tech Stack

- _Framework:_ Next.js + TypeScript
- _UI:_ TailwindCSS + ShadCN UI (dashboard)
- _DB:_ MongoDB Atlas / Postgres Neon
- _Auth:_ NextAuth.js + JWT → OAuth (later)
- _State Mgmt:_ Zustand (later iterations)

---

## 📂 Project Structure

/app /api /auth /profile /settings /dashboard layout.tsx /components SidebarNav.tsx UtilityPanel.tsx /lib mongodb.ts auth.ts

---

## 🛣 Iterations

1. JWT-based auth, 3-panel layout
2. OAuth providers (Google, GitHub, LinkedIn)
3. Granular RBAC (per-feature permissions)
4. Workspace/team management module
5. FastAPI microservices (analytics/logs)

---

## 📦 Deployment

- Environment variables: .env.local
- Deploy on _Vercel_ (optimized for desktop dashboards)

---
