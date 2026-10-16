# 🎮 Family Screen-Time Manager

A real-time, multi-device web app that turns studying into screen time. Kids submit study proof, parents approve it and award minutes, and everyone sees balances update live — across phones, tablets, and PCs.

**🔗 Live App:** [family-screen-time-8807.web.app](https://family-screen-time-8807.web.app)

---

## 📸 Screenshots

| Kid Zone | Parent Dashboard | Video Library |
|----------|------------------|---------------|
| ![Kid Mode](https://res.cloudinary.com/dl5j0eiz9/image/upload/c_auto,h_675,w_1000/Screenshot-kidszone_dmyqbz.png) | ![Parent Portal](https://res.cloudinary.com/dl5j0eiz9/image/upload/c_auto,h_697,w_1000/Screenshot-parentdashboard_vbyjxu.png) | ![Videos](https://res.cloudinary.com/dl5j0eiz9/image/upload/c_auto,h_505,w_1000/Screenshot-videolibrary_acsnmw.png) |

---

## ✨ Features

### 🧒 Kid Mode (no login required)

- **Profile selection** — switch between siblings instantly
- **Study request submission** — subject, description, date/time, plus photo/video proof
- **Live screen balance** — updates in real time when a parent approves
- **Redeem screen time** — 15 / 30 / 60 minute buttons with a persistent countdown timer
- **5-minute warning** — visual alert before time runs out
- **Timer survives reloads** — stored in `localStorage`
- **Curated video library** — only plays YouTube videos a parent has approved

### 👨‍👩‍👧 Parent Portal (Firebase Auth)

- **Secure email/password login**
- **Pending approvals dashboard** — live-updating list with image thumbnails
- **Adjustable rewards** — slider to award 5–60 minutes per submission (default 20)
- **Manual balance adjustment** — add or subtract minutes with full audit trail
- **Audit log** — chronological history of every action
- **Weekly chart** — study minutes earned vs. screen time spent (Chart.js)
- **Video manager** — paste a YouTube URL to add it to the kids' approved list

### 🖼️ Bonus UX

- Click-to-zoom image viewer with +/−/reset controls
- Teen-friendly minimalist UI — large touch targets, emoji accents
- Responsive layout from 320px phones up to desktop
- Fully client-side, single-file app

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend | Vanilla JS (ES Modules), HTML5, CSS3 | Single-file SPA, no build step |
| Database | Firebase Firestore | Real-time data, transactions, offline cache |
| Auth | Firebase Authentication | Email/password for parents |
| File Uploads | Cloudinary | Image storage + CDN |
| Charts | Chart.js | Weekly study vs. screen time |
| Hosting | Firebase Hosting | Global CDN + free SSL |
| CI/CD | GitHub Actions | Auto-deploy on push to `main` |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Browser (single index.html)            │
│  ┌──────────────┐  ┌───────────────┐  ┌──────────────────┐  │
│  │  Kid Mode    │  │  Parent Mode  │  │  Video Player    │  │
│  │ (no auth)    │  │ (Firebase Auth)│  │ (YouTube embed) │  │
│  └──────┬───────┘  └───────┬───────┘  └──────────────────┘  │
└─────────┼──────────────────┼────────────────────────────────┘
          │                  │
          │ onSnapshot       │ runTransaction / getDocs
          ▼                  ▼
┌─────────────────────────────────────────────────────────────┐
│                     Firebase Firestore                      │
│  children/{childId}   submissions/{id}   redemptions/{id}   │
│                                      videos/{id}            │
└─────────────────────────────────────────────────────────────┘
          │
          │ POST (unsigned upload)
          ▼
┌─────────────────────────────────────────────────────────────┐
│                       Cloudinary CDN                        │
│           submissions/{childId}/{timestamp}.jpg             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📊 Data Model

### `children/{childId}`

```javascript
{
  name: "Umar",
  balanceMinutes: 120,
  createdAt: Timestamp
}
```

### `submissions/{submissionId}`

```javascript
{
  childId: "child_umar",
  subject: "Math",
  description: "Chapter 5 exercises",
  photoURL: "https://res.cloudinary.com/...",
  taskDatetime: "2026-08-16T15:17",
  status: "pending", // pending | approved | rejected
  earnedMinutes: 20,
  createdAt: Timestamp,
  approvedAt: Timestamp,
  approvedBy: "parent_uid"
}
```

### `redemptions/{redemptionId}`

```javascript
{
  childId: "child_muaz",
  minutes: 30,
  type: "redemption", // redemption | manual_adjust
  createdAt: Timestamp
}
```

### `videos/{videoId}`

```javascript
{
  videoId: "dQw4w9WgXcQ",
  title: "Fetched via oEmbed API",
  addedBy: "parent_uid",
  createdAt: Timestamp
}
```

---

## 🔐 Security Rules

### Firestore

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    match /children/{childId} {
      allow read: if true;
      allow write: if request.auth != null;
    }

    match /submissions/{submissionId} {
      allow create: if true;
      allow read: if true;
      allow update: if request.auth != null;
    }

    match /redemptions/{redemptionId} {
      allow create, read: if true;
      allow update: if false;
    }

    match /videos/{videoId} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

### Required Composite Indexes

- `submissions`: `status` (ASC), `createdAt` (DESC)
- `submissions`: `status` (ASC), `createdAt` (ASC)

---

## 🚀 Getting Started

### Prerequisites

- Firebase project (Spark/free tier works)
- Cloudinary account (free tier: 25GB storage)
- Node.js + Firebase CLI: `npm install -g firebase-tools`
- Git

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/family-screen-time.git
cd family-screen-time
```

### 2. Create your Firebase project

1. Create a new project in the Firebase Console.
2. Add a Web app and copy the `firebaseConfig` object.
3. Enable **Authentication → Email/Password** and create a parent account.
4. Enable **Firestore Database** and paste the security rules above.

### 3. Set up Cloudinary

1. Sign up at [cloudinary.com](https://cloudinary.com).
2. Copy your **Cloud name** from the dashboard.
3. Go to **Settings → Upload → Upload presets → Add upload preset**.
4. Set **Signing Mode: Unsigned**, name it (e.g., `screen-time-uploads`), save.

### 4. Configure the app

Open `index.html` and replace the config block near the top:

```javascript
window.FIREBASE_CONFIG = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "..."
};

window.CLOUDINARY_CLOUD_NAME = "your-cloud-name";
window.CLOUDINARY_UPLOAD_PRESET = "screen-time-uploads";
```

### 5. Run locally

```bash
firebase serve --only hosting
# → http://localhost:5000
```

### 6. Deploy

```bash
firebase init hosting   # public dir: "." , SPA: No
firebase deploy --only hosting
```

---

## ⚙️ CI/CD with GitHub Actions

Pushes to `main` auto-deploy to Firebase Hosting.

```yaml
name: Deploy to Firebase Hosting on merge
on:
  push:
    branches: [main]
jobs:
  build_and_deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: FirebaseExtended/action-hosting-deploy@v0
        with:
          repoToken: ${{ secrets.GITHUB_TOKEN }}
          firebaseServiceAccount: ${{ secrets.FIREBASE_SERVICE_ACCOUNT }}
          channelId: live
```

---

## 🧩 Challenges & Solutions

### 1. Firebase Storage required a paid Blaze plan

**Problem:** Firebase removed Storage from the Spark (free) plan.

**Solution:** Replaced with **Cloudinary** using an unsigned upload preset. Free 25GB, proper CORS, and CDN-hosted URLs.

### 2. Google Apps Script bridge hit CORS walls

**Problem:** Apps Script doesn't respond to CORS preflight (`OPTIONS`) requests.

**Solution:** Switched to Cloudinary's standard REST API.

### 3. Missing Firestore composite indexes

**Problem:** Combined `where` + `orderBy` queries failed with `failed-precondition`.

**Solution:** Created composite indexes via the console link in the error message.

### 4. Persisting the countdown timer across reloads

**Problem:** `setInterval` state is lost on refresh.

**Solution:** Store absolute end timestamp in `localStorage` per child; recompute on every tick.

### 5. Atomic balance updates

**Problem:** Concurrent approve + redeem could cause balance drift.

**Solution:** Firestore `runTransaction` for every balance mutation.

### 6. Live updates without over-fetching

**Problem:** Polling would burn the 50k reads/day free tier.

**Solution:** `onSnapshot` listeners only on needed queries; unsubscribe when switching modes.

### 7. Client-side image optimisation

**Problem:** Phone cameras produce 5–10MB photos.

**Solution:** Resize to 1200px width, re-encode as JPEG at 0.85 on `<canvas>` before upload.

### 8. Restricting YouTube playback

**Problem:** YouTube's related-video overlay distracts kids.

**Solution:** Player params `rel=0`, `modestbranding=1`, `iv_load_policy=3`, `fs=0`.

---

## 📁 Project Structure

```
family-screen-time/
├── index.html                     # Entire app (HTML + CSS + JS)
├── firebase.json                  # Firebase Hosting config
├── firestore.rules                # Firestore security rules
├── .github/
│   └── workflows/
│       └── firebase-hosting-merge.yml
├── docs/                          # Screenshots for README
└── README.md
```

---

## 🗺️ Roadmap

- [ ] Push notifications for parents
- [ ] PWA manifest + service worker
- [ ] Achievement badges and study streaks
- [ ] Weekly goals and schedule locks
- [ ] Export reports as PDF/CSV
- [ ] Multi-parent accounts with roles
- [ ] Daily/weekly study targets

---

## 💡 What This Project Demonstrates

- Real-time architecture with Firestore `onSnapshot` listeners
- Transactional integrity using `runTransaction`
- Security-first design with granular Firestore rules
- Pragmatic problem-solving — swapping Firebase Storage for Cloudinary when the free tier changed
- Performance awareness — client-side image resizing, query optimisation
- DevOps — GitHub Actions CI/CD to Firebase Hosting
- Zero-dependency frontend — no framework, no bundler
- Cross-device UX — phone, tablet, desktop

---

## 📄 License

MIT — free to fork and adapt for your own family.

---

## 👤 Author

**Your Name**

- GitHub: [@pijalspace](https://github.com/pijalspace)
- LinkedIn: [Faisal Abdullah](https://linkedin.com/in/pijal)

Built as a portfolio project — and to end the daily "can I have more screen time?" negotiations. 🎉
