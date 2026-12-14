# Maylin Mattress

Static marketing site and lead capture portal for `Maylin Mattress`.

## Local run

Requirements:
- `Node.js 20+`

Commands:

```bash
npm install
npm start
```

Website:
- `http://127.0.0.1:3000`

Portal:
- `http://127.0.0.1:3000/portal`

## Current delivery scope

This version includes:
- Homepage copy updated from `Miami` to `South Florida` where requested.
- Hero video end-logo reveal.
- Products reordered with `Dual-Sided Pillow Tops` in third position and `Latex Mattress` in fourth.
- Expanded carpentry messaging.
- Reviews section with BusinessRate award visual.
- About section updated with new image treatment and revised factory visit block.

## Start script

```bash
npm start
```

## Google reviews (count & rating)

Hand-written HTML, no generator. Current: **39 reviews, 4.9** (Dec 2026). To update, search and replace in
`index.html`, `es.html`, `why-maylin.html`, `custom-mattress.html`, `luxury-mattress-hialeah.html`,
`pillow-top-mattress-hialeah.html`:

```bash
grep -rnE '[0-9]+ (reviews|reseñas)|"reviewCount"|"ratingValue": "4' --include='*.html' .
```

Covers "N reviews on Google", "N reseñas en Google", `<p class="review-count">` and the JSON-LD
`aggregateRating` (`reviewCount`, `ratingValue`) in `index.html` and `es.html`. Do not touch "38 × 75"
(twin mattress size).
