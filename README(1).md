# BagSense ✈️

A smart baggage tracking web app I built as a personal project. The idea was simple — what if you could scan your boarding pass and track your bags in real time, right from your browser? No app install, no sign-up, just open and go.

---

## What it does

- **Scan your boarding pass** — point your camera at the barcode/QR and it auto-fills your flight details. No camera? There's a demo mode too.
- **Track your bags live** — visual step-by-step progress from check-in all the way to the baggage carousel
- **Flight dashboard** — live clock, flight status, and altitude display (yes, it cycles 😄)
- **User profile** — save your name and details so it remembers you next time
- **PIN protection** — optional 4-digit PIN with an OTP verification flow
- **Notification & display settings** — tweak animations, compact mode, and what alerts you want
- **Custom cursor** — an air-current style cursor that flips between gold and white depending on what's behind it

---

## Built with

Just the basics — no frameworks, no build tools, no npm install.

- HTML, CSS, Vanilla JS
- Canvas API for the cursor
- localStorage for saving your profile and settings

---

## File structure

```
BagSense/
├── index.html     # Structure & markup
├── style.css      # All the styles
├── app.js         # All the logic
└── README.md
```

---

## Running it locally

```bash
git clone https://github.com/your-username/bagsense.git
cd bagsense
# Just open index.html in your browser — that's it!
```

---

## Live demo (GitHub Pages)

1. Push to GitHub
2. Go to **Settings → Pages → Source → main branch → / (root)**
3. Live at `https://your-username.github.io/bagsense` 🎉

---

## A few things worth knowing

- Everything is stored in your browser's localStorage — no server, no database, no data leaving your device
- The custom cursor is desktop-only and automatically disables itself on touch devices
- Camera access is optional — the demo mode works just fine without it

---

*Built by me, for my portfolio. Feel free to explore the code!*
