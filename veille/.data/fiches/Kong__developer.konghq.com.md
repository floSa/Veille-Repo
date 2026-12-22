---
schema: 1
depot: Kong/developer.konghq.com
source_readme_sha: 6ff3e3ac40f4bab7
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# Kong/developer.konghq.com

> **Sources du site de documentation Kong**, pour les contributeurs à la documentation de ses produits.

## Le problème
La documentation de nombreux produits et plugins doit rester cohérente avec leurs schémas.
La rédiger sans génération ni vérification la fait dériver.

## Ce que ça fait vraiment
Jekyll génère le site à partir de app/ : plugins, guides et références, alimentés par schémas et spécifications d'API.
Vite et Tailwind produisent les assets.
Des outils vérifient liens et exemples, puis Netlify publie.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> JK["jekyll.yml"]
  MK --> VITE["vite.config.ts"]
  API["api-specs"] --> PLG["app/_kong_plugins"]
  SCH["app/_schemas"] --> PLG
  JK --> NET["netlify.toml"]
  AT["tools/automated-tests"] --> HOW["app/_how-tos"]
```

## Essayer
```bash
make install
cp .env.example .env
make run
```

## Coût et pièges
mise et libyaml requis. La génération complète est longue : limiter avec KONG_PRODUCTS. Les pages OAS exigent VITE_PORTAL_API_URL.

## Ce que ce n'est pas
Ce n'est pas la passerelle Kong.
Ce n'est pas un générateur de documentation générique.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer comme dépôt : si tu utilises Kong AI Gateway, lis le site publié plutôt que ses sources.

