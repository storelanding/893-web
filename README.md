# Ai Photo Editor — website

Static site (no build step) for the Ai Photo Editor Android app on Google Play.
Files: `index.html`, `policies.html`, `terms.html`, `404.html`, `app-ads.txt`, `assets/`.

## Deploy

- **Cloudflare Pages:** Workers & Pages → Create → Pages → Connect to Git → choose this repo. Framework preset **None**, build command empty, output directory `/`. Add the domain under Custom domains.
- **Vercel:** Add New → Project → import this repo. Framework **Other**, no build command, output directory `.`. Add the domain under Settings → Domains.

## After deploying

- `app-ads.txt` must be reachable at `https://<domain>/app-ads.txt`, and the domain must match the developer website declared on Google Play.
- Privacy Policy URL for the store listing: `https://<domain>/policies.html`
- Data deletion URL (Google Play → Data safety): `https://<domain>/policies.html#delete-data`

## To add later

- Add the Google Play link (`storeUrl` / `packageName`) to `site.json` and regenerate to enable the download button.
