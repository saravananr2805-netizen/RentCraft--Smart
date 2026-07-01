# 🏠 RentCraft AI — Firebase Setup Guide

> உங்க RentCraft app-ஐ Firebase-ல connect பண்ண இந்த steps follow பண்ணுங்க.
> Beginner-friendly — கொஞ்சம் கவலைப்படாதீங்க, ஒவ்வொரு step-ம் எளிதா இருக்கு!

---

## 📁 Files in this project

```
rentcraft-firebase/
├── index.html     ← Single file — everything inside this
└── README.md      ← This setup guide
```

---

## ✅ STEP 1 — Create a Firebase Account

1. Go to 👉 https://firebase.google.com
2. Click **"Get started"**
3. Sign in with your Google account

---

## ✅ STEP 2 — Create a Firebase Project

1. Click **"Add project"**
2. Project name: type `rentcraft-ai` (any name you want)
3. Google Analytics: click **"Disable"** (not needed)
4. Click **"Create project"**
5. Wait ~30 seconds → Click **"Continue"**

---

## ✅ STEP 3 — Add a Web App to your Project

1. On the project homepage, click the **`</>`** (Web) icon
2. App nickname: type `rentcraft-web`
3. ❌ Do NOT check "Firebase Hosting" (we'll do GitHub Pages)
4. Click **"Register app"**
5. You will see a code block like this:

```js
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "rentcraft-ai.firebaseapp.com",
  projectId: "rentcraft-ai",
  storageBucket: "rentcraft-ai.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

6. **Copy this entire block** — you'll need it in Step 6 below
7. Click **"Continue to console"**

---

## ✅ STEP 4 — Enable Authentication

1. In Firebase Console, left sidebar → click **"Authentication"**
2. Click **"Get started"**
3. Click **"Email/Password"** → Toggle **Enable** → Click **Save**
4. Click **"Google"** → Toggle **Enable**
5. Add your **Project support email** (your Gmail)
6. Click **Save**

✅ Now users can Sign Up / Sign In with email & Google!

---

## ✅ STEP 5 — Enable Firestore Database

1. Left sidebar → click **"Firestore Database"**
2. Click **"Create database"**
3. Choose **"Start in test mode"** ← (important for now!)
4. Choose your location: `asia-south1` (Mumbai — best for India)
5. Click **"Enable"**

> ⚠️ Test mode allows all reads/writes for 30 days.
> After testing, add Security Rules (see Step 9 below).

---

## ✅ STEP 6 — Enable Storage

1. Left sidebar → click **"Storage"**
2. Click **"Get started"**
3. Choose **"Start in test mode"**
4. Same location as Firestore → Click **"Done"**

✅ Now you can upload tenant photos and expense receipts!

---

## ✅ STEP 7 — Add your Firebase Config to index.html

1. Open `index.html` in VS Code or any text editor (Notepad works too)
2. Find this section near the top (around line 15):

```js
const firebaseConfig = {
  apiKey:            "YOUR_API_KEY",
  authDomain:        "YOUR_PROJECT_ID.firebaseapp.com",
  projectId:         "YOUR_PROJECT_ID",
  storageBucket:     "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId:             "YOUR_APP_ID"
};
```

3. **Replace** all the `"YOUR_..."` values with the config you copied in Step 3
4. Save the file (Ctrl+S)

### Example (after replacing):
```js
const firebaseConfig = {
  apiKey:            "AIzaSyBxxxxxxxxxxxxxxxx",
  authDomain:        "rentcraft-ai.firebaseapp.com",
  projectId:         "rentcraft-ai",
  storageBucket:     "rentcraft-ai.appspot.com",
  messagingSenderId: "123456789012",
  appId:             "1:123456789012:web:abcdef123456"
};
```

---

## ✅ STEP 8 — Run the App Locally (Test it!)

Because this file uses ES Modules (`import/export`),
you CANNOT just double-click the HTML file. Use one of these:

### Option A — VS Code Live Server (Easiest ✅)
1. Install VS Code → https://code.visualstudio.com
2. Install extension: **"Live Server"** by Ritwick Dey
3. Right-click `index.html` → **"Open with Live Server"**
4. Browser opens at `http://127.0.0.1:5500`

### Option B — Python (Already on most computers)
```bash
# Open terminal in your project folder, then:
python -m http.server 8080
# Open browser: http://localhost:8080
```

### Option C — Node.js
```bash
npm install -g http-server
http-server .
# Open browser: http://localhost:8080
```

---

## ✅ STEP 9 — Upload to GitHub

1. Go to https://github.com → **"New repository"**
2. Name: `rentcraft-ai`
3. Click **"Create repository"**
4. Click **"uploading an existing file"**
5. Drag and drop both `index.html` and `README.md`
6. Click **"Commit changes"**

---

## ✅ STEP 10 — Make it Live with GitHub Pages

1. In your GitHub repo → click **"Settings"**
2. Left sidebar → click **"Pages"**
3. Source: **"Deploy from a branch"**
4. Branch: **main** | Folder: **/ (root)**
5. Click **"Save"**
6. Wait 1-2 minutes
7. Your app is live at:
   ```
   https://YOUR_USERNAME.github.io/rentcraft-ai/
   ```

> ⚠️ After you get the live URL, you must add it to Firebase!

8. Firebase Console → **Authentication** → **Settings** → **"Authorized domains"**
9. Click **"Add domain"** → paste your GitHub Pages URL (without `https://`)

---

## ✅ STEP 11 — Add Firestore Security Rules (After Testing)

Once your app works, replace Test Mode rules with these secure rules:

1. Firebase Console → **Firestore Database** → **Rules** tab
2. Replace everything with this:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Users can only access their own data
    match /users/{userId} {
      allow read, write: if request.auth != null
                         && request.auth.uid == userId;

      // Tenants sub-collection
      match /tenants/{tenantId} {
        allow read, write: if request.auth != null
                           && request.auth.uid == userId;

        // Bills, payments, advances (nested under tenant)
        match /{subCol}/{docId} {
          allow read, write: if request.auth != null
                             && request.auth.uid == userId;
        }
      }

      // Expenses sub-collection
      match /expenses/{expId} {
        allow read, write: if request.auth != null
                           && request.auth.uid == userId;
      }
    }
  }
}
```

3. Click **"Publish"**

---

## ✅ STEP 12 — Add Storage Security Rules

1. Firebase Console → **Storage** → **Rules** tab
2. Replace with:

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    // Users can only access their own folder
    match /tenants/{userId}/{allPaths=**} {
      allow read, write: if request.auth != null
                         && request.auth.uid == userId;
    }
    match /expenses/{userId}/{allPaths=**} {
      allow read, write: if request.auth != null
                         && request.auth.uid == userId;
    }
  }
}
```

