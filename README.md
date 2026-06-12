# Zahnarztpraxis am Obersee — static site

A plain **HTML + CSS** rebuild of https://zahnarztpraxisamobersee.ch/ — no WordPress,
no Elementor, no PHP, **no JavaScript**. Just static files you can host anywhere.

## Files
```
index.html                 Single-page site (all sections)
datenschutzerklaerung.html  Privacy page
styles.css                 All styling (one file)
images/                    Logo, service icons, photos (copied from the original)
```

## How to view / deploy
- Local preview: open `index.html` in a browser, or run `python3 -m http.server`
  in this folder and visit http://localhost:8000.
- Hosting: upload the whole folder to any static host (or the existing cPanel
  `public_html`). No database or PHP required.

## How it works (no JS)
- Smooth-scroll nav uses CSS `scroll-behavior` + `#anchor` links.
- The mobile hamburger menu uses the pure-CSS "hidden checkbox" toggle pattern.
- The map is a standard Google Maps `<iframe>` embed.
- Fonts (Roboto / Roboto Slab) load from Google Fonts via a `<link>`.

## Note: the Corona pop-up
The original site still contains a COVID-era "Corona Information" pop-up in its
HTML, but it is **disabled** (its Elementor trigger/timing are empty, and nothing
opens it) — so live visitors never see it. This rebuild leaves it out to match
the live site. (The text is preserved in `_reference/` if you ever want it back.)

## Things you'll probably want to change
1. **Datenschutzerklärung** — the original used WordPress's default placeholder
   text ("Textvorschlag …"). Replace `datenschutzerklaerung.html` content with a
   real, practice-specific privacy policy + Impressum before going live.
2. **Testimonials** — star ratings were not in the source; they're a reasonable
   default (5/5, 5/5, 4/5). Adjust the `★`/`☆` in `index.html` as you like.
3. **Self-hosting fonts** — if you don't want the Google Fonts request, download
   Roboto and swap the `<link>` for a local `@font-face`.
