---
schema: 1
depot: Kong/docs.konghq.com
source_readme_sha: cbadfadba25ef6d5
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [archivé, matière insuffisante]
verdict: ignorer
---

# Kong/docs.konghq.com

> **Ancien code source du site de documentation de Kong, désormais abandonné.**

## Le problème
Publier la documentation de nombreux produits demande un site généré et contrôlé.
Ce dépôt n'assure plus ce rôle.

## Ce que ça fait vraiment
Site Jekyll dont des plugins Ruby produisent les pages à partir de specs OpenAPI et de scripts Lua.
Des outils vérifient les liens cassés et gèrent la traduction.
Le déploiement passe par Netlify.

## Comment c'est branché
```mermaid
flowchart TD
  API["api-specs"] --> AE["autodoc-conf-ee/run.lua"]
  AE --> NAV["autodoc-nav/run.lua"]
  NAV --> CFG["jekyll.yml"]
  CFG --> PL["app/_plugins"]
  CFG --> NET["netlify.toml"]
  NET --> BLC["broken-link-checker"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Le contenu n'est plus mis à jour : ne pas s'y fier. La documentation est passée sur developer.konghq.com.

## Ce que ce n'est pas
Ce n'est pas la documentation actuelle de Kong.
Ce n'est pas non plus la passerelle Kong elle-même.

## Alternatives
Kong/developer.konghq.com : le dépôt du site actuel.

## Pour toi
À ignorer : dépôt archivé et remplacé.

