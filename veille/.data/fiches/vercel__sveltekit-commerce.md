---
schema: 1
depot: vercel/sveltekit-commerce
source_readme_sha: 70a629b0f8d84e3f
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, compte à créer]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [dernier commit ancien, dépend d'un SaaS]
verdict: ignorer
---

# vercel/sveltekit-commerce

> **Modèle de boutique** en ligne SvelteKit et Tailwind, branché sur Shopify.

## Le problème
Monter une vitrine sur mesure devant Shopify demande de câbler le catalogue et le panier. Un gabarit évite de partir de zéro.

## Ce que ça fait vraiment
Les fichiers serveur de `src/routes` interrogent l'API Storefront via `src/utils/shopify.js`. Des composants affichent les produits et la recherche, tandis que `store.js` et `cart.json` gèrent le panier. Des identifiants Shopify en lecture seule sont fournis par défaut.

## Comment c'est branché
```mermaid
flowchart TD
  layout["+layout.svelte"] --> header["Header.svelte"]
  header --> cart["ShoppingCart.svelte"]
  home["+page.server.js"] --> shop["src/utils/shopify.js"]
  search["search"] --> shop
  cartjson["cart.json/+server.js"] --> shop
  shop --> api["API Storefront Shopify"]
```

## Essayer
```bash
pnpm install
pnpm dev
pnpm build
pnpm preview
```

## Coût et pièges
Pour sa propre boutique, renseigner `VITE_SHOPIFY_API_ENDPOINT` et `VITE_SHOPIFY_STOREFRONT_API_TOKEN` avec un compte Shopify. Dernier push début 2025.

## Ce que ce n'est pas
Ce n'est pas un moteur e-commerce autonome : catalogue et commandes restent chez Shopify.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : gabarit de vitrine web lié à Shopify et peu entretenu, hors de ton champ data.

