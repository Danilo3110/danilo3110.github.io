<div align="center">

<img src="./apple-touch-icon.png" alt="DL logo" width="80" height="80">

# Danilo L. — Portfolio

**Senior Front-End Developer · React & Next.js**

Personal portfolio of Danilo L., a senior front-end developer from Serbia. Client work for government,
EU-funded and commercial projects, side projects you can open and try, and a contact form, in English and
Serbian.

[**Visit the site →**](https://danilo3110.github.io/)

![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?logo=framer&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?logo=githubpages&logoColor=white)

</div>

![Home section in the dark theme](./.github/screenshots/home-dark.png)

## Features

- One-page site with sections for About, Services, Skills, Experience, Projects, Education and Contact.
- English and Serbian versions, each with its own address (`/` and `/sr/`), title and description. The site opens in Serbian for browsers set to Serbian, otherwise in English, and remembers the choice.
- Both pages are prerendered, so search engines, link previews and visitors without JavaScript get the whole text.
- Light and dark theme that follows the system setting until the visitor picks one. The theme is applied before first paint, so there is no flash.
- Projects section with client work (government, EU-funded and commercial projects) and side projects, with live links where the project is public and screenshot galleries. Each group opens with three projects and a button to show the rest.
- Clicking a skill lists the projects built with it.
- On desktop, hovering a project screenshot scrolls through the whole page of that site, or through a few screens of an app.
- Six projects have a short case study (the problem, the work, the result) next to their screenshots.
- Every project has its own link, for example [`/#project-webartee`](https://danilo3110.github.io/#project-webartee), and a button that copies it.
- Contact form with validation, sent through EmailJS, plus a "Show email" button that reveals the address on demand, LinkedIn and GitHub.
- Small assistant that answers questions about projects, technologies, experience, services, prices and contact from the site's own content. It understands English and Serbian (also Cyrillic and small typos), offers buttons that lead to the right project or section, and runs in the browser, so nothing a visitor types is sent anywhere.
- Accessibility basics: skip link, labelled navigation, a screenshot gallery that works with the keyboard (arrow keys, Esc) and `prefers-reduced-motion` support.
- Fast opening: the styles are part of the page, the script starts after the first paint, and the Projects and Contact sections load when the visitor gets near them.
- Scroll effects that keep phones smooth: the progress bar, logo strip and experience line use CSS scroll timelines, and parallax runs only on desktop.

| Client work | Personal projects (dark theme) |
|---|---|
| ![Selected client projects with screenshots](./.github/screenshots/projects.png) | ![Personal projects built with Next.js, React and PostgreSQL](./.github/screenshots/personal-projects-dark.png) |
| **Case study** | **Contact (dark theme)** |
| ![Case study of the Webartee project next to its screenshots](./.github/screenshots/case-study.png) | ![Contact form and details](./.github/screenshots/contact-dark.png) |

### On a phone

![The portfolio on a phone: home, a project opened from its link and the assistant](./.github/screenshots/mobile.png)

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
├── index.html               # English page (Vite build output, prerendered)
├── sr/index.html            # Serbian page
├── assets/                  # hashed JS/CSS bundles, fonts and project screenshots (WebP)
├── manifest.webmanifest     # web app manifest
├── og-image.png             # social preview image
├── favicon.svg, apple-touch-icon.png
├── robots.txt, sitemap.xml  # crawler rules and the page list for search engines
├── .nojekyll                # tells GitHub Pages to serve files as-is
└── .github/
    └── screenshots/         # images used in this README
```

## License

No license has been specified; all rights reserved by the author.
