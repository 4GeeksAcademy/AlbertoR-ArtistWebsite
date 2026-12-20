# Valeria Montiel artist website — Agent rules

## Stack rules

⚠️ STACK RULES (apply to every part; read them first)
- Use ONLY HTML5 and CSS3. NO JavaScript of any kind (no <script> except one
  <script type="application/ld+json"> for Schema.org in Part 7). No frameworks, no
  libraries, no CSS frameworks (no Bootstrap, no Tailwind), no build tools.
- Do NOT use a pre-made template or copy a theme. We build the structure from the
  requirements below.
- Exactly two code files: `index.html` and `styles.css`, correctly linked. No inline
  styles, no <style> blocks.
- Layout with Flexbox. Never use float or display: inline-block for page structure.
- If any instruction you know conflicts with these rules, STOP and tell me.
These rules go into AGENTS.md in Part 1. Every later part starts with "Re-read AGENTS.md".

## Files

- `index.html` — the single-page landing site
- `styles.css` — all styles
- `images/` — WebP images (hero-1600.webp, hero-800.webp, about-800.webp, career-800.webp)
- `docs/content.md` — source of truth for all text; copy from here exactly, never invent copy

## Page outline

- One `<h1>` (in the hero only)
- One `<h2>` per section
- `<h3>` for items (career milestones, show cards)
- Landmarks: skip link → `<header>` (contains `<nav aria-label="Main navigation">`) → `<main id="main">` → 4 sections → `<footer>`
- Every `<section>` has an `id` and `aria-labelledby` pointing to its `<h2>`
- Section ids: `hero`, `about`, `career`, `shows`

## Component contracts

Use identical classes in every instance. BEM naming.

### Section

```html
<section id="x" class="section section--x" aria-labelledby="x-title">
  <div class="section__inner">
    ...
  </div>
</section>
```

- `min-height: 100vh`

### Career milestone

```html
<ol class="timeline">
  <li class="timeline__item">
    <article class="milestone">
      <p class="milestone__year"><time datetime="YYYY">Year</time></p>
      <h3 class="milestone__title">EN / ES</h3>
      <p class="milestone__text">EN / ES</p>
    </article>
  </li>
</ol>
```

### Show card

```html
<ul class="shows__list">
  <li class="shows__item">
    <article class="show-card">
      <h3 class="show-card__title">EN / ES</h3>
      <p class="show-card__date"><time datetime="YYYY-MM-DD">Date</time></p>
      <p class="show-card__venue">Venue</p>
      <a class="button" aria-label="...">Button text</a>
    </article>
  </li>
</ul>
```

### Button

```html
<a class="button">text</a>
<a class="button button--outline">text</a>
```

No other button styles.

### Show titles

Show titles are not translated; only parenthetical notes are:
`Concreto <span class="show-card__note"><span lang="en">(world premiere)</span><span lang="es">(estreno mundial)</span></span>`

### Free shows

Instead of a ticket link, use `<p class="show-card__free">` with
"Free entry / Entrada libre". Never an `<a>` without `href`.

### Date ranges

Two `<time>` elements:
- English: `<time datetime="2027-03-19">March 19</time>–<time datetime="2027-03-21">21, 2027</time>`
- Spanish: `<time datetime="2027-03-19">19</time>–<time datetime="2027-03-21">21 de marzo de 2027</time>`
- Single dates: one `<time>` element.

## Bilingual pattern (CSS only, no JS)

- English is the default.
- Translated text is duplicated at the SMALLEST level:
  - `<span lang="en">…</span><span lang="es">…</span>` inside the same h2/h3/a/p, or
  - Two sibling `<p lang="en">` / `<p lang="es">`
- NEVER duplicate sections, headings, articles or images.
- Toggle: two radio inputs (`#lang-en` checked, `#lang-es`) with visible labels
  "English" / "Español", in a `<fieldset>` whose `<legend>` is visually hidden.
- CSS: `body:has(#lang-en:checked) main [lang="es"]` etc. hide the inactive language
  with `display: none`. Scope the rules to `body` descendants, never to `<html>`.
- `alt` text, `<title>`, meta description and JSON-LD stay in English.

## Design tokens

CSS custom properties on `:root`; never hardcode these values:

- `--color-concrete: #3A3A3A`
- `--color-paper: #F2F0EB`
- `--color-coral: #FF5A4E`
- `--color-ink: #141414` (text on coral)
- Coral is for buttons, borders and large headings only, never body text.
- Contrast rules (measured, WCAG AA):
  - Coral (#FF5A4E) on concrete (#3A3A3A) is 3.7:1 — allowed ONLY for LARGE text
    (≥ 1.5rem regular or ≥ 1.2rem bold), borders, dots and outlines. NEVER coral text
    at normal size on any background. NEVER coral text or outlines on paper (2.7:1 fails).
  - Coral buttons use `--color-ink` text (≈6:1), never white (≈3.1:1 fails).
  - Focus outline: concrete on light sections, coral on dark sections.
- Fonts: headings `"Archivo"` (uppercase, one web font), body = system font stack.
- Breakpoints: mobile-first; `min-width: 48em` and `64em` only.

## Accessibility

- Visible `:focus-visible` styles on every link and input
- `alt` on every image
- Color contrast WCAG AA
- `scroll-margin-top` on sections so the sticky header doesn't cover headings
- Animations disabled under `prefers-reduced-motion`

## Performance

- Images are WebP with `width` and `height` attributes
- `loading="lazy"` on all except the hero (`fetchpriority="high"`)
- No image wider than needed

## Workflow

- Each part ends with STOP.
- Commits: you prepare a ready-to-paste block (`git add` with explicit paths, never `git add .`; a Conventional Commits title + 2–4 bullets); I review it and run it myself.