# 📱 SKMF (Starter Kit Mobile-First)

## 📖 Overview

SKMF is a _mobile-first starter kit_ designed for apps like _SecureGate_ or any other mobile-oriented web applications.  
The kit prioritizes _fast authentication flows, bottom navigation, and minimal UX friction_.

---

## 🚀 Features

- _Auth:_ JWT-based (Iteration 1), OTP login (Iteration 2).
- _Layout:_ Bottom navigation with 4–5 icons, modals/drawers for extra actions.
- _Modules:_
  - Profile CRUD
  - Settings (light/dark mode, permissions)
- _DB:_ MongoDB Atlas
- _Deployment:_ Vercel

---

## 🛠 Tech Stack

- _Framework:_ Next.js + TypeScript
- _UI:_ TailwindCSS + ShadCN UI (minimal)
- _DB:_ MongoDB Atlas
- _Auth:_ NextAuth.js + JWT → OTP (later)
- _State Mgmt:_ Zustand (later iterations)

---

## 📂 Project Structure

/app /api /auth /profile /settings /profile /settings layout.tsx /components BottomNav.tsx MobileHeader.tsx /lib mongodb.ts auth.ts

---

## 🛣 Iterations

1. JWT-based auth, bottom nav layout
2. OTP login flow
3. RBAC roles (admin, member, guest)
4. Notifications (mobile-first toast/snackbar)
5. Modular services integration

---

## 📦 Deployment

- Environment variables: .env.local
- Deploy on _Vercel_ (mobile-optimized build)

---
