## Memorial Site (Static)

This repository is a simple, static memorial site scaffold. It includes:

- A clean `index.html` with clear placeholders for names, dates, obituary, service details, gallery, and a memory-sharing link
- Minimal styling in `assets/styles.css`
- An automated GitHub Pages deployment workflow in `.github/workflows/deploy.yml`

Once you edit and push changes to `main`, the site auto-deploys to GitHub Pages.

### Edit the content

Open `index.html` and replace the placeholder text:

- **Name and dates**: Page title and subtitle near the top
- **Hero photo**: Put a photo at `assets/images/portrait.jpg` (or update the `<img>` path)
- **Obituary**: Fill in the paragraphs under the “Obituary” section
- **Service details**: Date, time, location, livestream, and donations
- **Gallery**: Add `<figure>` items and image files under `assets/images/`
- **Share a memory**: Replace the placeholder link with a Google Form, email, or other link

Tip: Keep image filenames simple (e.g., `gallery-1.jpg`, `gallery-2.jpg`) and store them in `assets/images/`. This repo includes a `.gitkeep` placeholder so the folder exists even before you add photos.

### Local preview

No build step is needed. Just open `index.html` in your browser:

```bash
open index.html
```

All links and assets use relative paths, so it works both locally and on GitHub Pages.

### Deployment (GitHub Pages)

This repository uses the official GitHub Pages actions:

1. On every push to `main`, GitHub Actions will:
   - Check out the repository
   - Package the static files from the repository root
   - Deploy them to the Pages site

2. The workflow lives at `.github/workflows/deploy.yml` and grants the minimal required permissions.

3. You mentioned Pages is already enabled. If needed, confirm in the repo settings:
   - Settings → Pages → Build and deployment → Source: `GitHub Actions`

After the workflow finishes, the site will be available at your repository's Pages URL. You can find the exact URL in the Actions run summary or under Settings → Pages.

### Custom domain (optional)

If you have a custom domain:

- Configure DNS to point to GitHub Pages
- Add the domain in Settings → Pages
- Optionally add a `CNAME` file at the repository root containing just your domain name

### Repo structure

```
index.html
assets/
  styles.css
  images/
    (add your photos here)
.github/
  workflows/
    deploy.yml
```

---

If you need adjustments—more sections, different styles, or accessibility tweaks—feel free to ask.


