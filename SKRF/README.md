# 🔀 SKRF (Starter Kit Responsive)

## 📖 Overview

SKRF is a _responsive starter kit_ designed for apps that need to adapt seamlessly across devices, like event & team management platforms.  
It’s the _bridge kit_ that mixes mobile-first + desktop-first patterns and experiments with _pluggable modules_.

---

## 🚀 Features

- _Auth:_ JWT-based (Iteration 1), supports both OTP + OAuth (Iteration 2).
- _Layout:_ Responsive (bottom nav for small screens, collapsible sidebars for desktop).
- _Modules:_
  - Profile CRUD
  - Settings + permissions
  - Collaboration (invite, accept/decline, activity history)
- _DB:_ MongoDB Atlas (with Postgres Neon option later)
- _Deployment:_ Vercel

---

## 🛠 Tech Stack

- _Framework:_ Next.js + TypeScript
- _UI:_ TailwindCSS + ShadCN UI (adaptive)
- _DB:_ MongoDB Atlas / Postgres Neon
- _Auth:_ NextAuth.js + JWT → OTP & OAuth
- _State Mgmt:_ Zustand (modular states)
- _Microservices:_ FastAPI (collaboration, notifications)

---

## 📂 Project Structure

/app /api /auth /profile /settings /collab /events /teams layout.tsx /components BottomNav.tsx SidebarNav.tsx ResponsiveShell.tsx /lib mongodb.ts auth.ts

---

## 🛣 Iterations

1. JWT-based auth, responsive layout
2. OTP + OAuth auth flows
3. Collaboration module (search, invite/accept/decline, activity log)
4. Notifications + activity feed
5. Modular FastAPI services integration

---

## 📦 Deployment

- Environment variables: .env.local
- Deploy on _Vercel_ (mobile + desktop optimized build)

---
