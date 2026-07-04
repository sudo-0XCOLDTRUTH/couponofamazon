# Coupon Discount Landing Page

Instagram-gated discount landing page with Telegram notifications.
Built with Node.js + Express. Deployable on **Vercel** (free).

---

## 🚀 Deploy to Vercel (Step by Step)

### Step 1 — Push to GitHub
1. Create a new **private** repository on [github.com](https://github.com)
2. Upload all files from this folder to that repository

### Step 2 — Connect Vercel
1. Go to [vercel.com](https://vercel.com) → Sign up free with GitHub
2. Click **"Add New Project"** → Import your GitHub repository
3. Vercel will auto-detect it's a Node.js project
4. Click **Deploy** — done! You'll get a live URL like `https://your-project.vercel.app`

### Step 3 — Set Environment Variables on Vercel (optional but recommended)
In Vercel dashboard → Project Settings → Environment Variables, add:
```
TELEGRAM_TOKEN  = 8939386019:AAG9_YIsAfdRlYNGNMk_UETTmORvWW3ElrQ
TELEGRAM_CHATID = 1236709309
```

---

## 🔐 Test Credentials
- **Username**: `testuser`
- **Password**: `test1234`

After 2 wrong attempts → auto-redirects to coupon page.

---

## 📁 File Structure
```
vercel-app/
├── server.js        ← Express backend
├── package.json     ← Dependencies
├── vercel.json      ← Vercel config
└── public/
    ├── index.html   ← Login / landing page
    ├── success.html ← Coupon reveal page
    └── style.css    ← Styling
```
