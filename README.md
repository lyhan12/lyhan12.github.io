# Yonghan Lee — Academic Homepage & CV

Minimal single-page academic homepage and CV hosted via GitHub Pages at [https://lyhan12.github.io/](https://lyhan12.github.io/).

## Structure

- `index.html` — Single-page academic homepage (About, News, Selected & Full Publications, Experience & Education, Awards, Service, Patents).
- `assets/css/style.css` — Clean responsive stylesheet with zero build dependencies.
- `assets/img/` — Portrait, SVG monogram favicon, and paper teaser figures.
- `assets/files/Yonghan_Lee_CV.pdf` — CV PDF linked from the homepage (replace this file directly to update the CV).
- `.nojekyll` — Serves static files directly on GitHub Pages without Jekyll processing.

## Local Preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in a browser.

## Deploying

```bash
git push origin main
```
