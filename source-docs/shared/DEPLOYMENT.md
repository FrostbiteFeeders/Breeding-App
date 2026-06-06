# Deployment Guide

Both apps work by simply opening the HTML file in a browser.
For QR code scanning to work across devices, the files must be hosted at a stable URL.

---

## Option 1 — Local Network (Simplest, Free)

Host both files on any computer on your facility's WiFi network.

### Using Python (built into Mac/Linux):
```bash
cd rat-tracker-codex
python3 -m http.server 8080
```
Then access from any device on the same network:
- `http://192.168.1.X:8080/breeding-room/`
- `http://192.168.1.X:8080/maternity-room/`

Replace `192.168.1.X` with the host machine's local IP address.

### Using Node.js:
```bash
npx serve rat-tracker-codex --listen 8080
```

**Pros:** Free, fast, works offline
**Cons:** Host computer must stay on; IP may change

---

## Option 2 — GitHub Pages (Free, Permanent URL)

1. Create a free GitHub account at github.com
2. Create a new repository named `rat-tracker`
3. Upload the contents of this package to the repo
4. Go to **Settings → Pages → Source → main branch / root**
5. Your URLs will be:
   - `https://yourusername.github.io/rat-tracker/breeding-room/`
   - `https://yourusername.github.io/rat-tracker/maternity-room/`

**Pros:** Free, always-on, HTTPS (required for some mobile QR scanners)
**Cons:** Requires internet; data still stored per-device in localStorage

---

## Option 3 — Netlify Drop (Easiest Hosted Option)

1. Go to https://app.netlify.com/drop
2. Drag and drop the `rat-tracker-codex` folder
3. Netlify gives you a URL like `https://random-name-12345.netlify.app`
4. You can set a custom subdomain in settings

**Pros:** Free, instant, HTTPS, no account needed for first deploy
**Cons:** Random URL unless you create an account to customize

---

## Option 4 — Dedicated Tablet/Kiosk

For a wall-mounted tablet in each room:

1. Host via Option 1 or 2
2. Open the URL in Chrome/Safari
3. On Android: Menu → "Add to Home Screen"
4. On iOS: Share → "Add to Home Screen"

This creates a full-screen app icon. Staff can tap it to open directly.

---

## Shared Data Across Devices (Future Enhancement)

Currently data lives in each device's `localStorage`. To sync across devices, a backend is needed.

**Recommended minimal backend:** [Supabase](https://supabase.com) (free tier)
- Replace `localStorage.getItem/setItem` calls with Supabase REST calls
- Each bin becomes a row in a `bins` table
- Real-time updates across all devices

Ask Codex: *"Replace localStorage in breeding-room/index.html with Supabase CRUD calls using this schema: [paste data shape from README]"*

---

## HTTPS Note

QR code scanning on iOS requires HTTPS for hash routing to work correctly.
GitHub Pages and Netlify both provide HTTPS automatically.
For local network hosting, use a tool like [mkcert](https://github.com/FiloSottile/mkcert) to generate a local SSL cert.
