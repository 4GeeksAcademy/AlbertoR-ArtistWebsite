# Valeria Montiel · Principal Ballet Dancer

Single-page landing website for Valeria Montiel, a fictional principal ballet dancer based in Mexico City. Built as a 4Geeks Academy project.

**Live site:** [https://4geeksacademy.github.io/AlbertoR-ArtistWebsite/](https://4geeksacademy.github.io/AlbertoR-ArtistWebsite/)

## Screenshot

![Hero of the site](docs/screenshot.webp)

## Sections

- **Hero** — name, subtitle, tagline, call-to-action button
- **About me** — biography (English / Español)
- **Career** — timeline from 2008 to 2025 (7 milestones)
- **Upcoming shows** — 3 show cards with dates, venues and ticket links

## Stack

- HTML5 + CSS3 only
- No JavaScript (except one `<script type="application/ld+json">` for Schema.org)
- No frameworks, libraries or build tools
- Flexbox layout; mobile-first responsive design (48em, 64em breakpoints)

## Features

- **Bilingual** (CSS-only toggle via `body:has()` — no JS required)
- **Accessibility:** skip link, landmarks, `:focus-visible` outlines, WCAG AA contrast, `prefers-reduced-motion` support
- **Touch targets** ≥44×44px on all interactive elements
- **Performance:** self-hosted WOFF2 font, WebP images with srcset/sizes, lazy loading, only transform and opacity animated (zero CLS)

## SEO & Schema.org

- Open Graph and Twitter Card meta tags
- Canonical URL, theme-color, description
- JSON-LD `@graph` with 6 items: Person, WebSite, CreativeWork, 3× DanceEvent
- Favicon SVG (custom "VM" monogram)
- GitHub Pages friendly (`.nojekyll`)

## Performance

**PageSpeed score: 100 / 100 / 100 / 100** (mobile + desktop, as of 2026-12-20)

## How to run locally

```bash
python3 -m http.server 3000
```

Open http://localhost:3000 in your browser.

## Credits

- **Photos:** Ahmad Odeh, Leila de Haan and Gang Hao on [Unsplash](https://unsplash.com)
- **Font:** [Archivo](https://fonts.google.com/specimen/Archivo) (OFL-1.1 license)
- **Template:** Initial boilerplate by [4Geeks Academy](https://4geeksacademy.com/)

---

*Valeria Montiel is a fictional artist. This is a project for educational purposes.*

*Built with AI assistance and verified by me.*
