# Sianap — Deployment Guide

## What you get
A full AI community app. Users sign up → post → everyone sees posts in real-time.
Notifications fire when anyone posts, likes, or comments.

---

## Step 1 — Set up Firebase (5 minutes)

1. Go to **https://console.firebase.google.com**
2. Click **Create a project** → name it `sianap-community` → Continue
3. On the left sidebar: **Build → Realtime Database**
4. Click **Create Database** → choose a region → select **Start in test mode** → Enable
5. On the left sidebar: **Project Overview** → click the **`</>`** (Web) icon
6. Register app name: `sianap-web` → click **Register app**
7. Copy the `firebaseConfig` object — it looks like:
   ```js
   const firebaseConfig = {
     apiKey: "AIzaSy...",
     authDomain: "sianap-community.firebaseapp.com",
     databaseURL: "https://sianap-community-default-rtdb.firebaseio.com",
     ...
   };
   ```

8. Open `index.html` in a text editor
9. Find this block near the top of the `<script>` tag:
   ```js
   const FIREBASE_CONFIG = {
     apiKey: "PASTE_apiKey_HERE",
     ...
   ```
10. Replace each `PASTE_..._HERE` value with your real values from step 7
11. Save the file

---

## Step 2 — Deploy to Vercel (2 minutes)

### Option A — Vercel CLI (recommended)
```bash
npm install -g vercel
cd sianap_deploy
vercel
```
Follow prompts → your app is live at `https://your-app.vercel.app`

### Option B — Vercel Dashboard (no code)
1. Go to **https://vercel.com** → Sign up / Log in
2. Click **Add New → Project**
3. Click **Upload** (drag & drop the `sianap_deploy` folder)
4. Click **Deploy**
5. Done — you get a live URL instantly

---

## Step 3 — Firebase Security Rules (important before sharing)

In Firebase Console → Realtime Database → Rules, paste:

```json
{
  "rules": {
    "sianap": {
      "snp_users": {
        ".read": true,
        ".write": true
      },
      "snp_posts": {
        ".read": true,
        ".write": true
      },
      "snp_likes": {
        ".read": true,
        ".write": true
      },
      "snp_comments": {
        ".read": true,
        ".write": true
      },
      "snp_meetups": {
        ".read": true,
        ".write": true
      },
      "$notifKey": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```

Click **Publish**.

---

## How it works for your 10 users

| Action | Result |
|--------|--------|
| User signs up | Account saved to Firebase instantly |
| User posts | Post appears on everyone's feed in ~1 second |
| User likes/comments | All users see the update |
| New post by anyone | Notification sent to all users |
| Like on your post | You get a notification |
| Comment on your post | You get a notification |

The feed starts **completely empty** — only real user posts appear.

---

## Files in this folder

```
sianap_deploy/
├── index.html     ← The complete app (paste Firebase config here)
├── vercel.json    ← Vercel routing config
└── SETUP.md       ← This guide
```
