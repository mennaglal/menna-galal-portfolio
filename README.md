# Menna Galal — Developer Portfolio

A responsive dark portfolio built with HTML, CSS, vanilla JavaScript and Bootstrap 5.

**Live projects shown**
- [CommerceHub](https://github.com/mennaglal/commercehub): multi-vendor e-commerce platform.
- [E-Commerce Order & Promotion API](https://github.com/mennaglal/e-commerce-order-promotion-api): Laravel API with atomic, idempotent checkout, promotion codes and a Docker (Laravel Sail) setup.

## Files
- `index.html`: portfolio content and sections (including the **Commercial Work** section for company projects, shown without names or links)
- `styles.css`: custom responsive dark theme
- `script.js`: mobile navigation and scroll reveal
- `assets/menna-galal-cv.pdf`: the résumé linked from the hero section (replace it whenever the CV changes)

## Updating the content
- **CV:** overwrite `assets/menna-galal-cv.pdf` and keep the same file name.
- **Contact details:** the e-mail and phone are in the contact section of `index.html`.
- **A new personal project:** copy an existing `<article class="project-card ...">` block, change the text, and renumber the `project-meta` labels.
- **A new company project:** copy an `<article class="work-card reveal">` block inside `#commercial` and keep the name generic (no client name, URL or screenshots).
- Keep dates and numbers (years of experience, number of projects, English level) the same as in the CV.

## Run locally
Open `index.html` in a browser. For a local server, use the VS Code Live Server extension or:

```bash
python -m http.server 8000
```

Bootstrap and Google Fonts are loaded from CDNs, so an internet connection is needed for those external assets.

## Publish (GitHub Pages)
1. Push the repository to GitHub.
2. In the repository, open *Settings > Pages*, choose the `main` branch and the root folder, and save.
3. The site is served at `https://<username>.github.io/<repository>/`.
