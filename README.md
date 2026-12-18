# Vikena Xhemali — personal website

A lightweight personal portfolio for Vikena Xhemali, Software Engineer. Built with semantic HTML, CSS, and a small JavaScript enhancement; hosted on GitHub Pages with no build step or runtime dependencies.

## Local preview

From the repository root, run:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Updating the site

- Edit `index.html` to update the page copy, project details, and social links.
- Edit `assets/style.css` to change the visual design and responsive layouts.
- `assets/main.js` updates the footer year automatically.
- Update the canonical and social metadata in `index.html`, `robots.txt`, and `sitemap.xml` if the site moves to a custom domain.
- Add a CV only when one is ready, then link it from the page.

## Deployment

The GitHub Actions workflow in `.github/workflows/pages.yml` deploys the repository to GitHub Pages on pushes to `main`. Enable **Settings → Pages → Build and deployment → GitHub Actions** in the repository settings.
