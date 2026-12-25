# Rohit Kumar Pulamarasetty — portfolio

A small, static personal website hosted on GitHub Pages. No build step, framework, CMS or external runtime dependencies.

## Edit content

- **Projects:** Copy an `<article class="project">` in `index.html`, edit its description and links, and put its genuine screenshot under `assets/projects/`. Keep the project count selective.
- **Experience, education and moments:** Edit their sections in `index.html` directly. Dates are fixed starting dates.
- **Design:** `site.css`. The tiny `site.js` only updates the footer year.
- **Social metadata:** Edit the page metadata and JSON-LD in `index.html`; regenerate `assets/og-image.jpg` if the identity or design changes.

Run locally with `python -m http.server 8765`, then open `http://localhost:8765`. GitHub Pages serves the root `index.html` from `main`. The canonical URL, social image, JSON-LD and sitemap currently use `https://rohitpulamarasetty.github.io/`; update all of them if a custom domain is connected.

Image credits: portrait and summit photographs are from the previous portfolio; Filewirl and Desktop Companion screenshots are from Rohit's public project repositories. The companion screenshot depicts the public macOS project, not a private development branch.
