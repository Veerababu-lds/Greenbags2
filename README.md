# Greenbags landing page — Cloudflare Workers (Wrangler)

`public/index.html` is the whole site: one self-contained file with the images, fonts and scripts built in.

## First time

```
npm install
npx wrangler login
```

`wrangler login` opens your browser so you can sign in to Cloudflare.

## Preview locally

```
npm run dev
```

Then open http://localhost:8787

## Put it live

```
npm run deploy
```

This uploads `public/` to the Worker `frosty-tree-1cdf` and serves it on
greenbags.co.in and www.greenbags.co.in.

## Update the page later

Replace `public/index.html` with the new file (keep the name `index.html`), then run `npm run deploy` again.

## Notes

- Keep `"name": "frosty-tree-1cdf"` in `wrangler.jsonc`: your domain's route is attached to that Worker.
- The route only works if `greenbags.co.in` and `www` have DNS records in Cloudflare with the orange cloud (Proxied) turned on.
- If you also set up a Pages project with greenbags.co.in as a custom domain, use only one of the two setups. While this
  Worker's route is in place, it answers for the domain.
