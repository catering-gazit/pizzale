# Pizzale — Static Site

This repository contains a static HTML site prepared for deployment on **GitHub Pages**.

## What’s inside
- `index.html` — your site’s main page (copied from the original `pizzale.html`).
- `.nojekyll` — disables Jekyll on GitHub Pages to avoid asset processing issues.
- `README.md` — this file with deployment instructions.

> If you later add images, CSS, or JS files, create folders like `assets/`, `css/`, `js/` and update paths in `index.html` accordingly.

---

## Deploy to GitHub Pages (Web UI)

1. **Create a new repository** on GitHub (e.g., `pizzale-site`). Leave it **Public**.
2. **Upload the files** from this folder: `index.html`, `.nojekyll`, and `README.md`.
   - Click **Add file → Upload files**, select the files, then **Commit**.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set:
   - **Source**: *Deploy from a branch*
   - **Branch**: `main` and **/ (root)**, then click **Save**.
5. Wait for the Pages build to finish. Your site will be live at:
   - `https://<your-username>.github.io/<your-repo>/` (for a project site)
   - or `https://<your-username>.github.io/` if you use the special repository name `<your-username>.github.io`.

> If you don’t see it after a couple of minutes, hard refresh the page (Ctrl/Cmd+Shift+R) or check the **Pages** settings for status.

---

## Deploy via Git (Command Line)

```bash
# 1) Create a new repo on GitHub (empty), copy its URL, then:
git init
git add .
git commit -m "Initial commit: static site for GitHub Pages"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

Then enable **GitHub Pages** the same way as in the Web UI:
**Settings → Pages → Source: Deploy from a branch → Branch: main / (root)**.

---

## Optional: Custom Domain
1. Buy or configure a domain, point a `CNAME` record to `<your-username>.github.io`.
2. In **Settings → Pages**, set your **Custom domain** (this creates/updates a `CNAME` file in the repo).
3. Wait for DNS to propagate.

---

## Local Preview
Just open `index.html` in your browser (double-click). No build step is required.

---

© 2025 Your Name
