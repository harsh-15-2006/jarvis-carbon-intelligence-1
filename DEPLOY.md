# Deploying J.A.R.V.I.S. (Render backend + Vercel frontend)

The backend (FastAPI) goes on **Render**, and the frontend (React + Vite) goes on **Vercel**.
Both are free and deploy from this GitHub repo. Each push to `main` redeploys automatically.

```
Browser ──> Vercel (frontend/)  ──VITE_API_BASE_URL──>  Render (backend/)  ──> Supabase Postgres (optional)
```

## 0. Before you start

- Push this repo, including `render.yaml` and `frontend/vercel.json`, to GitHub.
- **Database:** the Supabase project in `backend/.env` no longer answers (the server says
  "tenant/user not found", so it was probably paused or deleted). You have two options:
  - **Quick demo:** leave `DATABASE_URL` blank. The app uses SQLite. Render's free disk is
    wiped on every redeploy or restart, so accounts and data reset each time.
  - **Persistent:** create a new free Supabase project. Run `supabase/migrations/0001_init.sql`
    and then `0002_...sql` in its SQL editor. Copy the **Session pooler** connection string
    (Project Settings → Database). Change its prefix to `postgresql+psycopg://`.

## 1. Backend on Render

1. Sign in at render.com with GitHub, then choose **New → Blueprint**.
2. Pick this repo. Render reads `render.yaml` and creates the `jarvis-carbon-api` web service.
3. Render asks for the values marked secret. Fill in:
   | Key | Value |
   |---|---|
   | `CORS_ORIGINS` | your Vercel URL from step 2. Put `http://localhost:5173` for now and change it later |
   | `DATABASE_URL` | blank (SQLite) or your new Supabase string |
   | `ADMIN_SETUP_KEY` | any long random text; it lets you create the first admin |
   | `CLIMATIQ_API_KEY` | your key, or blank (the app runs in Demo Mode) |
   | `GEMINI_API_KEY` | your key, or blank. Set `GEMINI_ENABLED=true` only if you add one |

   `JWT_SECRET` is generated automatically.
4. Click **Apply** and wait for the build (installing OR-Tools takes a few minutes).
5. Open `https://<your-service>.onrender.com/api/health`. You should see `"status":"ok"`.

> The free plan sleeps after about 15 minutes idle, and the first request after that takes about 1 minute.
> Before a demo or interview, open `/api/health` once to wake it up.

## 2. Frontend on Vercel

1. Sign in at vercel.com with GitHub, then choose **Add New → Project** and import this repo.
2. Set **Root Directory** to `frontend`. Vercel detects Vite, and `vercel.json` handles the rest.
3. Under **Environment Variables**, add
   `VITE_API_BASE_URL = https://<your-service>.onrender.com` (no trailing slash, no `/api`).
4. Click **Deploy**. You get a URL such as `https://jarvis-carbon.vercel.app`.

`VITE_` values are baked in when Vercel builds. If you change the variable, redeploy.

## 3. Connect the two

1. On Render, go to **Environment**, set `CORS_ORIGINS` to your exact Vercel URL, and save (it redeploys).
2. Open the Vercel URL, register, and run the demo flow.
3. If the browser console shows a **CORS error**, the origin in `CORS_ORIGINS` doesn't exactly match
   the Vercel URL (check https, and no trailing slash).

## 4. Put it on your resume

Add the Vercel URL as a **Live demo** link next to the GitHub link.
