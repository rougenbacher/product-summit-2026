# Product Summit 2026 — Travel Tracker

A shared travel coordination app for team trips. Team members enter flight details, hotel info, and emergency contacts. Everyone sees a real-time timeline of arrivals and departures.

**Stack:** Single `index.html` file, Firebase Realtime Database, GitHub Pages.

## Setup

### 1. Create a Firebase Project

1. Go to [console.firebase.google.com](https://console.firebase.google.com) and sign in with your Google account
2. Click **Add project**
3. Enter a project name (e.g. `product-summit-2026`) and click **Continue**
4. On the Google Analytics step, toggle it **off** (not needed) and click **Create project**
5. Wait for provisioning to finish, then click **Continue** to enter the project dashboard

### 2. Register a Web App

You need to register a "web app" within the project to get your config keys:

1. On the project dashboard, look for the row of icons (iOS, Android, Web, Unity, Flutter). Click the **Web** icon (`</>`)
2. Enter an app nickname (e.g. `travel-tracker`) — this is just a label
3. **Do NOT** check "Also set up Firebase Hosting" — we're using GitHub Pages
4. Click **Register app**
5. You'll see a code snippet with a `firebaseConfig` object. **Keep this page open** — you'll need these values in Step 5. It looks like:
   ```js
   const firebaseConfig = {
     apiKey: "AIzaSyD...",
     authDomain: "product-summit-2026.firebaseapp.com",
     databaseURL: "https://product-summit-2026-default-rtdb.firebaseio.com",
     projectId: "product-summit-2026",
     storageBucket: "product-summit-2026.appspot.com",
     messagingSenderId: "123456789012",
     appId: "1:123456789012:web:abc123def456"
   };
   ```
	6. Click **Continue to console**

> **Note:** If you need to find these values later, go to **Project Settings** (gear icon next to "Project Overview" in the sidebar) → **General** → scroll down to **Your apps**.

### 3. Enable Anonymous Authentication

This lets the app authenticate users without requiring them to create accounts:

1. In the left sidebar, click **Build** → **Authentication**
2. Click **Get started**
3. You'll see a list of sign-in providers. Find **Anonymous** and click on it
4. Flip the **Enable** toggle to on
5. Click **Save**

### 4. Create the Realtime Database

1. In the left sidebar, click **Build** → **Realtime Database**
2. Click **Create Database**
3. Choose a database location — pick the region closest to your team (e.g. `United States (us-central1)`) and click **Next**
4. Select **Start in locked mode** and click **Enable**
5. You'll land on the database dashboard. Click the **Rules** tab at the top
6. Replace the existing rules with:
   ```json
   {
     "rules": {
       ".read": "auth != null",
       ".write": "auth != null"
     }
   }
   ```
   This allows any authenticated user (including anonymous auth) to read and write, while blocking unauthenticated access.
7. Click **Publish**

> **Important:** Make sure the `databaseURL` in your config (Step 2) matches the URL shown at the top of the Realtime Database page. If you don't see a `databaseURL` in your config snippet, copy it from the database dashboard — it looks like `https://your-project-default-rtdb.firebaseio.com`.

### 5. Configure index.html

Open `index.html` and find the `FIREBASE_CONFIG` object near the top of the `<script>` section (around line 340). Replace each placeholder with the real values from Step 2:

```js
const FIREBASE_CONFIG = {
  apiKey: "AIzaSyD...",                                          // from firebaseConfig
  authDomain: "product-summit-2026.firebaseapp.com",             // from firebaseConfig
  databaseURL: "https://product-summit-2026-default-rtdb.firebaseio.com", // from firebaseConfig or DB dashboard
  projectId: "product-summit-2026",                              // from firebaseConfig
  storageBucket: "product-summit-2026.appspot.com",              // from firebaseConfig
  messagingSenderId: "123456789012",                             // from firebaseConfig
  appId: "1:123456789012:web:abc123def456"                       // from firebaseConfig
};
```

### 6. Set a Team Password

Choose a password your team will share (e.g. `summit2026`). Generate its SHA-256 hash by running this in your terminal:

```bash
echo -n "summit2026" | shasum -a 256
```

This outputs something like:

```
a1b2c3d4e5f6...  -
```

Copy just the 64-character hex string (everything before the spaces) and paste it into `index.html`:

```js
const PASSWORD_HASH = "a1b2c3d4e5f6...";
```

> **Tip:** Make sure to use `echo -n` (no trailing newline) — otherwise the hash won't match when the app computes it in the browser.

### 7. Test Locally

Open `index.html` directly in your browser (double-click the file or use `open index.html`). You should see the password gate. Enter your team password — if Firebase is configured correctly, the app will load and you can add your travel info.

### 8. Deploy to GitHub Pages

```bash
git init
git add index.html README.md
git commit -m "Initial commit"
git remote add origin git@github.com:your-org/product-summit.git
git push -u origin main
```

Then enable GitHub Pages:

1. Go to your repo on GitHub
2. Click **Settings** (tab at the top of the repo, not the profile gear)
3. In the left sidebar, click **Pages**
4. Under **Source**, select **Deploy from a branch**
5. Under **Branch**, select **main** and **/ (root)**
6. Click **Save**
7. Wait 1-2 minutes, then refresh — you'll see the live URL at the top

Your site will be live at `https://your-org.github.io/product-summit/`

## Usage

1. Share the URL and team password with your team
2. Each person goes to **My Info** tab and enters their travel details
3. The **Timeline** tab shows a day-by-day view of arrivals/departures
4. The **Arrivals & Departures** tab shows a grouped list with expandable details
5. Data syncs in real-time — no need to refresh

## Local Development

Just open `index.html` in a browser. Firebase works from `file://` and `localhost`.

## Timezone Note

All times are entered and displayed as **local airport time** — no timezone conversion. This avoids confusion when flights span multiple time zones.
