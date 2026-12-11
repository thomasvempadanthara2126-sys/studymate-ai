# StudyMate AI

StudyMate AI is a modern, responsive, AI-powered student productivity dashboard built with **HTML5**, **CSS3**, and modular **vanilla JavaScript (ES Modules)**. It features a futuristic dark interface with deep black, navy blue, and purple gradient styling, smooth animations, and persistent `localStorage` data storage.

---

## Features

1. **Dashboard**
   - Personalized greeting with live study summary
   - KPI cards for Total Study Hours, Today's Study Tasks, Pending Assignments, and Completed Tasks
   - Built-in **Focus Timer** (25m / 45m / 15m presets) that logs study sessions directly to your progress
   - Quick action buttons, Today's Overview, Upcoming Deadlines, Recent Notes, and Daily Goal Progress

2. **AI Study Assistant**
   - Modern conversational chat interface with subject context selector and prompt starter chips
   - Smart workspace-aware responses (can plan your day from your actual tasks and assignments)
   - Copy-to-clipboard button, persistent chat history, and clear conversation control
   - Prepared for secure **Gemini API** backend proxy integration (`/api/gemini`)

3. **Study Planner**
   - Create study tasks with subject, priority, date, time, and duration
   - Full inline form validation and empty states
   - Filter by status (`All`, `Today`, `Pending`, `Completed`), filter by subject, and live search
   - Mark tasks completed or delete tasks, saved automatically in `localStorage`

4. **Notes Manager**
   - Create, edit, pin, and delete study notes
   - Real-time search across title, subject, and content
   - Organize and filter notes by subject chips
   - One-click **Ask AI** button to send a note to the AI Study Assistant

5. **AI Quiz Generator**
   - Enter any subject or topic (or select quick topic chips) with difficulty and question count
   - Interactive multiple-choice quiz flow with instant scoring, grade feedback, and answer explanations
   - Saves recent quiz attempts and scores to `localStorage`

6. **Assignment Tracker**
   - Add and edit assignments with course/subject, priority, deadline date/time, and notes
   - Automatic status badges (`Overdue`, `Due Today`, `Due in Xd`, `Completed`)
   - Filter by `All`, `Pending`, `Completed`, or `Overdue` plus search

7. **Progress Dashboard**
   - Weekly Study Hours bar chart and Subject Breakdown donut chart rendered on HTML5 `<canvas>`
   - Task, Assignment, Weekly Target, and Quiz Mastery progress bars
   - Recent study sessions log with `+ Log Session` modal

8. **Profile & Settings**
   - Edit student profile (name, major, academic level, daily study goal, focus mantra)
   - Switch futuristic accent themes (`Cosmic Purple`, `Midnight Cyan`, `Aurora Emerald`, `Nebula Rose`)
   - Toggle smooth animations, compact layout density, and toast notifications
   - Export/Import workspace backups as JSON, load sample data, or reset workspace

---

## Project Structure

```text
studymate-ai/
├── index.html
├── README.md
├── css/
│   └── styles.css
└── js/
    ├── app.js
    ├── storage.js
    ├── utils.js
    ├── modules/
    │   ├── assignments.js
    │   ├── assistant.js
    │   ├── dashboard.js
    │   ├── notes.js
    │   ├── planner.js
    │   ├── progress.js
    │   ├── quiz.js
    │   └── settings.js
    └── services/
        ├── firebase-config.js
        └── gemini-service.js
```

---

## How to Run Locally

Because StudyMate AI uses native JavaScript ES Modules (`<script type="module">`), serve the folder over a local HTTP server rather than opening `index.html` via `file://`.

### Option 1: Using Node.js (Recommended)
```bash
cd studymate-ai
npx serve .
```
Then open the printed `http://localhost:...` URL in your browser.

### Option 2: Using VS Code Live Server
1. Open the `studymate-ai` folder in VS Code.
2. Right-click `index.html` and select **Open with Live Server**.

### Option 3: Using Python
```bash
cd studymate-ai
python -m http.server 8080
```
Then visit `http://localhost:8080`.

---

## Future Integrations (Security Best Practices)

### Connecting Gemini API Safely
- Never put a Gemini API key in client-side JavaScript.
- Create a small backend endpoint (e.g., `/api/gemini` using Node/Express, Cloud Functions, or Netlify/Vercel serverless functions) that reads `process.env.GEMINI_API_KEY`.
- Set `useBackendProxy: true` in `js/services/gemini-service.js`.

### Connecting Firebase Auth & Firestore
- Populate `FIREBASE_PLACEHOLDER_CONFIG` in `js/services/firebase-config.js` with your Firebase Web App config (via build/runtime configuration).
- Enable Firebase Authentication and Firestore Security Rules so each user can only read/write their own `users/{uid}` documents.
