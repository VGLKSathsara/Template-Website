# Hyperion — multi-page website recreation

A responsive, multi-page static website inspired by the Hyperion Webflow template.

## Pages

- `index.html` — Home / product landing page
- `features.html` — Features, FAQ and pricing
- `contact.html` — Contact information and message form
- `blog.html` — Blog listing
- `company.html` — Company overview, story and stats
- `log-in.html` — Login UI
- `sign-up.html` — Registration UI

## Run locally

No build step or package installation is required. Open `index.html` in a browser, or serve the repository root with any static HTTP server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Shared assets

- `assets/site.css` — shared responsive design system and page layouts
- `assets/site.js` — mobile navigation, reveal animations and demo form interactions

The homepage keeps its own visual styling; the other pages use the shared stylesheet. Selected illustration assets are loaded from the original Webflow CDN and Google Fonts are loaded remotely.

## Functional scope

Navigation, responsive layouts, FAQ accordions, password visibility toggles and client-side form validation are implemented. Contact, login, signup and Google sign-in are front-end demonstrations only; no authentication, email delivery, database or production backend is configured. Connect these forms to your chosen service before accepting real user data.

This repository is an independent implementation inspired by the referenced design. It is not an exported Webflow project or a pixel-perfect copy of Webflow's proprietary CMS and interactions.
