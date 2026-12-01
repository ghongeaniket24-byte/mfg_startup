# Plantline Ops

A manufacturing plant operations workspace in a single HTML file. Track work centers, load and utilization, pipeline by stage, work orders, and forecast vs. actual shipped — with sign-in, roles, and usage stats built in.

**Live demo: https://mfgstartup.vercel.app** (sign-in required)

## What it does

- **Work centers & load** — load on all work centers, utilization heat map, hours by week.
- **Pipeline by stage** — see where work sits and what needs a decision.
- **Work orders** — open tasks, recent changes, and the next 12 weeks.
- **Forecast vs. actual** — forecast and actual shipped, side by side.
- **Roles & access** — viewer, admin, and super-admin roles, enforced by the database.
- **Sign-in** — Supabase Auth: password for administrators, magic link for viewers.
- **Usage tracking** — page views and clicks persisted to Supabase and shown per user in the Admin usage tab.

## Run locally

Single-file static app — `index.html` is the whole thing. Open it directly in a browser, or serve it:

```bash
npx serve .
```

Without a Supabase config it runs in **demo mode** with sample data and demo accounts. To connect your own Supabase project, set this before the app boots:

```html
<script>window.PLANTLINE={url:'https://YOUR-PROJECT.supabase.co',key:'YOUR-ANON-KEY'};</script>
```

## Tech stack

- Single-file static HTML + CSS + vanilla JavaScript (no build step, no framework)
- Supabase (Auth + Postgres) for sign-in, roles, and usage events
- Vercel for hosting (auto-deploy on push to `main`)

## Deploy

Deployed via Vercel, connected to this GitHub repo for auto-deploy on push to `main`. Live at https://mfgstartup.vercel.app.
