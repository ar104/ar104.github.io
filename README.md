# Amitabha Roy — Personal Website

Static personal website hosted on GitHub Pages at [https://ar104.github.io/](https://ar104.github.io/), migrated from Google Sites.

## Structure

- `index.html` — Single-page static site
- `assets/css/style.css` — Stylesheet matching the original site's typography and layout
- `assets/img/profile.jpg` — Portrait image
- `.github/workflows/deploy.yml` — Automated GitHub Pages deployment on pushes to `main`

## Local Preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in a browser.
