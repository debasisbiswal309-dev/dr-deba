# 🚀 Dr. Deba – Deployment Guide

## Project Structure
```
dr-deba/
├── frontend/        ← React app (deploy to Vercel)
│   └── App.jsx
└── backend/         ← Node.js server (deploy to Render)
    ├── server.js
    ├── package.json
    ├── .env.example
    └── .gitignore
```

---

## STEP 1 — Get your Anthropic API Key
1. Go to https://console.anthropic.com
2. Sign up / log in
3. Click "API Keys" → "Create Key"
4. Copy and save it somewhere safe

---

## STEP 2 — Deploy the Backend on Render.com (Free)
1. Go to https://render.com and sign up
2. Click **"New" → "Web Service"**
3. Connect your GitHub repo (upload the backend/ folder)
4. Set these settings:
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
5. Add Environment Variables:
   - `ANTHROPIC_API_KEY` = your key from Step 1
   - `FRONTEND_URL` = your Vercel URL (add after Step 3)
6. Click **Deploy**
7. Copy your Render URL (e.g. https://dr-deba.onrender.com)

---

## STEP 3 — Deploy the Frontend on Vercel (Free)
1. Go to https://vercel.com and sign up
2. Click **"New Project"** → import your GitHub repo (frontend/ folder)
3. Add Environment Variable:
   - `REACT_APP_BACKEND_URL` = your Render URL from Step 2
4. Click **Deploy**
5. Copy your Vercel URL and paste it into Render's FRONTEND_URL variable

---

## STEP 4 — Test It!
- Open your Vercel URL in any browser
- Type a health concern and Dr. Deba should respond!
- Share the URL with anyone 🎉

---

## 💰 Cost Estimate
| Service | Cost |
|---|---|
| Vercel (frontend) | Free |
| Render (backend) | Free (spins down after 15min inactivity) |
| Anthropic API | ~$0.001 per message |

---

## ⚠️ Important Security Rules
- NEVER put your API key in the frontend code
- NEVER commit your .env file to GitHub
- The .gitignore file already excludes .env for you
