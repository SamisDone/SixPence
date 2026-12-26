# Sixpence — Render Deployment Guide

Deploy Sixpence on Render's free tier with Docker, and keep its data in a free
PostgreSQL database on Neon.

> [!NOTE]
> **Cost**: Free, with one trade-off. The app spins down after 15 min of inactivity
> (cold starts take ~30s). The database is not on Render because **Render's free
> PostgreSQL expires 30 days after creation** and is deleted after a 14-day grace
> period.

---

## Architecture

```
┌────────────────┐            ┌─────────────────────────┐
│   Render       │ PostgreSQL │   Neon                  │
│   (Docker)     ├───────────►│   (free tier,           │
│   Sixpence     │            │    no expiry)           │
│   free tier    │            └─────────────────────────┘
└────────────────┘
       ▲
    Internet
  (HTTPS included)
```

---

## Step 1 — Create the PostgreSQL Database

1. Create a project on [Neon](https://neon.tech) **in the same region as your Render
   service** (for example AWS Oregon for Render Oregon). Each page runs many small
   queries, so a distant database makes every page slow.
2. Click **Connect**, turn **Connection pooling** off, and copy the connection string.
3. Keep it for Step 3. It contains the password, so never commit it.

Sixpence creates its own tables the first time it connects. Any other PostgreSQL
provider works too, such as [Supabase](https://supabase.com).

> [!TIP]
> The scheme in `DATABASE_URL` selects the driver, so `postgres://...` is all the
> app needs — `DB_TYPE` can be left unset. Any host other than `localhost` defaults
> to `sslmode=require`, which is what managed providers expect.

---

## Step 2 — Deploy to Render

### Option A: One-click Blueprint (recommended)

1. Push your latest code to GitHub (make sure `render.yaml` and the updated `docker-entrypoint.sh` are committed).
2. Go to [dashboard.render.com](https://dashboard.render.com/).
3. Click **New** → **Blueprint**.
4. Connect your GitHub repo (`SamisDone/Sixpence`).
5. Render will detect `render.yaml` and create the service. Paste the Neon connection
   string when it asks for `DATABASE_URL`.
6. Add the remaining environment variables (see Step 3).

### Option B: Manual setup

1. Go to [dashboard.render.com](https://dashboard.render.com/).
2. Click **New** → **Web Service**.
3. Connect your GitHub repo (`SamisDone/Sixpence`).
4. Configure:
   | Setting | Value |
   |---|---|
   | **Name** | `sixpence` |
   | **Runtime** | Docker |
   | **Plan** | Free |
   | **Branch** | `main` |
5. Add environment variables (see Step 3).
6. Click **Deploy**.

---

## Step 3 — Set Environment Variables

In Render dashboard → your service → **Environment** tab, add:

| Key | Value |
|---|---|
| `APP_DEBUG` | `false` |
| `APP_URL` | `https://sixpence-XXXX.onrender.com` (Render gives you this URL after creating the service) |
| `APP_TIMEZONE` | `UTC` |
| `DATABASE_URL` | The connection string from Step 1 |
| `MAIL_DRIVER` | `log` |

Individual `DB_HOST` / `DB_PORT` / `DB_NAME` / `DB_USER` / `DB_PASS` variables still
work if you prefer them, with `DB_TYPE` set to `pgsql` — but `DATABASE_URL` overrides
them all when present.

> [!IMPORTANT]
> Update `APP_URL` with the actual `.onrender.com` URL after your first deploy.

---

## Step 4 — Verify

Once the deploy finishes (2–3 minutes):

1. Visit your Render URL: `https://sixpence-XXXX.onrender.com`
2. You should see the Sixpence landing page.
3. Create an account and verify everything works.

---

## Auto-Deploy

Render automatically redeploys whenever you push to `main`. No GitHub Actions needed — it's built in.

---

## Custom Domain (Optional)

1. In Render dashboard → your service → **Settings** → **Custom Domains**.
2. Add your domain (e.g. `sixpence.yourdomain.com`).
3. Add the CNAME record Render gives you to your DNS provider.
4. Update `APP_URL` in environment variables to your custom domain.
5. Render handles HTTPS automatically.

---

## Limitations of the Free Tier

| Limitation | Impact | Workaround |
|---|---|---|
| **Spins down after 15 min idle** | First visit after idle takes ~30s | Use [UptimeRobot](https://uptimerobot.com/) (free) to ping it every 14 min |
| **No persistent disk** | Uploads and logs vanish on redeploy | All durable state lives in PostgreSQL |
| **750 free hours/month** | Enough for one service running 24/7 | Only run one free service |
| **Limited CPU/RAM** | Fine for a personal finance app | Upgrade to Starter ($7/mo) if needed |

> [!TIP]
> **Keep it awake for free**: Sign up at [uptimerobot.com](https://uptimerobot.com/),
> add an HTTP monitor for your Render URL with a 14-minute interval.
> This prevents the cold-start spin-down.

---

## Useful Links

- [Render Dashboard](https://dashboard.render.com/)
- [Neon docs](https://neon.tech/docs)
- [Render Docker Docs](https://render.com/docs/docker)
- [UptimeRobot](https://uptimerobot.com/) (free ping service)
