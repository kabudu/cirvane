# Website deployment

Publish https://cirvane.deliberium.ai/ from a clean, reviewed master checkout.
Run in Bash with Wrangler 4 authenticated for Cloudflare Pages:

```bash
set -e
./scripts/build-site.sh
wrangler pages deploy build/site --project-name cirvane --branch master
```

Check HTTPS, images and navigation on desktop and mobile. GitHub Pages uses
.github/workflows/pages.yml to publish only github-redirect for old bookmarks.
Keep that workflow enabled. To roll back, redeploy the last working Cloudflare
Pages production deployment.