3. Click **"Publish"**

---

## 🗄️ How Data is Stored in Firestore

```
users/                          (collection)
  └── {userId}/                 (your user document)
      ├── name, email, ownerName, ebRate
      │
      ├── tenants/              (sub-collection)
      │   └── {tenantId}/
      │       ├── name, room, phone, joinDate, status
      │       ├── bills/        → one doc per month ("2025-06")
      │       ├── payments/     → one doc per payment
      │       ├── advances/     → one doc per advance entry
      │       └── advUsage/     → tracks advance usage per month
      │
      └── expenses/             (sub-collection)
          └── {expenseId}/
              → title, amount, date, cat, paidBy, notes, receiptURL
```

---

## 🐛 Common Errors & Fixes

| Error | Fix |
|-------|-----|
| `Firebase: Error (auth/configuration-not-found)` | Check your `firebaseConfig` values in index.html |
| `CORS error` | Must use a local server (Live Server / Python), not open file directly |
| `Permission denied` | Enable Firestore in Test Mode (Step 5) |
| `auth/unauthorized-domain` | Add your domain to Firebase Auth Authorized Domains |
| `Google sign-in popup blocked` | Allow popups in your browser |
| `Module not found` | Must run via http server, not file:// |
| `Storage: unauthorized` | Enable Storage in Firebase console (Step 6) |

---

## 📞 Demo Login (for testing)

After signing up once, your credentials are saved in Firebase Auth.
There's no default demo login — just **Sign Up** with any email!

Example:
```
Email:    test@yourname.com
Password: test123456
```

---

## 🚀 Features in this Firebase version

| Feature | Storage Used |
|---------|-------------|
| Sign Up / Sign In | Firebase Auth |
| Google Sign In | Firebase Auth (OAuth) |
| Tenant data | Firestore (real-time) |
| Bills & EB | Firestore (real-time) |
| Payments | Firestore (real-time) |
| Advances | Firestore (real-time) |
| Expenses | Firestore (real-time) |
| Tenant photos | Firebase Storage |
| Expense receipts | Firebase Storage |
| PDF download | jsPDF (browser) |
| Excel/CSV | Browser download |
| WhatsApp share | wa.me link |
| Dark/Light mode | localStorage |

---

## 💡 Tips for Beginners

- **Never share** your `apiKey` publicly — it's okay in the HTML
  because Firebase Security Rules protect your data, not the key.
- Always **test locally** before uploading to GitHub.
- The **Firestore emulator** is useful for offline testing (advanced).
- **Firebase Free Plan (Spark)** is enough for personal use:
  - 1 GB Firestore storage
  - 5 GB Storage
  - 10K Auth users/month
  - 50K reads / 20K writes per day

---

*Built with ❤️ — RentCraft AI · Firebase Edition*
