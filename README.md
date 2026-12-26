# TextDrive — No Texting While Driving! (Landing Page)

[![Live Site](https://img.shields.io/badge/Live_Site-Render-22c55e?style=for-the-badge&logo=render)](https://textdriveapp.onrender.com/)
[![Google Play](https://img.shields.io/badge/Google_Play-TextDrive-00E676?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.smalltalkapps.textdrive)
[![Studio](https://img.shields.io/badge/Studio-smalltalkapps.art-FFBE3B?style=for-the-badge)](https://smalltalkapps.art/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

Official web landing page for **TextDrive** (*No Texting While Driving!*), the hands-free Android auto-responder and voice message reader built by [SmallTalk Apps](https://smalltalkapps.art/). Engineered in pure static **HTML5, CSS3, and JavaScript** with zero backend dependencies.

Hosted live at **[https://textdriveapp.onrender.com/](https://textdriveapp.onrender.com/)**.

---

![TextDrive Web Preview](og-preview.png)

---

## Table of Contents

- [About The Project](#about-the-project)
- [Key Features](#key-features)
- [Getting Started](#getting-started)
- [Deployment](#deployment)
- [Community & Contributing](#community--contributing)
- [Security & Privacy](#security--privacy)
- [License](#license)

---

## About The Project

This repository hosts the responsive product landing page, Google Play showcase, privacy disclosures, and verified Android App Links configuration for the TextDrive Android application (`com.smalltalkapps.textdrive`).

### Key Features

- **Pure Static Stack**: Zero server runtime, build tools, or third-party trackers.
- **Universal Compatibility**: Works directly from `index.html` or any static edge host (Render, GitHub Pages, Cloudflare Pages, Netlify, Vercel).
- **WebGL Particle Starfield**: Lightweight Three.js background respecting `prefers-reduced-motion` and tab visibility state.
- **Responsive Glassmorphic UI**: High-contrast, mobile-first styling with semantic landmarks and keyboard navigation.
- **SEO & App Links Ready**: Includes Open Graph, Twitter Cards, canonical tags, Schema.org JSON-LD (`SoftwareApplication` + `FAQPage`), and `.well-known/assetlinks.json`.

---

## Getting Started

No build step or package installation is required.

```bash
git clone https://github.com/tripping-alien/textdrive_web.git
cd textdrive_web

# Preview locally with Python:
python -m http.server 8000
```

Open `http://localhost:8000` in your browser.

---

## Deployment

Pre-configured for zero-config static deployment:
- **Render**: Deploys automatically via `render.yaml` (`https://textdriveapp.onrender.com/`).
- **GitHub Pages**: Deploy from `main` branch (`/ (root)`).

---

## Community & Contributing

Contributions to accessibility, SEO metadata, and responsive styling are welcome!
- Review [CONTRIBUTING.md](CONTRIBUTING.md)
- Follow our [Code of Conduct](CODE_OF_CONDUCT.md)

---

## Security & Privacy

- **App Privacy Policy**: [https://smalltalkapps.art/privacy-policy.html](https://smalltalkapps.art/privacy-policy.html)
- **Vulnerability Disclosure**: Please see [SECURITY.md](SECURITY.md).

---

## License

Copyright (c) 2025–2026 SmallTalk Apps. Licensed under the [MIT License](LICENSE).
