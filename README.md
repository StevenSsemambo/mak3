# MakChat 🎓
**Makerere University Student Network**

> *"We build for the future"* — Makerere University, Est. 1922

MakChat is the dedicated social platform for Makerere University students — connecting minds across colleges, faculties, and years of study.

---

## Features

| Feature | Description |
|---|---|
| 🏠 **Home Dashboard** | Stats, recent posts, announcements, events |
| 📣 **Campus Pulse** | Social feed with anonymous posting mode |
| 💬 **Direct Chat** | Student-to-student messaging |
| 👥 **Find People** | Discover students by college, year, interests |
| 🏘️ **Groups** | Study groups, clubs, interest communities + session timer |
| 🛒 **Marketplace** | Textbooks, notes, past papers, tutoring, equipment |
| 🏠 **Hostel Hub** | Rooms, reviews, roommate search, landlord warnings |
| ⚡ **Skills & Gigs** | Student freelance board — design, coding, tutoring, more |
| 📅 **Events** | Campus events with RSVP |
| ✨ **Opportunities** | Scholarships, internships, fellowships, competitions |
| 📢 **Announcements** | Official Makerere notices by college |
| 🔍 **Lost & Found** | Help reunite students with lost items |
| ◈ **Profile** | Achievements, skills, mentorship offering |

---

## Tech Stack

- **Pure HTML/CSS/JavaScript** — zero dependencies, zero build step
- **localStorage** for data persistence
- **PWA** — installable on mobile and desktop
- **Service Worker** for offline support

---

## Deploy to Vercel

### Option 1: Drag & Drop (Fastest)
1. Go to [vercel.com](https://vercel.com) and sign in
2. Click **"Add New" → "Project"**
3. Drag the entire `makchat` folder onto the upload area
4. Click **Deploy** — done in 30 seconds!

### Option 2: Via GitHub
1. Create a new GitHub repository
2. Push all files:
   ```bash
   git init
   git add .
   git commit -m "MakChat v1 launch 🎓"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/makchat.git
   git push -u origin main
   ```
3. In Vercel: **Import** your GitHub repo → Deploy

### Option 3: Vercel CLI
```bash
npm i -g vercel
cd makchat
vercel
```

---

## Demo Account
- **Email:** `demo@mak.ac.ug`  
- **Password:** `demo1234`

---

## Add App Icons

Place icons in an `/icons` folder:
- `icons/icon-192.png` — 192×192px (required for PWA)
- `icons/icon-512.png` — 512×512px (required for PWA)

Use Makerere University blue (`#003478`) background with white/gold Makerere crest or "M" logo.

---

## College Support

MakChat supports all Makerere colleges:
- COCIS (Computing & Information Sciences)
- CoNAS (Natural Sciences)
- CAES (Agricultural & Environmental Sciences)
- CoBAMS (Business & Management Sciences)
- CEDAT (Engineering, Design, Art & Technology)
- CHS (College of Health Sciences)
- CHUSS (Humanities & Social Sciences)
- SoL (School of Law)
- SoE (School of Education)
- MUBS (Makerere University Business School)
- MakSPH (School of Public Health)

---

## Built by Sematech Developers
Proudly made for Makerere University students.  
*Connecting the Hill of Excellence, one conversation at a time.*
