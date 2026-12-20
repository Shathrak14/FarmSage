# Project Sage — Deployable Website Folder

This folder is ready to publish as a live, mobile-friendly HTTPS website (and installable PWA) for your competition.

## Files Included
- `index.html` — Full **Project Sage** web app (20 crops, Sage AI guide, 5 languages, 4 themes, cropping ideas, weather risk engine, profit calculator, irrigation guide, task planner, voice & read-aloud)
- `manifest.json` — Progressive Web App (PWA) manifest for "Add to Home Screen" on phones
- `icon.svg` — App icon & browser tab favicon
- `sw.js` — Offline-first service worker (activates on HTTPS / localhost)

## Fastest Way to Get a Live Website Link (Under 2 Minutes)

### Option 1: Netlify Drop (No coding required)
1. Go to **https://app.netlify.com/drop** (create a free account if asked).
2. Drag and drop this entire **`project-sage-website`** folder onto the page.
3. Netlify instantly gives you a live **`https://...netlify.app`** link you can submit to judges and open on any phone!
4. *(Tip: In Site settings → Change site name, rename it to something like `project-sage-ai`!)*

### Option 2: GitHub Pages (Free forever)
1. Create a new public GitHub repository named `project-sage`.
2. Upload the 4 web files (`index.html`, `manifest.json`, `icon.svg`, `sw.js`).
3. Go to **Settings → Pages → Branch: `main` / `/ (root)` → Save**.
4. Your website goes live at `https://<your-username>.github.io/project-sage/`.

### Option 3: Vercel
1. Go to **https://vercel.com/new** and import your GitHub repo (or use the Vercel CLI).
2. No build step needed — Framework Preset: **Other**.

## Why HTTPS Matters for Competition Demos
When hosted on HTTPS (`netlify.app`, `github.io`, `vercel.app`):
- Works on **every phone, tablet, and laptop**
- Enables **Sage's microphone voice input (`🎤`)** on mobile browsers
- Enables **"Add to Home Screen"** (looks like a native app!)
- Works offline after the first visit thanks to `sw.js`
