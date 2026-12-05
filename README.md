# Danilo L. — Portfolio

Personal portfolio of Danilo L., a senior front-end developer (React & Next.js) from Serbia. This repository holds the production build of the site and is served directly by GitHub Pages.

**Live site:** https://danilo3110.github.io/

![Portfolio preview](og-image.png)

## Features

- One-page site with sections for About, Services, Skills, Experience, Projects, Education and Contact.
- English and Serbian versions with a language switch. The site opens in Serbian for browsers set to Serbian, otherwise in English, and remembers the choice.
- Light and dark theme that follows the system setting until the visitor picks one. The theme is applied before first paint, so there is no flash.
- Projects section with client work (government, EU-funded and commercial projects) and side projects, with live links where the project is public and screenshot galleries.
- Contact form with validation, sent through EmailJS, plus a "Show email" button that reveals the address on demand.
- Small rule-based assistant that answers common questions (skills, projects, availability, contact) from the site's own content. No external AI service is called.
- Accessibility basics: skip link, labelled navigation, a screenshot gallery that works with the keyboard (arrow keys, Esc) and `prefers-reduced-motion` support.
- Code splitting: the Projects and Contact sections load as separate chunks.

## Tech stack

The stack below is taken from the built bundle and the site footer ("Built with React, TypeScript & Vite").

| Area | Tools |
|---|---|
| UI | React 19, TypeScript |
| Build | Vite |
| i18n | react-intl (FormatJS) |
| Animation and icons | Framer Motion, Lucide |
| Forms | React Hook Form, Zod, EmailJS |
| Fonts | Inter and Space Grotesk, self-hosted |
| Hosting | GitHub Pages |

## Getting started

There is no `package.json` here: the repository contains only built files. The source code is maintained privately.

Asset paths are absolute (`/assets/...`), so the site must be served from the root of a web server. Opening `index.html` from the file system will not work. Any static file server will do, for example:

```bash
git clone https://github.com/Danilo3110/danilo3110.github.io.git
cd danilo3110.github.io
python -m http.server 8080
```

Then open http://localhost:8080/.

## Project structure

```
.
├── index.html               # entry page (Vite build output)
├── assets/                  # hashed JS/CSS bundles, fonts and project screenshots (WebP)
├── manifest.webmanifest     # web app manifest
├── og-image.png             # social preview image
├── favicon.svg, apple-touch-icon.png, robots.txt
├── .nojekyll                # tells GitHub Pages to serve files as-is
├── rhmz-demo/               # separate sub-site (see below)
└── .github/workflows/
    └── rhmz-data-refresh.yml
```

## Deployment

- GitHub Pages builds from the root of the `master` branch. `.nojekyll` turns off Jekyll processing, so the Vite output is served unchanged.
- To update the portfolio, a new production build from the private source replaces the files in the repository root and is pushed to `master`.

## RHMZ demo sub-site

`rhmz-demo/` hosts the build of a separate project: an independent redesign proposal for the portal of RHMZ, the Republic Hydrometeorological Service of Serbia. It is not the official RHMZ site. Its UI is in Serbian (Cyrillic), and its source code is maintained in a separate private repository.

- **Live demo:** https://danilo3110.github.io/rhmz-demo/
- Data snapshots live in `rhmz-demo/data/` (`weather.json`, `products.json`, `content.json`).
- The workflow `.github/workflows/rhmz-data-refresh.yml` runs every hour (at minute 17) and can also be started by hand. On Node.js 24 it runs `rhmz-demo/pipeline/refresh.mjs`, which takes new snapshots from the public RHMZ website (hidmet.gov.rs). Then `rhmz-demo/pipeline/publish-data.mjs` commits only those three data files to `master` through the GitHub API, without force-pushing, and requests a new Pages build.

## License

No license has been specified; all rights reserved by the author.
