🎮 Family Screen-Time Manager
A real-time, multi-device web app that turns studying into screen time. Kids submit study proof, parents approve it and award minutes, and everyone sees balances update live — across phones, tablets, and PCs.

🔗 Live App: family-screen-time-8807.web.app

📸 Screenshots

Kid Zone	
https://drive.google.com/file/d/1aP9qMroiLraE1_--RMBEnyPTL_bIUO3u/view?usp=drive_link

Parent Dashboard	
https://drive.google.com/file/d/1EZ8lwvpbDUG23OvbpTabErlti82ooXiG/view?usp=drive_link

Video Library
https://drive.google.com/file/d/159-Pn_ExXs3t3027Fshw6m3NPjXkmflR/view?usp=drive_link

✨ Features
🧒 Kid Mode (no login required)
Profile selection — switch between siblings (Umar & Muaz) instantly

Study request submission — subject, description, date/time of study, plus photo/video proof

Live screen balance — updates in real time the moment a parent approves

Redeem screen time — 15 / 30 / 60 minute buttons that start a persistent countdown timer

5-minute warning — visual alert before time runs out

Timer survives reloads — stored in localStorage, so closing the tab doesn't reset it

Curated video library — only plays YouTube videos a parent has explicitly approved

👨‍👩‍👧 Parent Portal (Firebase Auth)
Secure email/password login

Pending approvals dashboard — live-updating list with image thumbnails and one-tap approve/reject

Adjustable rewards — slider to award 5–60 minutes per submission (default 20)

Manual balance adjustment — add or subtract minutes with a full audit trail

Audit log — chronological history of approvals, rejections, redemptions, and manual changes

Weekly chart — visual comparison of study minutes earned vs. screen time spent (Chart.js)

Video manager — paste a YouTube URL or video ID to add it to the kids' approved list

🖼️ Bonus UX
Click-to-zoom image viewer with +/−/reset controls (works on desktop and mobile)

Teen-friendly minimalist UI — large touch targets, soft neutrals, emoji accents

Responsive layout from 320px phones up to desktop

Fully client-side, single-file app

🛠️ Tech Stack
Layer	Technology	Purpose
Frontend	Vanilla JS (ES Modules), HTML5, CSS3	Single-file SPA, no build step
Database	Firebase Firestore	Real-time data, transactions, offline cache
Auth	Firebase Authentication	Email/password for parent accounts
File Uploads	Cloudinary (unsigned preset)	Image storage + CDN, replaces Firebase Storage
Charts	Chart.js	Weekly study vs. screen time visualization
Hosting	Firebase Hosting	Global CDN + free SSL
CI/CD	GitHub Actions	Auto-deploy on push to main

🏗️ Architecture
text
┌─────────────────────────────────────────────────────────────┐
│                      Browser (single index.html)             │
│  ┌──────────────┐  ┌───────────────┐  ┌──────────────────┐  │
│  │  Kid Mode    │  │  Parent Mode  │  │  Video Player    │  │
│  │ (no auth)    │  │ (Firebase Auth)│  │ (YouTube embed)  │  │
│  └──────┬───────┘  └───────┬───────┘  └──────────────────┘  │
└─────────┼──────────────────┼─────────────────────────────────┘
          │                  │
          │ onSnapshot       │ runTransaction / getDocs
          ▼                  ▼
┌─────────────────────────────────────────────────────────────┐
│                     Firebase Firestore                       │
│  children/{childId}    submissions/{id}    redemptions/{id}  │
│                                                    videos/{id}│
└─────────────────────────────────────────────────────────────┘
          │
          │ POST (unsigned upload)
          ▼
┌─────────────────────────────────────────────────────────────┐
│                       Cloudinary CDN                         │
│           submissions/{childId}/{timestamp}.jpg              │
└─────────────────────────────────────────────────────────────┘
Data Model
javascript
// children/{childId}
{
  name: "Umar",
  balanceMinutes: 120,
  createdAt: Timestamp
}

// submissions/{submissionId}
{
  childId: "child_umar",
  subject: "Math",
  description: "Chapter 5 exercises",
  photoURL: "https://res.cloudinary.com/...",
  taskDatetime: "2026-08-16T15:17",   // when the study happened
  status: "pending" | "approved" | "rejected",
  earnedMinutes: 20,
  createdAt: Timestamp,
  approvedAt: Timestamp,
  approvedBy: "parent_uid"
}

// redemptions/{redemptionId}
{
  childId: "child_muaz",
  minutes: 30,
  type: "redemption" | "manual_adjust",
  createdAt: Timestamp
}

// videos/{videoId}
{
  videoId: "dQw4w9WgXcQ",   // YouTube video ID
  title: "Fetched via oEmbed API",
  addedBy: "parent_uid",
  createdAt: Timestamp
}
🔐 Security Rules
Firestore (firestore.rules)
javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Balances: everyone reads, only parents write
    match /children/{childId} {
      allow read: if true;
      allow write: if request.auth != null;
    }

    // Study requests: kids create, parents update
    match /submissions/{submissionId} {
      allow create: if true;
      allow read: if true;
      allow update: if request.auth != null;
    }

    // Redemptions: kids create, immutable after
    match /redemptions/{redemptionId} {
      allow create, read: if true;
      allow update: if false;
    }

    // Approved videos: read-only for kids, parents manage
    match /videos/{videoId} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
