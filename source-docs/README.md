# Rat Room Tracker — Codex Build Package

A QR-code-based daily logging system for rodent breeding and maternity rooms.
Both apps are self-contained single-file HTML applications — no build tools, no backend, no dependencies to install.

---

## Project Structure

```
rat-tracker-codex/
├── README.md                        ← This file
├── breeding-room/
│   ├── index.html                   ← Breeding Room app
│   └── README.md                    ← Breeding Room docs
├── maternity-room/
│   ├── index.html                   ← Maternity Room app
│   └── README.md                    ← Maternity Room docs
└── shared/
    ├── DEPLOYMENT.md                ← How to host & deploy
    ├── QR_LABEL_GUIDE.md            ← Label printing instructions
    └── CODEX_PROMPTS.md             ← Prompts for future AI modifications
```

---

## Quick Start

1. Open `breeding-room/index.html` in any modern browser — it works immediately.
2. Open `maternity-room/index.html` the same way.
3. To use QR scanning on mobile, host both files (see `shared/DEPLOYMENT.md`).

---

## Tech Stack

| Layer | Technology |
|---|---|
| UI | Vanilla HTML/CSS/JS — no framework |
| Fonts | Google Fonts (Syne + DM Mono) via CDN |
| QR Generation | qrcodejs via cdnjs CDN |
| Data Storage | Browser `localStorage` (per-device) |
| Export | CSV download (built-in) |

---

## Apps at a Glance

### Breeding Room
- 6 Racks × 60 Bins = **360 bins** (R1B1 → R6B60)
- Tracks: Males, Females, Pulled Females, Pinkies, Deaths
- Color-coded rack tabs

### Maternity Room
- **10S** — 3 Racks × 30 Bins = 90 bins → tracks Babies Pulled
- **55S** — 5 Racks × 18 Bins = 90 bins → tracks Babies Pulled
- **50S** — 3 Racks × 32 Bins = 96 bins → tracks Females + Babies Pulled
- Total: **260 bins** (MR1/10S/B1 format)

---

## Data & Privacy

All data is stored locally in the browser via `localStorage`. Nothing is sent to any server.
To share data across devices, use the **CSV Export** button and import manually, or migrate to a hosted backend (see `DEPLOYMENT.md`).
