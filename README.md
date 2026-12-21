# TECH SQUID — Real-Time Multiplayer Technical Quiz Arena

A zero-backend, GitHub Pages–ready technical quiz arena built for **15–30+ simultaneous players/teams** with **separate Admin & Participant portals**, dark futuristic cyber-arena UI, live question progress matrix, anti-cheat tab-switch detection, and **Firebase Realtime Database** with Admin-only security rules.

---

## Separate Portals (Admin vs Participants)

| Portal | File | URL on GitHub Pages | Purpose |
| :--- | :--- | :--- | :--- |
| **Participants** | `index.html` | `https://<username>.github.io/<repo>/` | Enter 6-digit PIN → Team/Player registration → Lobby → Live Quiz → Results |
| **Admin Control Center** | `admin.html` | `https://<username>.github.io/<repo>/admin.html` | Exclusive host dashboard: Overview, 4 Rooms, Question Bank, Live Control Matrix, Kick/Force-Finish, Leaderboard, CSV Export |

> **All game control belongs strictly to the Admin:**
> - Players cannot start the quiz until Admin clicks **Start Game**.
> - Admin can **Pause / Resume**, **Next Question**, **End Game**, **Lock / Open**, **Reset**, **Kick**, or **Force Finish** any player/team live.
> - Admin can toggle **Pacing Mode** per room:
>   - **Self-Paced**: Teams progress through Q1–Q10 after Start (lights up the Live Progress Matrix with Green/Red/Yellow cells simultaneously). Clicking **Next Question** still pushes slower teams forward!
>   - **Admin-Gated**: Every team stays locked on the same question until Admin clicks **Next Question**.

---

## 4 Pre-Loaded Rooms & 40 Technical Questions

| Room | Arena Name | Default PIN | Difficulty | Mode | Timer | Questions |
| :---: | :--- | :---: | :--- | :--- | :---: | :---: |
| 1 | Networking Arena | `482913` | Medium | Team (2/team) | 30s | 10 |
| 2 | Cyber Defense Lab | `735104` | Medium-Hard | Team (2/team) | 45s | 10 |
| 3 | Cyber Forensics Vault | `916420` | Hard | Team (2/team) | 45s | 10 |
| 4 | Red Team / Hardcore Arena | `604815` | Very Hard | Team (2/team) | 45s | 10 |

All 40 questions are hardcoded in `js/data.js`, and Admins can also edit any question live from the **Question Bank** tab.

---

## Step 1: Test Locally (Zero Setup — Demo Sync Mode)

Before even adding Firebase keys, TECH SQUID automatically runs in **Local Demo Sync Mode** (`BroadcastChannel` + `localStorage`):

1. Serve the `tech-squid` folder with any static server (e.g., VS Code **Live Server**, or `npx serve .`, or `python -m http.server 8000`).
   > Note: ES modules (`type="module"`) require `http://localhost` (not double-clicking `file://`).
2. Open `http://localhost:8000/admin.html` in Tab 1 → Sign in with default password **`admin123`**.
3. Open `http://localhost:8000/index.html` in Tab 2 (or click **Open Player View ↗** in the Admin sidebar).
4. Enter PIN `482913`, register a team, then click **Start Game** in Admin to watch real-time syncing!

---

## Step 2: Setup Free Firebase Realtime Database (Cross-Device Multiplayer)

