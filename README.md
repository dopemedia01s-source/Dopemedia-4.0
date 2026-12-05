# Dope Media website

Static site. Open `index.html` or host the folder on GitHub Pages (Settings → Pages → Deploy from branch → main, / root).

- Replace the images and reel in `assets/` (keep the same file names, or update the paths in `index.html`).
- Contact form: set `ENDPOINT` in the script at the bottom of `index.html` to your form service URL. Empty = opens an email draft.
- Stats and client reviews are sample content. Replace them with real data.

## Deploy with GitHub Actions
1. Push this folder to a repository's `main` branch (keep `.github/workflows/deploy.yml`).
2. In the repository go to Settings → Pages → Source and choose **GitHub Actions**.
3. Every push to `main` now publishes the site. Check progress in the Actions tab; the URL appears in the deploy job.
