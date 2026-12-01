# Rachael Murigi · Financial advisor website

A one-page static site built with Tailwind CSS v4, deployed on GitHub Pages.

## Edit and build

```bash
npm install
npm run dev     # rebuilds assets/css/styles.css as you edit index.html
npm run build   # minified build
```

All content lives in `index.html`. Styles come from Tailwind classes plus the design tokens in `src/input.css`.
`assets/css/styles.css` is generated, but it is committed too, so the site also works without a build step.

## Deploy on GitHub Pages

1. Push this folder to a GitHub repository, on the `main` branch.
2. In the repository, go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.
3. Every push to `main` runs `.github/workflows/deploy.yml`, which builds the CSS and publishes the site.

All paths are relative, so the site works at `username.github.io/repo-name/` and on a custom domain.

## Before going live

- Replace `hello@rachaelmurigi.com` with Rachael's real email, or link "Book a free intro call" to a booking page such as Calendly.
- Check the fee wording and the sample plan figures (in KSh) and the footer disclaimer against local regulations.
- Add credentials or a licence number to the About section if they apply.
