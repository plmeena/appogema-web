# APPOGEMA website

A responsive Astro + TypeScript + Tailwind CSS starter for APPOGEMA, positioned as an independent innovation and ventures brand.

## Local development

Requirements: Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev
```

Open the local URL printed by Astro.

## Production build

```bash
npm run check
npm run build
npm run preview
```

The static site is generated in `dist/`.

## Cloudflare Pages deployment

1. Push this project to a GitHub repository.
2. In Cloudflare, open **Workers & Pages** and create a Pages project connected to this repository.
3. Set the production branch to `main`.
4. Build command: `npm run build`
5. Build output directory: `dist`
6. Deploy, then add `appogema.com` and `www.appogema.com` as custom domains in the Pages project.
7. Follow Cloudflare's DNS instructions and verify HTTPS before launch.

Do not overwrite existing DNS records unless you have confirmed they are no longer used.

## Before public launch

- Confirm `contact@appogema.com` exists and is monitored, or replace it in `src/pages/index.astro`.
- Confirm the final logo mark. The included SVG mark is a clean web draft and should be reviewed against the previously approved brand artwork before treating it as final.
- Add a privacy notice if analytics, forms, cookies, or third-party embeds are introduced.
- Verify legal entity name, trademark availability, and any business claims before publishing.
- Add real venture names only when those ventures are active and approved for public announcement.

## Current content status

The three cards under “Where we're headed” are areas of exploration, not claims that APPOGEMA currently operates three separate businesses. The family initials section intentionally presents the two A's, two P's, and one G as a family inspiration, without asserting a literal letter-by-letter derivation of the APPOGEMA name.
