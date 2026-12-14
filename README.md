# Brisbane Apps — landing page

A single-page, static landing page for Brisbane Apps, a mobile app development studio. No build step: everything is in `index.html`.

## Preview locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Contact form

The form posts to Formspree (`https://formspree.io/f/mdezgyzz`), which emails each enquiry to the account's address. Change the form's `action` in `index.html` to use another form.

## Deploy

Any static host works. Pick one:

- **GitHub Pages** — the included workflow (`.github/workflows/pages.yml`) deploys on every push to `main`. In the repo go to *Settings → Pages* and set *Source* to **GitHub Actions**. (Private repos need a paid GitHub plan for Pages.)
- **Netlify / Vercel / Cloudflare Pages** — import the repo, leave the build command empty and set the output directory to the repo root.

To use a custom domain, add it in your host's domain settings and point your DNS at it.
