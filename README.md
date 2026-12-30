# darcy.cat

Static Cloudflare Pages redirect site for `darcy.cat` and `www.darcy.cat`.

Both hosts return HTTP 302 to `https://pm.eli.gift/e9x/` using `public/_redirects`, with a meta-refresh fallback in `public/index.html`.

Pushes to `main` deploy automatically to the `darcy-cat` Cloudflare Pages project via `.github/workflows/deploy-pages.yml`.
