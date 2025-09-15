# 🌐 Starter Kits (Next.js Baseline)

## 📖 Overview

All starter kits in this repo are built with **Next.js + TypeScript** as the baseline.  
Other technologies are **pluggable choices**, not defaults:

- **Database** → MongoDB Atlas **||** Postgres Neon
- **Services** → Monolithic Next.js APIs **||** Microservices (FastAPI)

This keeps the core predictable while letting each kit evolve based on its **form factor** (mobile-first, desktop-first, responsive).

---

## 🧩 Kits Overview

### 📱 SKMF → _Mobile-First_

- **Layout:** bottom nav + modal/drawer actions
- **Auth:** JWT → OTP login (Iteration 2)
- **Use case:** apps like SecureGate  
  👉 [Go to SKMF](./SKMF/README.md)

---

### 💻 SKDF → _Desktop-First_

- **Layout:** 3-panel dashboard shell (nav, content, utility)
- **Auth:** JWT → OAuth providers (Iteration 2)
- **Use case:** apps like ChunkyAI  
  👉 [Go to SKDF](./SKDF/README.md)

---

### 🔀 SKRF → _Responsive_

- **Layout:** adaptive → bottom nav (mobile), sidebars (desktop)
- **Auth:** JWT → OTP + OAuth
- **Modules:** collaboration (invite, accept/decline, activity log)
- **Use case:** event & team management apps  
  👉 [Go to SKRF](./SKRF/README.md)

---

## ⚙️ Core Philosophy

Every kit has:

- **Baseline:** Next.js + TypeScript + TailwindCSS + ShadCN
- **Auth:** JWT in Iteration 1 → expands per kit (OTP, OAuth)
- **Profile:** CRUD endpoints + UI
- **Settings:** preferences + RBAC-ready

**Optional weights (enum-like choices):**

- **DB:** `Atlas || Neon`
- **Services:** `Next.js API Routes || FastAPI`

---

## 🛣️ Iteration Roadmap

1. **Iteration 1** → Common core (JWT, profile CRUD, settings, baseline layouts)
2. **Iteration 2** → Auth variations
   - SKMF → OTP
   - SKDF → OAuth
   - SKRF → both
3. **Iteration 3** → RBAC + protected routes
4. **Iteration 4** → Kit-specific modules (collab, notifications, teams)
5. **Iteration 6+** → Scale infra (`Neon`, `FastAPI microservices`)

---

## 📂 Repo Structure

```

/starter-kits
/SKMF -> Mobile-first starter kit (Next.js baseline)
/SKDF -> Desktop-first starter kit (Next.js baseline)
/SKRF -> Responsive starter kit (Next.js baseline)
/docs -> Shared documentation, architecture notes
README.md (this file)

```

---

## 📦 Deployment

- **Platform:** Vercel (1-click deploy, optimal for Next.js)
- **Config:** `.env.local` with DB + auth secrets
- **Scalability:** extract core into reusable packages when moving toward MVP
