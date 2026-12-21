# saiarunglabs.com

Static portfolio site for Sai Arun Gunuganti — a single self-contained `index.html`
(no build step, no dependencies). Deployed to Cloudflare Workers as static assets.

Everything the site serves lives in `public/`. `wrangler.jsonc` points Cloudflare at
that folder only, so the repository's `.git` folder and config files are never
uploaded or served. Put new pages, images and files in `public/`, never at the
repository root.
