# Deploying GO PARCEL

This is a Node server (not a static site), so it needs a host that runs Node:
Render, Railway, Fly.io or any VPS. Cloudflare Pages, Netlify, Vercel and GitHub Pages will not run it.

## Render (fastest)
1. Push this folder to a GitHub repo.
2. Render dashboard > New > Blueprint > pick the repo. It reads `render.yaml`.
3. Open the URL Render gives you. `/healthz` should say `ok`.

## Railway / Fly.io / any Docker host
Use the `Dockerfile`. Set the variables from `.env.example`, attach a volume, and set `DATA_DIR` to its mount path.

## Before real users
- Data is a JSON file. Without a persistent disk it is wiped on every restart or deploy.
- Remove `DEMO_OTP` and set `SMS_PROVIDER` (see auth.js) so codes go by SMS.
- Keep `APP_SECRET` and `ADMIN_KEY` secret. Serve over HTTPS only.