1. Go to [Firebase Console](https://console.firebase.google.com/) → **Create a project**.
2. Go to **Build → Realtime Database → Create Database** (pick a region near you, e.g., `asia-southeast1` or `us-central1`).
3. Click the **Web (`</>`)** icon in **Project Settings** → Register app → Copy the `firebaseConfig` values.
4. Open [`js/firebase-config.js`](./js/firebase-config.js) and paste your keys into `FIREBASE_CONFIG`:
   ```js
   export const FIREBASE_CONFIG = {
     apiKey: "AIzaSy...",
     authDomain: "your-app.firebaseapp.com",
     databaseURL: "https://your-app-default-rtdb.firebaseio.com",
     projectId: "your-app",
     storageBucket: "your-app.appspot.com",
     messagingSenderId: "1234567890",
     appId: "1:1234567890:web:abcdef"
   };
   ```
5. **Change the Admin Password** in `js/firebase-config.js` (`defaultPin`).

### Recommended: Strict Server-Enforced Admin-Only Control

To make sure **nobody else** can modify room state, start/end games, or kick players even using browser DevTools:

1. In Firebase Console → **Build → Authentication → Sign-in method** → Enable **Email/Password**.
2. Go to **Users** → **Add User** → create your Admin account (e.g. `admin@techsquid.app`) and copy its **UID**.
3. In **Realtime Database → Data**, add this node manually:
   ```json
   {
     "admins": {
       "PASTE_YOUR_ADMIN_UID_HERE": true
     }
   }
   ```
4. In **Realtime Database → Rules**, replace everything with the contents of [`database.rules.json`](./database.rules.json) and click **Publish**.
5. In `js/firebase-config.js`, set:
   ```js
   requireFirebaseAuth: true
   ```
Now **only** your authenticated Admin UID can write to `config`, `control`, `flags` (kick/force-finish), and `questionBank`!

---

## Step 3: Deploy to GitHub Pages (Zero Build Errors!)

This repository uses pure HTML/CSS/ES-modules with **no npm build step** — so GitHub Pages deploys cleanly every time.

1. Create a new repository on GitHub (e.g. `tech-squid`).
2. Upload all files inside the `tech-squid` folder (including `.nojekyll`, `index.html`, `admin.html`, `404.html`, `css/`, `js/`, `.github/`).
3. Go to **Repository Settings → Pages**.
4. Under **Build and deployment → Source**, choose **GitHub Actions** (the included `.github/workflows/deploy-pages.yml` automatically deploys on every push to `main` or `master`).
   - *Or* choose **Deploy from a branch** → `main` / `/ (root)`.
5. Share with players:
   - **Players URL:** `https://<username>.github.io/<repo>/`
   - **Admin URL (keep private!):** `https://<username>.github.io/<repo>/admin.html`

---

## Project Structure

```text
tech-squid/
├── index.html                  # Separate Participant App
├── admin.html                  # Separate Admin Control Center
├── 404.html                    # GitHub Pages fallback redirect
├── database.rules.json         # Strict Firebase Admin-only security rules
├── .nojekyll                   # Bypass Jekyll on GitHub Pages
├── .gitignore
├── .github/workflows/
│   └── deploy-pages.yml        # Auto-deploy GitHub Pages workflow
├── css/
│   ├── theme.css               # Dark cyber-arena palette & components
│   ├── player.css              # Mobile-first player arena UI
│   └── admin.css               # Admin dashboard & progress matrix UI
└── js/
    ├── firebase-config.js      # Paste Firebase keys & Admin PIN here
    ├── data.js                 # 4 rooms & all 40 technical questions
    ├── store.js                # Firebase RTDB + BroadcastChannel Demo sync
    ├── utils.js                # Helpers, CSV export, leaderboard sorting
    ├── player.js               # Player entry, lobby, quiz, anti-cheat
    └── admin.js                # Admin portal & live control matrix
```

---

## தமிழ் சுருக்கமான வழிகாட்டி (Quick Tamil Guide)

1. **தனித்தனி பக்கங்கள்:**
   - **Participants (போட்டியாளர்கள்):** `index.html` — இவர்களுக்கு Admin கட்டுப்பாடு எதுவும் தெரியாது.
   - **Admin (நீங்கள் மட்டும்):** `admin.html` — இது தனிப் பக்கம். அனைத்து ரூம் கட்டுப்பாடும் (`Start`, `Pause/Resume`, `Next Question`, `End Game`, `Kick`, `Force Finish`, `Open/Close`, `Reset`, `CSV Export`) Admin-இடம் மட்டுமே இருக்கும்.
2. **Firebase சேர்க்க:**
   - `js/firebase-config.js` கோப்பைத் திறந்து உங்கள் இலவச Firebase `firebaseConfig` விவரங்களை paste செய்யவும்.
   - முழுப் பாதுகாப்புக்கு Firebase **Authentication (Email/Password)** ஆன் செய்து, `database.rules.json` விதிகளை **Realtime Database → Rules**-ல் paste செய்யவும். அப்போது Admin மட்டுமே server அளவில் கட்டுப்படுத்த முடியும்.
3. **GitHub Pages-ல் run செய்ய:**
   - `tech-squid` folder-ல் உள்ள எல்லா files-ஐயும் GitHub repository-ல் upload செய்யவும்.
   - **Settings → Pages → Source: GitHub Actions** (அல்லது **Branch: main / root**) தேர்வு செய்யவும். Build error எதுவுமின்றி நேரடியாக live ஆகும்!
   - Players-க்கு `https://<username>.github.io/<repo>/` link மட்டும் கொடுக்கவும். Admin control-க்கு `admin.html` link-ஐ நீங்கள் மட்டும் பயன்படுத்தவும்.
