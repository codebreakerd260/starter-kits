# 📐Architecture (Next.js Baseline)

## 🌐 Philosophy

- **Next.js** is the **constant core** across all starter kits.
- Databases and services are **pluggable enums** (choices, not defaults):
  - **Database:** MongoDB Atlas **||** Postgres Neon
  - **Services:** Next.js API routes **||** FastAPI microservices
- Kits are specialized **shells** (mobile-first, desktop-first, responsive), built on this same foundation.

---

## 🏗️ Layered Model

### 1. **Core Layer**

- Framework: **Next.js + TypeScript**
- Styling: **TailwindCSS + ShadCN**
- State Mgmt: **Zustand (later iterations)**
- Deployment: **Vercel**

✅ Always present in **SKMF, SKDF, SKRF**

---

### 2. **Database Layer**

- **Atlas (MongoDB)** → flexible schema, rapid prototyping.
- **Neon (Postgres)** → structured schema, relational logic, scalability.

📌 Enum choice: `Atlas || Neon`  
No one is default → pick based on project.

---

### 3. **Services Layer**

- **Next.js API routes** → simplest, monolithic, fullstack-in-one.
- **FastAPI microservices** → modular, scalable, service-oriented.

📌 Enum choice: `Next.js API || FastAPI`  
Transition when projects need **separation of concerns**.

---

### 4. **Kit Layer**

- **SKMF (Mobile-First)**

  - Layout: bottom nav
  - Auth: JWT → OTP
  - DB: `Atlas || Neon`
  - Services: `Next.js API || FastAPI`

- **SKDF (Desktop-First)**

  - Layout: 3-panel dashboard
  - Auth: JWT → OAuth
  - DB: `Atlas || Neon`
  - Services: `Next.js API || FastAPI`

- **SKRF (Responsive)**
  - Layout: adaptive shell (mobile = bottom nav, desktop = sidebars)
  - Auth: JWT → OTP + OAuth
  - DB: `Atlas || Neon`
  - Services: `Next.js API || FastAPI`

---

## 🔄 Iteration Path

### **Iteration 1 → Core Foundation**

- Next.js baseline
- JWT auth
- Profile CRUD + settings
- Baseline layouts per kit

### **Iteration 2 → Auth Variants**

- SKMF → OTP login
- SKDF → OAuth providers
- SKRF → OTP + OAuth

### **Iteration 3 → RBAC**

- Role-based access (admin, member, guest)
- API + UI route guards

### **Iteration 4 → Kit-Specific Modules**

- SKMF → Notifications (mobile UX)
- SKDF → Workspaces/teams (desktop UX)
- SKRF → Collaboration (invite, accept/decline, activity feed)

### **Iteration 5+ → Infrastructure Scale**

- DB shift: `Atlas → Neon` (if needed)
- Services shift: `Next.js API → FastAPI microservices`
- Shared utils extracted into **core packages**

---

## 📦 Deployment Flow

- Dev: local Next.js server (`pnpm dev`)
- Prod: deploy to **Vercel**
- DB connection: Atlas/Neon via `.env.local`
- Optional: attach FastAPI microservices via Railway/Render/Docker

---

## 🗺️ Visual Summary

```

Next.js (core)
├── Atlas || Neon (database choice)
├── API Routes || FastAPI (services choice)
└── SKMF || SKDF || SKRF (kit shells)

```
