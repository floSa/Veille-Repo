# vercel/sveltekit-commerce

> Online **store template** in SvelteKit and Tailwind, connected to Shopify.

## The problem
Building a custom storefront in front of Shopify means wiring up the catalogue and the cart. A template avoids starting from scratch.

## What it actually does
The server files in `src/routes` query the Storefront API via `src/utils/shopify.js`. Components display products and search, while `store.js` and `cart.json` manage the cart. Read-only Shopify credentials are provided by default.

## How it is wired
```mermaid
flowchart TD
  layout["+layout.svelte"] --> header["Header.svelte"]
  header --> cart["ShoppingCart.svelte"]
  home["+page.server.js"] --> shop["src/utils/shopify.js"]
  search["search"] --> shop
  cartjson["cart.json/+server.js"] --> shop
  shop --> api["API Storefront Shopify"]
```

## Trying it
```bash
pnpm install
pnpm dev
pnpm build
pnpm preview
```

## Cost and gotchas
For your own store, set `VITE_SHOPIFY_API_ENDPOINT` and `VITE_SHOPIFY_STOREFRONT_API_TOKEN` with a Shopify account. Last push early 2025.

## What it is not
It is not a standalone e-commerce engine: catalogue and orders stay with Shopify.

## Alternatives
None named in the README.

## For you
Skip: a web storefront template tied to Shopify and poorly maintained, outside your data field.
