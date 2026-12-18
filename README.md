# 📅 Campus Events Board

> **Top 1% Software | Most Advanced Features | Real-Life Usable | Accessible for Developers Worldwide**

A professional-grade campus events board where every club event lives in one place. Track events by club, date, RSVP count, share events with friends, and get AI-powered event descriptions from just 5 words — built using the **Vibe Coding** one-feature-a-day method.

**Live Demo:** https://student-souravpatra.github.io/Campus-Events-Board/  
**Source Code:** https://github.com/student-SouravPatra/Campus-Events-Board

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=GitHubPages&logoColor=white)](https://pages.github.com/)
[![Accessibility WCAG 2.1](https://img.shields.io/badge/a11y-WCAG%202.1-blue?style=for-the-badge)](https://www.w3.org/WAI/WCAG21/quickref/)
[![MIT License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

---

## 🎯 Overview

**Campus Events Board** is a production-ready, world-class campus event management application designed for students, club leaders, and campus organizations worldwide. It helps students discover campus events, RSVP to activities, and stay connected with club happenings — all in one accessible, beautiful interface.

Whether you're a club president organizing events or a student looking for things to do on campus, this board scales with you — from your first event to a full campus calendar.

**No server. No account. No tracking. Just open `index.html` and start posting events.**

---

## 🚀 Features (Days 1-10 Complete)

| Day | Feature | Status | Description |
|-----|---------|--------|-------------|
| 1 | **Add Event** | ✅ Complete | Add events with name, club, date, time, and description |
| 2 | **Edit & Delete** | ✅ Complete | Full CRUD with professional modal dialogs and confirmation |
| 3 | **RSVP Tracking** | ✅ Complete | "I'm Going" button with per-event attendance counter |
| 4 | **Share Events** | ✅ Complete | Generate shareable links for each event |
| 5 | **AI Description** | ✅ Complete | AI writes event description from just 5 words |
| 6 | **Dark Mode** | ✅ Complete | Persisted light/dark theme with smooth transitions |
| 7 | **CSV/JSON Export** | ✅ Complete | Download all events data for backup or analysis |
| 8 | **Search & Filter** | ✅ Complete | Search by name/club, filter by club and date range |
| 9 | **Full CRUD Modals** | ✅ Complete | Professional edit/delete dialogs with validation |
| 10 | **Accessibility** | ✅ Complete | WCAG 2.1 compliant, ARIA labels, keyboard navigation |

---

## 📋 End-to-End Field Documentation

### Add Event Form

| Field | Type | Required | Description | Validation |
|-------|------|----------|-------------|------------|
| **Event Name** | `text` | ✅ Yes | Name of the campus event | Max 100 characters, cannot be empty |
| **Club** | `select` | ✅ Yes | Club hosting the event | Must select from dropdown |
| **Event Date** | `date` | ✅ Yes | Date of the event | Must be today or future |
| **Event Time** | `time` | ❌ No | Time of the event | Defaults to 18:00 |
| **Description** | `textarea` | ❌ No | Event description (AI can expand from 5 words) | Max 500 characters |

### Edit Modal Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| **Event Name** | `text` | ✅ Yes | Edit the event name |
| **Club** | `select` | ✅ Yes | Change the hosting club |
| **Event Date** | `date` | ✅ Yes | Edit the event date |
| **Event Time** | `time` | ❌ No | Edit the event time |
| **Description** | `textarea` | ❌ No | Edit the event description |

### Delete Confirmation

| Element | Description |
|---------|-------------|
| **Event Name** | Shows the name of the event to be deleted |
| **Warning Text** | Explains that the action cannot be undone and RSVPs will be lost |
| **Cancel Button** | Closes the dialog without deleting |
| **Delete Permanently Button** | Removes the event from localStorage |

### RSVP Button

| State | Description |
|-------|-------------|
| **"I'm Going"** | User has not RSVPed — click to join |
| **"✅ Going"** | User has RSVPed — click to remove |

### Statistics Dashboard

| Stat | Description | Calculation |
|------|-------------|-------------|
| **Total Events** | Number of events on campus | Count of all event entries |
| **Active Clubs** | Number of unique clubs | Count of distinct club values |
| **Total RSVPs** | Total students attending | Sum of all rsvpCount values |
| **Upcoming Events** | Events happening today or later | Count of events with date >= today |

---

## 🛠️ Tech Stack

```
Frontend:  HTML5 | CSS3 | Vanilla JavaScript (ES6+)
Storage:   Browser localStorage (per-user, no server needed)
Deployment: GitHub Pages (free, HTTPS)
Accessibility: WCAG 2.1 AA, ARIA, keyboard navigation, screen reader support
Methodology: Vibe Coding — One Feature a Day
License: MIT
```

---

## 📁 Project Structure

```
campus-events-board/
├── index.html      # Semantic HTML5 with ARIA attributes, modals, skip link
├── style.css       # Modular CSS with CSS variables, dark theme, responsive design
├── script.js       # All 10 days of logic with JSDoc, production-grade error handling
├── README.md       # Project documentation (this file)
├── .gitignore      # Git ignore rules
└── LICENSE         # MIT License
```

---

## 🏃‍♂️ Quick Start

### Run Locally

```bash
# Clone the repository
git clone https://github.com/student-SouravPatra/Campus-Events-Board.git

# Navigate to project folder
cd Campus-Events-Board

# Open in browser
start index.html          # Windows
open index.html           # macOS
xdg-open index.html       # Linux
```

Or simply double-click `index.html` — **no build step, no dependencies, no server required**.

### Live Demo

🌐 **https://student-souravpatra.github.io/Campus-Events-Board/**

---

## 🧠 How It Works

### Event Management
Add campus events with name, club, date, time, and optional description. Events are automatically sorted by date (soonest first) and displayed with club tags, RSVP counts, and share buttons.

### RSVP System
Students can RSVP to events with one click. The RSVP count updates in real-time and persists in localStorage. Users can also remove their RSVP.

### Share Links
Each event has a shareable link that can be copied and sent to friends via WhatsApp, email, or social media.

### AI Description Writer
Type 5 words (e.g., "tech talk AI future") and the AI will expand it into a full event description using creative templates.

### Data Persistence
All data is stored in your browser's `localStorage`. It survives page refreshes and browser restarts. No account needed, no server, no tracking.

### CSV Export
Export all your events data for backup, analysis, or importing into other tools.

---

## ♿ Accessibility Features (WCAG 2.1 AA)

| Feature | Implementation |
|---------|---------------|
| Color Contrast | Meets WCAG 2.1 AA contrast ratios in both light and dark themes |
| ARIA Labels | All interactive elements have descriptive aria-labels |
| Keyboard Navigation | Full Tab order, Enter to activate, Escape to close modals |
| Screen Reader | Live region announcements for dynamic changes (add, edit, delete, RSVP, filter) |
| Skip to Content | Link at top of page for keyboard users |
| Focus Management | Focus traps in modals, visible focus indicators |
| Reduced Motion | Respects `prefers-reduced-motion` system preference |
| Print Styles | Optimized stylesheet for printing event lists |

---

## 🧪 Testing Checklist

- [ ] Add an event → appears in list, stats update immediately
- [ ] Add multiple events → sorted by date (soonest first)
- [ ] Edit an event → modal opens, changes saved and reflected
- [ ] Delete an event → confirmation dialog, removed from list
- [ ] Clear all → bulk delete with confirmation dialog
- [ ] Search events → filters in real-time as you type
- [ ] Filter by club → Coding Club, AI & ML, Robotics, etc.
- [ ] Filter by date → Today, This Week, This Month, Upcoming
- [ ] RSVP to an event → count increments, button shows "Going"
- [ ] Toggle dark mode → theme changes and persists on refresh
- [ ] Export CSV → downloads valid CSV file with all data
- [ ] Refresh page → data still there (localStorage persistence)
- [ ] Keyboard navigation → Tab, Enter, Escape all work
- [ ] Screen reader → ARIA announcements work for all actions
- [ ] Mobile responsive → works on all screen sizes (320px+)
- [ ] Empty event name → validation error
- [ ] Past date → shows validation error
- [ ] AI description → expands 5 words into full text

---

## 👨‍💻 Author

**Sourav Patra**  
Top 1% Developer | Coder | Builder | AI/ML Enthusiast

- 🌐 GitHub: [@student-SouravPatra](https://github.com/student-SouravPatra)
- 📱 Instagram: [@codingdil](https://instagram.com/codingdil)
- 📧 Email: patrasourav741@gmail.com

---

## 📄 License

MIT License — Free for personal and commercial use.

---

## 🏆 Why This Project Stands Out

| Typical Tutorial Project | Campus Events Board |
|-------------------------|-------------------|
| Copied from a video | Built from scratch with full understanding of every line |
| Breaks on first bug | Tested edge cases, validation built-in |
| Not deployed | Live on GitHub Pages with HTTPS |
| No methodology | Follows proven One-Feature-a-Day method |
| Single feature | **10 days of complete, production-ready features** |
| Not accessible | WCAG 2.1 compliant, screen reader ready |
| No RSVP system | Full RSVP tracking with counts |
| No share links | Shareable links for every event |
| No AI description | AI expands 5 words into full descriptions |
| No documentation | Comprehensive end-to-end field documentation |

---

> *"Pick one idea and build day 1 today."* — @codingdil

**Built with ❤️ using Vibe Coding | Deployed on GitHub Pages | Top 1% Developer Implementation | Accessible for Developers Worldwide**