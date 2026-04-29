# Sooner Surplus Sales Redesign

This is a static rebuild of the original Turbify export. The refreshed site lives at the repository root and is ready for GitHub plus Vercel static hosting.

## Pages

- `index.html`
- `groceries.html`
- `hardware.html`
- `auto-parts.html`
- `auto.html` redirects to `auto-parts.html`
- `autoparts.html` redirects to `auto-parts.html`
- `clothing.html`
- `about.html`
- `contact.html`
- `muskogee.html`
- `tulsa.html`
- `photofuzion.html`
- `404.html`

## Deploy

Push this folder to GitHub, then import the repo in Vercel. No build command is needed. Vercel can serve the root directory directly.

The original scraped source is still preserved in `www.soonersurplussales.com/` and related cached asset folders.

`.gitignore` and `.vercelignore` exclude the original scrape/cache folders and local verification artifacts so only the rebuilt site files and curated assets are published.
