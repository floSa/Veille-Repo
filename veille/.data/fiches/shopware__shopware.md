---
schema: 1
depot: shopware/shopware
source_readme_sha: 614ee87582fa3ef7
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# shopware/shopware

> Plateforme e-commerce headless basée sur Symfony et Vue, pour marchands et agences.

## Le problème
Monter une boutique sur mesure demande panier, administration et points d'extension.

## Ce que ça fait vraiment
Fournit une boutique prête à l'emploi, utilisable aussi comme dépendance et cadre de développement.
Approche API d'abord, avec vitrine et administration, recherche via Elasticsearch.
S'étend par des applications (recommandé) ou des plugins accédant au processus et à la base.

## Comment c'est branché
```mermaid
flowchart TD
  SF["Storefront"] --> CART["Checkout"]
  SF --> AUTH["AuthController.php"]
  ADM["Administration"] --> SRCH["AdminSearcher.php"]
  SRCH --> ES["Elasticsearch"]
  APP["App system"] --> FW["Framework.php"]
  PLG["Plugin.php"] --> FW
```

## Essayer
Aucune commande documentée dans le README : il renvoie au gabarit flex et à l'installeur web.

## Coût et pièges
Cœur sous MIT ; l'offre cloud et certaines fonctions sur site sont payantes.
Le besoin réel est un hébergement PHP. Contribuer demande de signer un CLA.

## Ce que ce n'est pas
Pas un service clé en main gratuit : l'auto-hébergement est à ta charge.
Pas un outil d'analyse des ventes.

## Alternatives
Aucune plateforme concurrente nommée dans le README.

## Pour toi
À ignorer sauf mission e-commerce : écosystème PHP, loin d'une pile data ou IA.

