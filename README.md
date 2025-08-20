# PulsePost AI

Monorepo for PulsePost AI (frontend: React/Vite/Tailwind v3, backend: FastAPI, DB: Supabase).
- Do **not** commit secrets. Use `.env.example` and repo/hosted secrets.
- Tables: customers, ai_settings, scheduled_posts, revision_requests, audit_log, dashboard_stats, engagement_history, ab_test_results.

## Quick dev
Frontend: `cd frontend && npm i && npm run dev`
Backend:  `cd backend && uvicorn main:app --reload --port 8000`
