<p align="center">
  <img src="logo.jpg" width="120" alt="BT Terminal logo" />
</p>

<h1 align="center">BT Terminal</h1>

<p align="center">
  A retro pixel-console progress tracker for JEE-style exam prep — Maths, Physics &amp; Chemistry, module by module, exercise by exercise.
</p>

<p align="center">
  <img alt="type" src="https://img.shields.io/badge/type-single--file%20HTML-38B6FF" />
  <img alt="stack" src="https://img.shields.io/badge/stack-vanilla%20JS-4CDE6E" />
  <img alt="storage" src="https://img.shields.io/badge/storage-localStorage%20%2B%20IndexedDB-FF5A36" />
  <img alt="sync" src="https://img.shields.io/badge/sync-Cloudflare%20Worker-F2C94C" />
  <img alt="build" src="https://img.shields.io/badge/build-none%20required-8F9296" />
</p>

---

## ⚡ What is this?

**BT Terminal** is a single-page, no-build-step study dashboard styled like a retro terminal/arcade console (pixel fonts, scanline grid, chunky drop-shadow buttons). Everything runs client-side in the browser and is saved on your device (`localStorage` for progress, `IndexedDB` for PDFs and drawings). An account is **optional**: you can skip it and stay fully local, or sign in to sync across devices through a small Cloudflare Worker.

It's built around one idea: **open the app, see exactly where you stand, log a solved exercise in two clicks, close the app.**

## 🧩 Features

- **📚 Subject → Module → Chapter drill-down** for Maths, Physics, and Chemistry, with progress bars and completion stats at every level
- **✅ Exercise tracking** — log solved counts for EX-1 / EX-2 per chapter against known totals
- **🎯 PYQ (Previous Year Questions) tracking** alongside regular exercises
- **📌 "Today's Focus"** — pin a chapter to the dashboard with quick `+1` buttons and an undo stack
- **🔥 Heatmap view** — a GitHub-style activity heatmap per subject to visualize consistency
- **📅 Calendar & countdowns** — track key dates and see live countdowns to exams/deadlines
- **🕐 Live IST clock** on the dashboard
- **🔁 Revision mode & freeze days** for spaced review and planned breaks
- **⏱️ Pomodoro stats** tracking for focused study sessions
- **💾 Export/backup reminders** — nudges you to export your progress if it's been a while
- **🎨 Distinct color themes** per subject (green/orange/blue) for fast visual scanning
- **☁️ Optional cloud sync** — create an account (or choose "SKIP (LOCAL ONLY)") and your progress, bookmarks and last-read pages sync through your own Cloudflare Worker; a status badge shows the sync state
- **🪪 ACCOUNT card** — a colourful stats card (progress bars and rings) with **Export / Import** backup buttons tucked inside
- **🕹️ Hidden extras** — a command palette (press `F`) and a secret Snake game (arrow-key combo)

## 📖 PDF library & reader

Built for huge lecture PDFs (200 pages / 200 MB and up). The **PDFs** section lets you upload files, search across every bookmark, and resume exactly where you left off.

- **Files stay on your device** in `IndexedDB` (nothing is uploaded anywhere); the library page shows how much browser storage is used
- **Full-screen continuous scroll** — no next/prev buttons. Only pages near the viewport are rendered and far-away pages are freed, so big files stay light
- **Bookmarks** with a title, short description, page range and a **colour each**; coloured rails run beside the pages a bookmark covers. Press `+` (or `B`) to start one and fill in the dropdown form
- **Side panel** in the page gaps listing all bookmarks with expandable descriptions, a filter box, and a hide/show toggle
- **Saved progress** — the last page is remembered per PDF and synced with your account
- **Reader controls** — zoom, fit-to-width (`W`), page jump, **INVERT** (dark mode for pages), resizable top bar (drag the edge) with a reset button
- **Compact bar & backup banner** with a dismiss (✕) button

### ✏️ Drawing on pages

Press **DRAW** (or `D`) to open the drawing bar. Mouse/PC only.

- **Tools:** PEN (`P`), HIGHLIGHT (`H`), ERASER (`E`) and TEXT (`T`)
- **Size sliders** — each tool remembers its own size; the eraser circle resizes live
- **Colours:** default swatches plus a **rainbow pixel-style picker** (colour square, hue strip, hex box) with *ADD TO PALETTE*. Custom colours last until you reload and are never saved or synced. Works for pen, highlighter and text
- **Eraser:** pixel eraser (rubs out parts of a line) or LINE mode (removes the whole line); it also deletes a text item it touches
- **Text:** click a page and type — `Enter` to finish, `Shift+Enter` for a new line, `Esc` to cancel, click existing text to edit it
- **Undo / redo** (`Ctrl+Z` / `Ctrl+Y`) and **CLEAR PAGE**
- **Saved per page**, glued to the page at any zoom; stored in `IndexedDB`, included in backups, and synced to the cloud while they stay under a size limit
- **EXPORT PDF** — downloads a copy of the original PDF with your drawings and text added as real vector marks (handles cropped and rotated pages)

## 🚀 Getting started

No installation, no dependencies, no build tools.

```bash
git clone https://github.com/<your-username>/bt-terminal.git
cd bt-terminal
```

Then just open `index.html` directly in a browser — or serve it locally:

```bash
python3 -m http.server 8000
# visit http://localhost:8000/index.html
```

## 🗂️ Project structure

```
bt-terminal/
├── index.html         # the entire app: markup, styles, and logic in one file
└── logo.jpg           # app icon / favicon
```

## 💽 Data & privacy

Progress (exercises, PYQs, countdowns, pins, heatmap history, Pomodoro stats) lives in your browser's `localStorage`. PDF files and their drawings live in `IndexedDB`, **on that device only**.

- **Local only:** if you skip the account, nothing is sent to a server.
- **Signed in:** progress, bookmarks and last-read pages sync to your Cloudflare Worker. PDF files are never uploaded, and drawings sync only while small enough.
- Clearing browser data or switching browsers/devices loses anything not synced, so back up regularly with **EXPORT** (inside the ACCOUNT card) or the in-app **EXPORT NOW** prompt. Backups include bookmarks and drawings, not the PDF files.

## 🛠️ Tech stack

- Vanilla JavaScript (no framework, no bundler)
- `VT323` and `Press Start 2P` (Google Fonts) for the terminal/pixel aesthetic
- CSS custom properties for the subject-specific color themes
- Browser `localStorage` and `IndexedDB` for persistence
- [PDF.js](https://mozilla.github.io/pdf.js/) for rendering PDFs and [pdf-lib](https://pdf-lib.js.org/) (loaded only when exporting) for marked-up PDFs
- A small Cloudflare Worker for optional account sync

## 🤝 Contributing

Issues and pull requests are welcome — since it's a single HTML file, most changes are a straightforward diff. Please keep the no-build-step philosophy intact.

## 📄 License

© 2026 Tanmay Rastogi. All rights reserved.

This code is made available for personal, local viewing and use only.
You may NOT:
  - Host this application publicly (as-is or modified)
  - Redistribute, sublicense, or share copies of this code
  - Sell or commercially exploit this code or any derivative of it
Any other use requires prior written permission from the author.
