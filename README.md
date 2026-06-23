# AHS Tower — Premium Office Space Landing Page

A single-page marketing landing page for the exclusive **3,650 sq.ft. fitted commercial office** in **AHS Tower, Sheikh Zayed Road, Dubai** — exclusively marketed by **Cushman & Wakefield Core**.

## Live site

Once GitHub Pages is enabled, the page is served from the repository root at:

```
https://<username>.github.io/<repo-name>/
```

## Project structure

| File / folder | Purpose |
|---|---|
| `index.html` | Main landing page markup |
| `style.css` | Page styling |
| `script.js` | Interactivity (lead form, navigation, etc.) |
| `logo.png` | Cushman & Wakefield Core logo |
| `AHS Trakheesi.png` | Trakheesi permit artwork |
| `images/` | Hero image, property snapshots and brochure PDF |

## Running locally

It's a static site — open `index.html` directly in a browser, or serve the folder:

```bash
# Python
python -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

This site is deployed via **GitHub Pages** from the `main` branch (root). Any push to `main` republishes the page automatically.
