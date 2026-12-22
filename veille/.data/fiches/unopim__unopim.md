---
schema: 1
depot: unopim/unopim
source_readme_sha: 155d9eca11c3f4f0
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# unopim/unopim

> **Gestion d'informations produit** (PIM et DAM) sous Laravel, avec agent IA.

## Le problème
Les fiches produit dispersées dans des tableurs divergent d'un canal de vente à l'autre.

## Ce que ça fait vraiment
Centralise produits, attributs, langues, devises et canaux, avec versions.
Importe et exporte en CSV, XLSX et ZIP, expose une API REST et des webhooks.
Génère contenus, images et traductions via des fournisseurs d'IA à configurer.
Un agent conversationnel cherche et modifie les produits.

## Comment c'est branché
```mermaid
flowchart TD
  web["public/index.php"] --> boot["bootstrap/app.php"]
  api["routes/api.php"] --> mod["packages/Webkul"]
  boot --> mod
  ai["config/ai.php"] --> mod
  mod --> db["database/migrations"]
  compose["compose.yaml"] --> web
```

## Essayer
```bash
curl -O https://raw.githubusercontent.com/unopim/unopim/3.x/compose.yaml
docker compose up -d
```

## Coût et pièges
Sans Docker : PHP 8.4, Composer et MySQL, MariaDB ou PostgreSQL. Les fonctions IA consomment tes clés d'API ; certains connecteurs sont payants.
Sans worker de file d'attente, imports, webhooks et tâches IA ne s'exécutent pas.

## Ce que ce n'est pas
Pas une boutique en ligne : il alimente des canaux comme Shopify ou Bagisto.
Les chiffres de montée en charge viennent de l'éditeur.

## Alternatives
Aucun PIM concurrent nommé dans le README.

## Pour toi
À ignorer sauf mission e-commerce avec catalogue à enrichir par IA : c'est un produit métier PHP, pas une brique data.

