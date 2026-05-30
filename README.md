# MGYZN OS

A static dashboard for tracking daily life scores, gym sessions, habits, income streams, goals, content ideas, workflows, and Obsidian exports.

## Run locally

```bash
npm run start
```

Then open <http://localhost:3000>.

## Deploy on Vercel

This project is now Vercel-ready as a static site. Vercel will serve `index.html` at the root.

### From the Vercel dashboard

1. Push this repo to GitHub.
2. In Vercel, choose **Add New Project** and import the repo.
3. Keep the framework preset as **Other** or **Static**.
4. Leave build/output settings blank; the dashboard is plain HTML/CSS/JS.
5. Deploy.

### From the CLI

```bash
npx vercel
npx vercel --prod
```

> You do **not** need `npx plugins add vercel/vercel-plugin` for this repo. That command is for adding a Codex/Vercel plugin to an agent environment, not for deploying this static dashboard.

## Data notes

The dashboard stores several sections in `localStorage` and attempts to save daily logs to the configured Supabase project from the browser. If Supabase table policies or schema are not configured, local-only features still work, but Supabase saves can fail.
