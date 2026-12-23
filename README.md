# Ashikur Zaman Rafi & Sanjida Akter Maysha — Wedding Invitation Website

A single-page digital wedding invitation for **Ashikur Zaman Rafi** and **Sanjida Akter Maysha** — Friday, 25 December 2026, Hotel Holiday Xpress, Dhaka, Bangladesh.

**Live site:** https://cyberguy24.github.io/rafi-maysha-wedding/

---

## About

This is a static, mobile-first invitation page where guests can:

- Open a golden "envelope" cover to reveal the invitation
- See the couple's names, wedding date and a live countdown (Bangladesh Standard Time)
- View the wedding venue with a Google Maps directions link
- Add the wedding to their calendar (downloadable `.ics` file or Google Calendar)
- Read Quranic verses and blessings
- Browse a swipeable photo gallery of the groom and bride
- Toggle soft background music that fades down while reading the verses

The page is a single self-contained `index.html` (inline CSS and vanilla JavaScript). There is no build step and no framework.

## Tech stack

| Layer | Technology |
|---|---|
| Markup | HTML5, semantic sections, ARIA labels |
| Styling | Plain CSS (custom properties, responsive layout, `prefers-reduced-motion` support) |
| Behaviour | Vanilla JavaScript (countdown, Web Audio volume fade, gallery scroll-snap) |
| Fonts | Google Fonts — Cormorant Garamond & Amiri |
| Hosting | GitHub Pages (static) |
| Deployment | GitHub Actions (`actions/deploy-pages`) |

## Project structure

```
rafi-maysha-wedding/
├── index.html               # The complete invitation page (HTML + CSS + JS)
├── images/
│   ├── groom.jpg            # Groom portrait (gallery + blurred hero background)
│   └── bride.jpg            # Bride portrait (gallery + blurred hero background)
├── assets/
│   └── music.mp3            # Background music
├── favicon.ico              # Classic favicon (16/32 px)
├── favicon-192.png          # High-resolution favicon
├── apple-touch-icon.png     # iOS home-screen icon (180×180)
├── social-preview-v2.jpg    # Open Graph / Twitter preview image (1200×630)
├── .github/workflows/
│   └── deploy-pages.yml     # Automatic GitHub Pages deployment
├── .gitignore
└── README.md
```

## Run locally

Because all asset paths are relative, you can preview the site with any static file server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

(Opening `index.html` directly in a browser also works for most features, but music and fonts behave best through a local server.)

## Deployment

Every push to `main` automatically deploys the site to GitHub Pages via `.github/workflows/deploy-pages.yml`:

1. Checks out the repository
2. Configures GitHub Pages
3. Uploads the whole site folder as the deployment artifact
4. Deploys it with `actions/deploy-pages`

You can also trigger a deployment manually from **Actions → Deploy wedding website to GitHub Pages → Run workflow**.

**GitHub Pages setting:** Settings → Pages → Source = **GitHub Actions**.

> The site was originally prepared for Netlify. The canonical URL, Open Graph URLs and social preview URLs in `index.html` now point to the GitHub Pages address.

## Editing guide

- **Wedding date for the countdown:** search `index.html` for `const end=Date.parse(...)` (UTC+6 / Bangladesh time).
- **Venue / directions / calendar links:** in the `#details` section of `index.html`.
- **Photos:** replace `images/groom.jpg` and `images/bride.jpg` (keep the same file names, or update the `src` attributes and the `width`/`height` attributes).
- **Music:** replace `assets/music.mp3` (keep the same file name).
- **Link preview (social share):** update the `<link rel="canonical">`, `og:url`, `og:image`, `og:image:secure_url` and `twitter:image` meta tags in `<head>`, plus `social-preview-v2.jpg` if desired.

## Privacy

This repository contains only the public invitation website — no analytics, trackers, cookies, credentials or API keys. The gallery photos contain no EXIF location metadata.

## Credits

Designed and prepared for the wedding of Ashikur Zaman Rafi & Sanjida Akter Maysha. Fonts by Google Fonts (SIL Open Font License).
