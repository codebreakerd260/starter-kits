# Starter Kits (Umbrella Repository)

## 📖 Overview

This repository serves as a **hub** for three specialized starter kits:

- **SKMF (Starter Kit Mobile-First)** → optimized for mobile-first apps.
- **SKDF (Starter Kit Desktop-First)** → optimized for productivity dashboards.
- **SKRF (Starter Kit Responsive)** → hybrid approach with responsive layouts and modular services.

Each kit starts from a **common baseline** (JWT auth, profile CRUD, settings) and diverges into unique strengths based on the use case.

---

## 🧩 Kits Overview

### 📱 SKMF → _Mobile-First_

- Focus: fast auth flows, bottom navigation, mobile-friendly UX.
- Auth: JWT → OTP login.
- Ideal for: SecureGate or similar mobile-first web apps.  
  👉 [Go to SKMF](./SKMF/README.md)

---

### 💻 SKDF → _Desktop-First_

- Focus: 3-panel layout, advanced RBAC, OAuth integrations.
- Auth: JWT → OAuth providers.
- Ideal for: ChunkyAI or productivity-style dashboards.  
  👉 [Go to SKDF](./SKDF/README.md)

---

### 🔀 SKRF → _Responsive_

- Focus: adaptive UI (mobile + desktop), collaboration modules.
- Auth: JWT → OTP & OAuth.
- Ideal for: event & team management apps, hybrid projects.  
  👉 [Go to SKRF](./SKRF/README.md)

---

## 🛣️ Iteration Roadmap

All kits evolve iteratively:

1. **Iteration 1** → Common core (JWT auth, profile CRUD, settings, baseline layouts).
2. **Iteration 2** → Auth diversification (OTP for SKMF, OAuth for SKDF, both for SKRF).
3. **Iteration 3** → RBAC (role-based access control).
4. **Iteration 4+** → Kit-specific extras (notifications, collaboration, workspaces).
5. **Iteration 6+** → Infra scaling (Zustand, ShadCN, Postgres/Neon, FastAPI microservices).

---

## 🛠️ Tech Stack (Shared Baseline)

- **Framework:** Next.js + TypeScript
- **UI:** TailwindCSS + ShadCN UI
- **DB:** MongoDB Atlas (Postgres Neon later)
- **Auth:** NextAuth.js + JWT (core)
- **State Mgmt:** Zustand (later)
- **Microservices:** FastAPI (later)
- **Deployments:** Vercel

---

## 📦 Repo Structure

```

/starter-kits
/SKMF   -> Mobile-first starter kit
/SKDF   -> Desktop-first starter kit
/SKRF   -> Responsive starter kit
/docs   -> Shared documentation, architecture notes
README.md (this file)

```

---

## 📌 Notes

- All kits share a **common foundation** but diverge by UX philosophy.
- Each kit can evolve independently but still plug into the same **MVP toolkit vision**.
- Future: extract common utilities (auth, db, config) into a shared package for DRY code.

---

```

---
```
