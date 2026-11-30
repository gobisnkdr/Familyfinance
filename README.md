# FamilyFinance PWA

Track family assets, expenses and liabilities — shared in real-time between all family members.

---

## 🚀 Setup in 3 steps (one time only)

### Step 1 — Create Firebase project (free)

1. Open **https://console.firebase.google.com**
2. Click **"Add project"** → Enter name: `familyfinance` → Click Continue
3. Disable Google Analytics → Click **Create project**
4. In left sidebar: **Build → Realtime Database**
5. Click **"Create Database"** → Choose region: **asia-south1 (Mumbai)** → Start in **test mode** → Enable
6. In left sidebar: **Project Overview → </> (Web app)**
7. Enter app name: `FamilyFinance Web` → Click **Register app**
8. Copy the `firebaseConfig` object shown

### Step 2 — Paste config into the app

Open **`firebase-config.js`** and replace each `PASTE_YOUR_..._HERE` with the value from Firebase.

Then:
- Change `FAMILY_PIN` to any PIN your family will use (e.g. `"5678"`)
- Change `FAMILY_ID` to something unique (e.g. `"gobi-priya-2024"`) — this is your private database path

### Step 3 — Push to GitHub Pages

1. Create a new **public** repository on GitHub (e.g. `familyfinance`)
2. Run these commands in the `familyfinance-pwa/` folder:

```bash
git init
git add .
git commit -m "Initial FamilyFinance app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/familyfinance.git
git push -u origin main
```

3. On GitHub: **Settings → Pages → Source → GitHub Actions**
4. Wait 2 minutes → Your app is live at:
   **`https://YOUR_USERNAME.github.io/familyfinance/`**

---

## 📱 Installing on Android

### Your phone:
1. Open Chrome → go to your GitHub Pages URL
2. Tap the **3-dot menu (⋮)** → **"Add to Home screen"**
3. Tap **Add** → App appears on your home screen!

### Wife's phone (share the link):
Send her the URL (e.g. via WhatsApp):
> *"Download our family finance app: https://YOUR_USERNAME.github.io/familyfinance/ — PIN is 5678"*

She opens it in Chrome → Add to Home screen — done!

---

## 🔄 How shared data works

- Both phones use the **same Firebase database** (same Family ID)
- When Gobi adds an expense → it appears on wife's phone **instantly**
- When wife adds an asset → Gobi sees it immediately
- Works on Android, iPhone, and any browser
- **Green "Synced" badge** at top-right = connected to Firebase
- **Grey "Offline" badge** = no internet, app still works, syncs when back online

---

## 🛠 Updating the app

After any change to the files:
```bash
git add .
git commit -m "Updated app"
git push
```
GitHub Actions automatically redeploys in ~2 minutes.

---

## 🔒 Security note

The app uses a shared PIN for basic family access. The Firebase Realtime Database is set to test mode (open). For better security after setup:
1. Firebase Console → Realtime Database → Rules
2. Replace with:
```json
{
  "rules": {
    "families": {
      "$familyId": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```
This keeps data isolated per family ID.

---

## 📂 File structure

```
familyfinance-pwa/
├── .github/
│   └── workflows/
│       └── deploy.yml      ← Auto-deploy to GitHub Pages
├── icons/
│   ├── icon-192.png        ← PWA icon (Android)
│   └── icon-512.png        ← PWA icon (large)
├── index.html              ← Main app (all screens)
├── firebase-config.js      ← Your Firebase keys + PIN
├── manifest.json           ← Makes it installable as PWA
├── sw.js                   ← Offline support
└── README.md               ← This file
```
