# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A small static marketing site for **«Ракурс»**, a fictional online photography school used as a webinar demo. Two self-contained pages, each with all CSS inline in `<head>` and a small vanilla-JS `<script>` at the end of `<body>`:

- [index.html](index.html) — the landing page (сайт-визитка): header → hero → courses & prices → tariffs → conditions → contacts → footer. Powers the "favorites" feature (see below).
- [gallery.html](gallery.html) — "Примеры кадров": example photos shown inside a camera-viewfinder frame (see below). Linked from the header nav on both pages (`Примеры`).

There is no build step, no dependencies, no package manager, and no tests. The two pages duplicate the `:root` design tokens and header/button CSS — keep them in sync when re-theming.

## Viewfinder gallery (gallery.html)

Photos live in `pics/` (`1.jpeg`…`7.jpeg`) and are the example shots. The page shows one large image inside a `.viewfinder` overlay (corner brackets, rule-of-thirds `.vf-grid`, centre AF `.vf-reticle`, ● REC top bar, exposure + caption bottom bar), with prev/next buttons, a live `N / total` counter, thumbnails, and ←/→ keyboard nav. The shot list — `src`, decorative `ev`/`mode` readouts, and `cap` caption — is the `shots` array in the page's `<script>`; thumbnails are generated from it. To add a photo, drop it in `pics/` and add one entry to `shots`. The exposure/mode readouts are decorative viewfinder flavour, not real EXIF.

Two sliders (`.vf-panel`) drive the live look via `applyLook()`, which sets a CSS `filter` on `#vfImg`:
- **Свет** (`#lightRange`, −100..100) → `brightness/contrast/saturate` and the `EV ±x.x` readout (also appended to the exposure line by `renderExposure()`).
- **Фокус** (`#focusRange`, 0=soft..100=sharp) → `blur()`. At ≥92 the shot "locks": `.viewfinder.focus-lock` turns the reticle green and the AF label (`#vfAf`) reads `AF LOCK` instead of `AF‑C`.

The light/focus filter is inline on `#vfImg`, so it **persists across image switches** (a camera-settings feel) rather than resetting per photo.

## Favorites ("избранное") feature

Each course card has a "В избранное" toggle button. Toggling marks the card (`.is-fav` → accent ring + "★ Избранное" flag + filled button) and persists the choice in `localStorage` under key `rakurs_favorites` (a JSON array of course ids: `phone`, `camera`, `edit`, `social` — the `data-course` attribute on each `.course`). On load the script restores state from storage. The header "Выбрать курс" button (`#selectBtn`, styled distinctly from the plain-text menu via `.btn-select`) shows a live count badge (`#favCount`) of how many courses are favorited. When adding a course card, give it a unique `data-course` id and the same `.fav-flag` + `.fav-btn` markup — the script wires up every `.course` automatically.

## Preview

Open `index.html` directly in a browser (`file://`), or serve statically if a browser blocks `file://`:

```bash
python3 -m http.server 8000   # then open http://localhost:8000/index.html
```

## Content is sourced from the knowledge-base docx — do not invent it

The three `База-знаний_*.docx` files are the **source of truth** for everything on the page. When adding or changing site content, read them first and copy facts exactly; never make up prices, durations, dates, or contact details.

- `База-знаний_1_О-школе-и-курсах.docx` — school description, the 4 courses (duration/level/topic), the 3 tariffs (Сам / С разбором / Личный), the full price table, conditions (start dates, installments, refund, access, certificate), and contacts.
- `База-знаний_2_Tone-of-Voice.docx` — voice rules (see below).
- `База-знаний_3_FAQ.docx` — Q&A; also states the school and its prices are fictional (the site footer must keep the demo disclaimer).

There is no `pandoc` or LibreOffice in this environment. Read a docx by extracting its text:

```bash
python3 -c "import zipfile,re,html; x=zipfile.ZipFile('FILE.docx').read('word/document.xml').decode(); x=re.sub(r'</w:p>','\n',x); print(html.unescape(re.sub(r'<[^>]+>','',x)))"
```

## Tone of Voice — applies to every user-facing string

All copy on the page must follow the school's voice (from `База-знаний_2`):

- Address the reader as «ты», warm and plain-spoken; one idea per sentence.
- No corporate-speak, no pathos, no clickbait, no snobbery, minimal emoji.
- Avoid the stop-words: «уникальный», «успейте», «гуру», «эксклюзивный», «прокачать», «магия», «потенциал», «не упустите», and similar.

## Editing the page

`index.html` is organized as commented sections in DOM order: header → hero → courses & prices → tariffs → conditions → contacts → footer. Design tokens (colors, radius, shadow) are CSS custom properties on `:root` — change those to re-theme rather than editing individual rules. Both pages define the same `:root` block, so re-theme both. Note: some subtle tints/shadows are still hardcoded as `rgba(200,98,47,…)` (the original accent RGB) rather than referencing `--accent`; update them too for a full recolor. The layout is responsive via `@media (max-width: 760px)` / `720px` breakpoints and `clamp()` type sizes.

The top menu highlights the active item via `.nav-links a.active` (accent text + accent underline). On `index.html` a small IntersectionObserver scrollspy (second `<script>`) toggles `.active` on the nav link whose section (`#courses`/`#tariffs`/`#conditions`/`#contacts`) is in view; on `gallery.html` the `Примеры` link is marked `active` statically.

## Dark theme

Both pages support light/dark. Dark tokens override the neutral CSS variables (`--ink`, `--muted`, `--paper`, `--card`, `--line`, `--shadow`) under `:root[data-theme="dark"]`, with a `@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) { … } }` fallback for no-JS. The accent (`--accent`/`--accent-dark`) is intentionally the same in both themes. A `<script>` in `<head>` sets `data-theme` before first paint (stored choice in `localStorage` key `rakurs_theme`, else system); the header `.theme-toggle` button (`#themeToggle`, ☾/☀) flips and persists it. Surfaces not driven by a token need an explicit dark override — currently the sticky `header` background (both pages) and index's `.btn.ghost:hover`; add one if you introduce another hardcoded-light surface.

The Telegram/VK links (`t.me/rakurs_school`, `vk.com/rakurs_school`) and `hello@rakurs.example` are demo placeholders from the knowledge base — flag them for replacement before any real publication.
