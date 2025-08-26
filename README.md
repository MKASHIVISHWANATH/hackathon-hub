# Hackathon Hub 🚀

A realtime hackathon collaboration tool built with **Firebase Firestore** and deployed on **GitHub Pages**.

## 🔹 Features
- 💬 Realtime chat (Firestore + onSnapshot)
- 💡 Idea board with instant sync
- ⏱ Timestamps (safe handling for missing/invalid createdAt)
- 🛠 Admin helpers (backfill timestamps, export ideas)
- 🔒 Firebase anonymous auth supported

---

## ⚙️ Setup

1. Clone this repo:
   ```bash
   git clone https://github.com/<your-username>/hackathon-hub.git
   cd hackathon-hub
   ```

2. Open **index.html** and replace the placeholder `firebaseConfig` with your Firebase project config.

3. In Firebase Console:
   - Enable **Firestore** (start in test mode for hackathon).
   - (Optional) Enable **Anonymous Authentication**.

4. Push your code:
   ```bash
   git add .
   git commit -m "Initial commit"
   git push -u origin main
   ```

---

## 🚀 Deploy on GitHub Pages
1. Go to **Settings → Pages** in this repo.
2. Under *Build and deployment*, select:
   - Source: **Deploy from branch**
   - Branch: `main` → `/ (root)`
3. Save → Your site will be live at:
   ```
   https://<your-username>.github.io/hackathon-hub/
   ```

---

## 📌 Firebase Rules (testing only!)
```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true; // ⚠️ Only for hackathon testing
    }
  }
}
```

For production, restrict writes to authenticated users only.

---

## 📜 License
MIT
