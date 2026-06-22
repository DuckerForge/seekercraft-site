# SeekerCraft — website

Landing page for **SeekerCraft** (`com.duckerforge.seekercraft`), a Peggle-style physics game built natively for the Solana Mobile Seeker, with SKR token integration.

> Shoot. Build. Conquer.

Live site: **https://duckerforge.github.io/seekercraft-site/** (after Pages is enabled)

## What's here
- `index.html` — single-page site (hero, features, power-ups, how-to-play, SKR, download CTA)
- `styles.css` — arcade neon theme (navy + purple/teal/gold), fully responsive
- `script.js` — tiny scroll-reveal (no dependencies, no build step)
- `assets/` — logo, mascot, app icon, banner, peg & feature icons (from the app)
- `screenshots/` — drop real gameplay captures here to extend the page

## Run locally
Open `index.html`, or:
```bash
python3 -m http.server 8000   # http://localhost:8000
```

## Deploy (GitHub Pages)
Settings → Pages → Source: `Deploy from a branch` → Branch `main` / `/ (root)`.
A `.nojekyll` file is included so all assets are served as-is.

---
Built for the Solana Seeker · © 2026 DuckerForge · X: [@SeekerCraftApp](https://x.com/SeekerCraftApp)
