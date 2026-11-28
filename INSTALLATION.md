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

- **Render:** see [RENDER_DEPLOYMENT.md](RENDER_DEPLOYMENT.md) and `render.yaml`. Set the same environment variables in the Render dashboard.
- **Vercel:** `vercel.json` and `vercel-server.js` are provided. Set the environment variables in the Vercel project settings.

## Troubleshooting

| Problem | Fix |
|---|---|
| Server won't start | Check that `.env` exists and `npm install --legacy-peer-deps` completed |
| Image extraction or solving fails | Check `GEMINI_API_KEY` / `GROQ_API_KEY`, and whether you hit a daily quota (the server tries several Gemini models in sequence) |
| `npm install` peer dependency errors | Use `--legacy-peer-deps` |
| Extension can't reach the server | Make sure the server is running and the URL in `background.js` matches |
| Premium tokens disappear after restart | Configure Redis; otherwise they are only stored in memory |
