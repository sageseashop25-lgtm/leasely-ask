# leasely-ask

Interactive "Two leads. One ask." page for Cloudflare Pages deployment.

## What this is

A single static HTML file. No build step, no dependencies. Cloudflare Pages serves `index.html` as the site root.

## Deploy on Cloudflare Pages

1. Push this folder to a GitHub repo named `leasely-ask`.
2. In Cloudflare Dashboard: Workers & Pages → Create → Pages → Connect to Git.
3. Select the `leasely-ask` repo.
4. Build settings:
   - Build command: leave empty
   - Build output directory: `/` (the repo root)
5. Deploy.

The site will be live at `https://leasely-ask.pages.dev` (or your custom domain).

## Local preview

Open `index.html` in a browser. Everything works offline.
