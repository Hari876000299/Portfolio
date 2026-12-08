# Hariharan G — Portfolio

Static, dependency-free portfolio site for **Hariharan G, Senior Full Stack Flutter Developer**.
Built from the content of `Hariharan G - Full Stack Flutter Developer Resume.pdf`.

```
index.html                 — the whole page (hero, about, experience, projects, skills, credentials, contact)
assets/css/styles.css      — design tokens + all styling, dark & light themes
assets/js/main.js          — theme toggle, scroll reveals, stat counters, project filters, active nav
assets/files/…Resume.pdf   — downloadable résumé
.nojekyll                  — tells GitHub Pages to serve files as-is
robots.txt / sitemap.xml   — basic SEO
```

No build step, no dependencies. Only external request is Google Fonts.

## Deploy to GitHub Pages

### Option A — user site at `https://<username>.github.io`

1. Create a **public** repo named exactly `<your-github-username>.github.io`.
2. From this folder:

   ```bash
   git init
   git add .
   git commit -m "Portfolio site"
   git branch -M main
   git remote add origin https://github.com/<username>/<username>.github.io.git
   git push -u origin main
   ```
3. Repo → **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main` / `(root)` → **Save**.
4. Live at `https://<username>.github.io/` in a minute or two.

### Option B — project site at `https://<username>.github.io/portfolio/`

Same as above but name the repo anything (e.g. `portfolio`). All asset paths are relative, so it
works from a subpath without changes.

## Before you publish — update these

| What | Where |
|---|---|
| Canonical / Open Graph / sitemap URLs (currently `hariharang-developer.github.io`) | `index.html` `<head>`, `sitemap.xml`, `robots.txt` |
| Add a real photo instead of the `HG` monogram | `index.html` → replace `<div class="avatar">HG</div>` with `<img src="assets/img/photo.jpg" alt="Hariharan G" />` |
| Add Play Store / App Store / GitHub links per project | `index.html` → inside each `<article class="project">` |
| Social preview image | add `assets/img/og.jpg` (1200×630) and an `<meta property="og:image">` tag |

## Customising

Every colour, radius, font and shadow is a CSS variable at the top of `styles.css` — change the
`:root` block for dark mode and the `[data-theme="light"]` block for light mode. Accent is
`--accent` (sky), `--accent-2` (violet), `--accent-3` (teal).
