# Glen's Bakehouse — static website

A responsive single-page website built with plain HTML, CSS and vanilla JavaScript. No framework, package manager or build step is required.

## Run locally

Open `index.html` in a browser, or run a simple local server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy

Upload the contents of this folder to a GitHub repository and enable GitHub Pages (Settings → Pages → Deploy from a branch → main → /root). It can also be deployed as a static site on Vercel with no build command and `.` as the output directory.

## Files

- `index.html` — page structure and content
- `styles.css` — all styling, responsive layouts and animations
- `script.js` — sticky header, mobile navigation and scroll reveal

## Image note

The page uses externally hosted Glen's Bakehouse photographs found in public business/design listings, alongside a few illustrative food photographs from Unsplash. The images are hotlinked, not bundled; replace them with business-owned, licensed originals for production if you have them. Google Fonts are loaded from Google Fonts. A network connection is needed for external images and fonts.

## Content note

The location details, menu highlights, prices and review excerpts are based on public information for the Lavelle Road outlet and may change. Confirm the correct branch and map destination before publishing if this site is intended for another Glen's outlet.
