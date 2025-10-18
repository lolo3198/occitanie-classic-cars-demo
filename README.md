# Occitanie Classic Cars — Demo Repo

This archive contains a minimal, ready-to-push skeleton for **Occitanie Classic Cars** (French-only demo).
It includes:
- `frontend/` — React + Vite minimal app (Tailwind placeholder), displays logo and homepage.
- `backend/` — Node.js + TypeScript + Express skeleton with Prisma schema and Socket.IO stub.
- `assets/logo.pdf` — the logo you uploaded.

What I will not do automatically: push to your GitHub account or trigger deployments. Follow the steps below to deploy automatically using your GitHub account **lolo3198**.

## Quick setup (recommended)

1. Unzip and inspect files locally.
2. Create a new repository on GitHub (e.g. `occitanie-classic-cars-demo`) under your account **lolo3198**.
3. Push this code to that repository:
```bash
git init
git add .
git commit -m "Initial Occitanie Classic Cars demo"
git branch -M main
git remote add origin https://github.com/lolo3198/occitanie-classic-cars-demo.git
git push -u origin main
```

## Automatic deployment (Vercel for frontend, Render for backend)
- Connect Vercel to your GitHub account and import the `frontend/` folder as a new project — Vercel will auto-deploy on each push.
- Connect Render (or Railway) to your GitHub account and create a web service from `backend/` — set environment variables (see `backend/.env.example`).
- Create a Neon/Postgres DB and set `DATABASE_URL` in Render secrets.
- In Stripe Dashboard (test mode), get `STRIPE_SECRET` and `STRIPE_WEBHOOK_SECRET` and add to Render secrets.
- In Vercel, set `VITE_API_URL` to the backend URL from Render.

## Local dev with Docker (optional)
A docker-compose is included for local DB + backend if you prefer local testing.

---

Bonne continuation — si tu veux, je peux générer les commandes GitHub Actions pour CI/CD et préparer le dépôt directement au format prêt à import via l’API GitHub (je ne peux pas faire le push à ta place sans accès).