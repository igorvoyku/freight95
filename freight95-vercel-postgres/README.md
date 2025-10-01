# Freight95 — Vercel + Neon (Postgres) Deploy Guide

## 1) Create a Postgres database (Neon)
- Go to https://neon.tech → create a project (Free plan is fine)
- Copy your **connection string** (postgres://...)

## 2) Prepare locally (Windows PowerShell)
```powershell
# install Node.js LTS from https://nodejs.org
node -v
npm -v

# in the project folder:
copy .env.example .env
notepad .env    # paste your Neon DATABASE_URL

npm install
npx prisma migrate deploy
npm run db:seed
npm run dev
```

## 3) Push code to GitHub
```powershell
git init
git add .
git commit -m "Freight95 (Vercel+Postgres)"
git branch -M main
git remote add origin https://github.com/<you>/freight95.git
git push -u origin main
```

## 4) Deploy on Vercel
- Go to https://vercel.com → "New Project" → import your GitHub repo
- **Environment Variables**:
  - `DATABASE_URL` = your Neon connection string
  - `NEXT_PUBLIC_BASE_URL` = your site URL (e.g. https://freight95.vercel.app) — you can add this after first deploy
- Click **Deploy**

After deploy, set `NEXT_PUBLIC_BASE_URL` to your live URL and redeploy.

## Commands for maintenance
- Apply DB schema changes: `npx prisma migrate deploy`
- Seed sample data: `npm run db:seed`
- Start local: `npm run dev`
