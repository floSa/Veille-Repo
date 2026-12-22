# openfoodfacts/openfoodfacts-explorer

> **New SvelteKit front end** of Open Food Facts for searching, comparing and enriching products.

## The problem
The current interface evolves slowly and makes contributing harder.

## What it actually does
Search, barcode scanning, product page, knowledge panels, prices, comparison.
Editing of information, nutrition and photos after OAuth login.
Queries the Open Food Facts and Open Prices APIs.

## How it is wired
```mermaid
flowchart TD
S["search/+page.svelte"] --> SA["search.ts"]
SA --> API["API Open Food Facts"]
SC["scan"] --> P["fiche produit"]
P --> PA["product.ts"]
PA --> API
P --> PR["Prices.svelte"]
E["édition"] --> PA
```

## Trying it
```bash
cp .env.example .env
pnpm install
pnpm run dev
```

## Cost and gotchas
Early development, not production-ready according to the README.
AGPL-3.0.

## What it is not
Not the database itself.
Not the official site in service.

## Alternatives
None named apart from the current Open Food Facts front end.

## For you
Watch, since Open Food Facts open data serves data projects, but this repository is only its interface.