Required Composite Indexes
Collection	Fields	Order
submissions	status (ASC), createdAt (DESC)	For pending approvals query
submissions	status (ASC), createdAt (ASC)	For audit log filter
🚀 Getting Started
Prerequisites
A Firebase project (Spark/free tier is fine)

A Cloudinary account (free tier: 25GB storage)

Node.js + Firebase CLI (npm install -g firebase-tools)

Git

1. Clone the repository
bash
git clone https://github.com/YOUR_USERNAME/family-screen-time.git
cd family-screen-time
2. Create your Firebase project
Create a new project in the Firebase Console.

Add a Web app and copy the firebaseConfig object.

Enable Authentication → Email/Password and create a parent account.

Enable Firestore Database (start in production mode, then paste the rules above).

3. Set up Cloudinary
Sign up and copy your Cloud name from the dashboard.

Go to Settings → Upload → Upload presets → Add upload preset.

Set Signing Mode: Unsigned, name it (e.g., screen-time-uploads), and save.

4. Configure the app
Open index.html and replace the config block near the top:

javascript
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
5. Run locally
bash
firebase serve --only hosting
# → http://localhost:5000
Or simply open index.html in a browser (note: Firebase Auth requires an http:// origin).

6. Deploy
bash
firebase init hosting     # public dir: "." , SPA: No
firebase deploy --only hosting
⚙️ CI/CD with GitHub Actions
Pushes to main automatically deploy to Firebase Hosting.

yaml
# .github/workflows/firebase-hosting-merge.yml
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
🧩 Challenges & Solutions
Real engineering problems encountered and how they were solved — the parts I'm most proud of.

1. Firebase Storage required a paid Blaze plan
Problem: Firebase removed Storage from the Spark (free) plan, and this is a hobby project.

Solution: Replaced Firebase Storage with Cloudinary using an unsigned upload preset. Cloudinary offers 25GB free, has proper CORS support, and returns CDN-hosted URLs that work in <img> tags without any auth.

2. Google Apps Script bridge hit CORS walls
Attempt: Initially tried a Google Apps Script web app to drop files into Google Drive (Google Forms style).

Failure: Apps Script doesn't respond properly to CORS preflight (OPTIONS) requests, so browser fetches were blocked — the mode: 'no-cors' workaround removes the ability to read the returned file URL.

Resolution: Cloudinary provided a clean, standards-compliant API.

3. Missing Firestore composite indexes
Problem: Queries combining where("status", "==", ...) and orderBy("createdAt") failed with failed-precondition.

Solution: Created the required composite indexes via the console link Firestore provides in the error message.

4. Persisting the countdown timer across reloads
Problem: setInterval state is lost on navigation/refresh.

Solution: Store the absolute end timestamp in localStorage per child, and recompute remaining time on every tick. The timer now survives page reloads and even browser restarts.

5. Atomic balance updates
Problem: Concurrent approve + redeem operations could cause balance drift.

Solution: Used Firestore runTransaction for every balance mutation, ensuring read-modify-write is atomic.

6. Live updates without over-fetching
Problem: Polling for pending approvals would burn the 50k reads/day free tier.

Solution: Used onSnapshot listeners only on the specific queries needed (pending submissions, active child balance) and unsubscribed when switching modes.

7. Client-side image optimisation
Problem: Phone cameras produce 5–10MB photos — slow uploads and wasted storage.

Solution: Resize to 1200px width and re-encode as JPEG at 0.85 quality on the client using <canvas> before uploading. Typical result: ~200–400KB.

8. Restricting YouTube playback
Problem: Embedded YouTube players suggest unrelated videos via "related" overlay.

Solution: Player parameters rel=0, modestbranding=1, iv_load_policy=3, fs=0 — parents curate the list, kids can only watch what's been added.

📁 Project Structure
text
family-screen-time/
├── index.html                     # Entire app (HTML + CSS + JS)
├── firebase.json                  # Firebase Hosting config
├── firestore.rules                # Firestore security rules
├── .github/
│   └── workflows/
│       └── firebase-hosting-merge.yml
├── docs/                          # Screenshots for README
└── README.md
🗺️ Roadmap
□ Push notifications for parents on new submissions
□ PWA manifest + service worker (installable, offline)
□ Achievement badges and study streaks
□ Weekly goals and schedule locks (e.g., no screen time after 10pm)
□ Export weekly reports as PDF/CSV
□ Multi-parent accounts with roles
□ Daily/weekly study targets per child
💡 What This Project Demonstrates
Real-time architecture with Firestore onSnapshot listeners

Transactional integrity using runTransaction for balance mutations

Security-first design with granular Firestore rules

Pragmatic problem-solving — swapping Firebase Storage for Cloudinary when the free tier changed

Performance awareness — client-side image resizing, query optimisation, scoped listeners

DevOps — GitHub Actions CI/CD to Firebase Hosting

Zero-dependency frontend — no framework, no bundler, just the platform

Cross-device UX — responsive design that works on a teenager's phone and a parent's laptop

📄 License
MIT — free to fork and adapt for your own family.

👤 Author
Pijal

GitHub: @pijalspace

LinkedIn: https://www.linkedin.com/in/pijal/

Built as a portfolio project — and, more importantly, to end the daily "can I have more screen time?" negotiations. 🎉
