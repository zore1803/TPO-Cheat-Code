# Installation & Setup Guide

This project has two parts:

1. **Server** (`server.js`): a Node.js/Express API that reads question screenshots and solves them using Gemini (image extraction) and Groq (solving, with Gemini as fallback).
2. **Chrome extension** (`ai-auto-marker-extension/`): captures the page and talks to the server.

## Prerequisites

- Node.js 18 or higher (the Render config uses 18) and npm
- Google Chrome
- A Groq API key: https://console.groq.com
- A Gemini API key: https://aistudio.google.com
- Optional: a Redis instance (for premium tokens), Razorpay keys (payments), a Gmail/SMTP account (emails)

## 1. Server setup

```bash
git clone https://github.com/zore1803/TPO-Cheat-Code.git
cd TPO-Cheat-Code
npm install --legacy-peer-deps
cp .env.example .env      # Windows PowerShell: copy .env.example .env
```

Edit `.env` and fill in your values (see the table below), then start the server:

```bash
npm start        # production
npm run dev      # auto-restart on changes (nodemon)
```

The server listens on `http://localhost:3000` unless `PORT` is set. Opening that URL in a browser should show the landing page.

### Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `GROQ_API_KEY` | Yes | Solver model (Groq) |
| `GEMINI_API_KEY` | Yes | Image extraction and solver fallback (Gemini) |
| `PORT` | No | Server port (default `3000`) |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_USERNAME`, `REDIS_PASSWORD`, `REDIS_TLS` | No | Redis for premium tokens. Without Redis, tokens are kept in memory and lost on restart |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | No | Only needed for the payment endpoints (`/create-order`, `/verify-payment`) |
| `EMAIL_USER`, `EMAIL_PASS` | No | Only needed for emails (`/test-email`, payment receipts). Use an app password for Gmail |

Never commit `.env`. It is git-ignored; only `.env.example` is tracked.

## 2. Chrome extension setup

1. Open `chrome://extensions/`.
2. Turn on **Developer mode** (top right).
3. Click **Load unpacked** and select the `ai-auto-marker-extension` folder.
4. Pin the extension. Capture the current page with `Ctrl+Shift+U`.

If your server is not at `http://localhost:3000`, update the server URL in the extension's `background.js`.

## 3. API overview

| Endpoint | Method | Description |
|---|---|---|
| `/solve-mcqs` | POST | Multipart upload, field name `screenshot` |
| `/solve-mcqs-base64` | POST | JSON body `{ "image": "<base64>" }` |
| `/solve-mcqs-base64-Gemini` | POST | Same as above, Gemini-based flow |
| `/admin/token-model`, `/admin/add-premium-token`, `/admin/token-model/:token` | POST/GET | Manage premium tokens |
| `/create-order`, `/verify-payment` | POST | Razorpay payments |
| `/getlogs/:token` | GET | Usage logs for a token |

Premium tokens are sent in the `premium-token` request header.

Example:

```bash
curl -X POST http://localhost:3000/solve-mcqs-base64 \
  -H "Content-Type: application/json" \
  -d '{"image":"<base64-image>"}'
```

## 4. Deployment

Deploying is a two-step flow: push the code to GitHub, then connect the repo to a host (Vercel or Render).

### Step 1: Push the code to GitHub

1. Make sure `.env` is **not** committed (it is listed in `.gitignore`). Check with `git status`; it should not appear.
2. Create an empty repository on https://github.com/new (no README).
3. Push your code:
   ```bash
   git init                      # skip if already a git repo
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
4. Later updates: `git add . && git commit -m "message" && git push`. Vercel and Render redeploy automatically on every push to `main`.

### Step 2a: Deploy on Vercel

The repo already has `vercel.json`, which routes all requests to `vercel-server.js`.

1. Sign in at https://vercel.com with your GitHub account.
2. Click **Add New... > Project** and import your GitHub repo.
3. Leave the framework preset as **Other**. No build command or output directory is needed.
4. Open **Environment Variables** and add your values (copy them from your local `.env`):
   - Required: `GROQ_API_KEY`, `GEMINI_API_KEY`
   - Optional: `REDIS_HOST`, `REDIS_PORT`, `REDIS_USERNAME`, `REDIS_PASSWORD`, `REDIS_TLS`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `EMAIL_USER`, `EMAIL_PASS`
5. Click **Deploy**. When it finishes you get a URL like `https://your-project.vercel.app`.
6. Test it by opening the URL, or with the curl example above using the Vercel URL.
7. Point the Chrome extension at the new URL (update the server URL in `background.js`) and reload the extension.

Notes:
- Vercel functions are serverless: files saved to disk are temporary and there is a request time limit, so slow image processing can time out on the free plan.
- Use Redis if you need premium tokens to persist, because in-memory data is lost between invocations.
- After changing environment variables, redeploy (**Deployments > ... > Redeploy**) so they take effect.

### Step 2b: Deploy on Render (alternative)

1. Sign in at https://render.com and click **New > Web Service**, then connect your GitHub repo.
2. Render reads `render.yaml`. If you set it up manually, use:
   - Build command: `npm install --legacy-peer-deps`
   - Start command: `npm start`
   - Node version: 18
3. Add the same environment variables in the **Environment** tab, plus `RENDER_UPLOAD_DIR=/tmp/uploads`.
4. Click **Create Web Service**. You get a URL like `https://your-service.onrender.com`.
5. See [RENDER_DEPLOYMENT.md](RENDER_DEPLOYMENT.md) for more details. Free Render services sleep when idle, so the first request after a pause is slow.

### Step 3: Verify the deployment

- Open the deployed URL; the landing page should load.
- Send a test request to `/solve-mcqs-base64` and check you get an answer.
- If it fails, check the logs (Vercel: **Deployments > Logs**; Render: **Logs** tab) for missing environment variables or API quota errors.

## Troubleshooting

| Problem | Fix |
|---|---|
| Server won't start | Check that `.env` exists and `npm install --legacy-peer-deps` completed |
| Image extraction or solving fails | Check `GEMINI_API_KEY` / `GROQ_API_KEY`, and whether you hit a daily quota (the server tries several Gemini models in sequence) |
| `npm install` peer dependency errors | Use `--legacy-peer-deps` |
| Extension can't reach the server | Make sure the server is running and the URL in `background.js` matches |
| Premium tokens disappear after restart | Configure Redis; otherwise they are only stored in memory |
