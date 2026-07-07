# Raymond R. Silot — Portfolio

A single-page, slideshow-style portfolio site in a black-and-gold "AR Specialist" theme — matching the look of the Canva one-pager, rebuilt as a fully static HTML/CSS/JS site with no build step or dependencies.

**Live demo:** once deployed (see below), your site will be at
`https://<your-username>.github.io/<repo-name>/`

## Slides

1. **AR Specialist** — hero, photo, and core service icons
2. **What I'm Looking For** — your Virtual Assistant objective statement
3. **Accounts Receivable Process** — visual workflow of your AR skillset
4. **Professional Journey** — timeline of your work history
5. **Systems & Skills** — the tools and systems you know
6. **Education**
7. **Let's Collaborate for Success** — contact / closing slide

A footer bar (email, LinkedIn, location, "RS" monogram) stays visible on every slide.

## Navigation

- **Arrow keys** (← / →) or the on-screen circular arrows (top right)
- **Swipe** left/right on mobile
- **Dots** on the right edge (desktop) jump to any slide

## Structure

```
.
├── index.html    # everything lives here — markup, styles, script, and the photo (embedded)
└── README.md
```

Your photo is embedded directly inside `index.html` as base64 data — there's no separate `assets` folder or image file to upload or misplace. Just these two files need to go into your GitHub repo.

## Running locally

No build tools needed. Either:

- Double-click `index.html` to open it in a browser, or
- Serve it locally for a more accurate preview:
  ```bash
  python3 -m http.server 8000
  ```
  then visit `http://localhost:8000`

## Deploying to GitHub Pages

1. Push this folder to a new GitHub repository.
2. In the repo, go to **Settings → Pages**.
3. Under **Source**, select the `main` branch and `/ (root)` folder.
4. Save. GitHub will publish the site at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

## Editing content

Everything is in `index.html`:

- **Hero / name / photo** — the first `<section class="slide" data-index="0">`
- **Experience entries** — look for `.t-item` blocks inside `data-index="3"` (Professional Journey), one per job
- **Skills** — the `.tag` list inside `data-index="4"`
- **Contact** — `data-index="6"`, update the `mailto:` and LinkedIn links, plus the same links in `#footer-bar` near the bottom of the file

Colors, fonts, and spacing are set as CSS variables at the top of the `<style>` block (`:root`), so you can retheme the whole site by changing a handful of values.

## Notes

Personal details like home address, birth date, and other private information were intentionally left off this public-facing version — only name and email are shown. Add a phone number or LinkedIn link in the contact slide if you'd like recruiters to have another way to reach you.
