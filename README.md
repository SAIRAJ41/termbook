# Termbook

A student tracker for college life. Timetable, attendance, assignments, exams, marks and CGPA, a study timer, expenses, notes and to-dos are all on one page. It works on mobile and laptop.

![Termbook on a laptop](docs/today-laptop.png)

## The idea

A college student's semester is usually spread across a notebook, a WhatsApp group, a spreadsheet and memory. Termbook puts it in one place and opens on **today**, so the questions you ask every day get answered at a glance:

- Which classes do I have today, and can I afford to miss one?
- What's due soon, and what's already overdue?
- How many days until the next exam, and how much of the syllabus have I revised?
- What's my SGPA and CGPA?
- How much have I studied this week, and where did my pocket money go?

## Features

| Tab | What it does |
|---|---|
| **Today** | Today's classes with Present/Absent buttons, work due soon, next exam countdown, attendance alerts, quick to-dos, study time today |
| **Timetable** | Weekly lectures, labs and tutorials with times and rooms |
| **Attendance** | % per subject and overall against your target (default 75%), with "you can miss N more" or "attend the next N in a row" |
| **Assignments** | Assignments, lab write-ups and projects with due date, priority, done/pending filter and overdue flags |
| **Exams** | Countdown cards with a syllabus checklist for each paper |
| **Marks & CGPA** | Courses with credits and grades per semester, SGPA per semester, overall CGPA, internal test scores |
| **Study timer** | Pomodoro timer (25/5, 50/10, 90/15 or custom) that logs sessions by itself, 7-day chart, streak, time per subject |
| **Expenses** | Spending by month and category against a monthly budget |
| **Notes & to-do** | Notes per subject (saved as you type, searchable) and a to-do list |
| **Setup** | Subjects and colours, name, semester, attendance target, budget, currency, backup and restore |

Deleting something shows an **Undo** for a few seconds. The app starts with sample data so you can see how it works. **Start fresh** clears it.

## Works on mobile and laptop

Termbook is one responsive page that runs in any modern browser (Chrome, Edge, Firefox, Safari):

- **Laptop:** two-column layout.
- **Phone:** columns stack, class rows wrap, and the tabs scroll sideways.

<img src="docs/today-mobile.png" alt="Termbook on a phone" width="300">

## Run it

```bash
git clone https://github.com/SAIRAJ41/termbook.git
cd termbook
```

Then do one of these:

- **Laptop only:** double-click `index.html`.
- **Laptop and phone on the same Wi-Fi:**
  ```bash
  python -m http.server 8000
  ```
  Open `http://localhost:8000` on the laptop, and `http://<your-laptop-ip>:8000` on the phone.
- **Anywhere, with a link:** turn on GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root). The site URL then works on any device.

There's no build step and nothing to install.

## Where your data lives

- **In the browser.** Everything is saved in `localStorage` under the key `termbook.v1`, separately for each browser and device. There's no server and no sign-up.
- **Moving data between devices.** Setup → **Copy backup** on one device, then paste it into **Restore** on the other.
- **As a Claude artifact.** When the page is published as a Claude artifact with the `db` and `user` capabilities, a signed-in user's data also syncs to their own private storage (`data/users/<id>/termbook`). It then follows them between phone and laptop. Other people who open the shared link get their own separate tracker.

## How the numbers work

**Attendance.** With target `T` (for example 0.75), classes attended `a` and total classes `t`:

- You can miss `floor(a / T − t)` more classes and stay at the target.
- If you're below the target, attend the next `ceil((T·t − a) / (1 − T))` classes in a row to get back to it.

**SGPA and CGPA** are credit-weighted: `Σ(credits × grade points) / Σ credits`, per semester for SGPA and across all semesters for CGPA.

**Grade points:** O 10, A+ 9, A 8, B+ 7, B 6, C 5, P 4, F 0. If your university uses a different scale, change the `GR` array in `index.html`.

## Design

| Colour | Hex | Share | Used for |
|---|---|---|---|
| Clotted Cream | `#D3C7B3` | 60% | Page background, cards (lighter tints) |
| Spruce Velvet | `#1B412F` | 30% | Top bar, buttons, times and big numbers |
| Heirloom Tomato | `#EE4129` | 10% | Warnings, overdue tags, below-target attendance, timer breaks |

Fonts: **Archivo** (wide, headings and numbers) and **Inter** (body), from Google Fonts. Offline, the page falls back to system fonts.

## Tech

- One self-contained `index.html`: HTML, CSS and vanilla JavaScript, with no framework, build step or dependencies.
- The app state is a single JSON object. Every view is rendered from it, and all user text is escaped before it goes into the page.

```
termbook/
├── index.html   # the whole app
├── README.md
└── docs/        # screenshots
```

## Roadmap

- **Jarvis-style assistant:** ask about your day, deadlines and notes by text or voice.
- **Installable app (PWA):** home-screen install and offline use.
- **Reminders:** notifications before classes and deadlines.

## Screenshots

| Attendance | Marks & CGPA | Study timer |
|---|---|---|
| ![Attendance](docs/attendance-laptop.png) | ![Marks and CGPA](docs/marks-laptop.png) | ![Study timer](docs/study-laptop.png) |
