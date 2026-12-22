---
schema: 1
depot: TheOdinProject/theodinproject
source_readme_sha: 548680ef9f68782a
ecrite_le: 2026-12-22
nature: app
deploiement: SaaS
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# TheOdinProject/theodinproject

> **Application web d'un cursus gratuit** de développement full-stack, destinée aux apprenants.

## Le problème
Les débutants peinent à trouver un parcours ordonné menant à un portfolio employable.

## Ce que ça fait vraiment
Application Rails : les routes mènent aux contrôleurs, puis aux modèles, vues et composants.
Les leçons viennent d'un dépôt de curriculum distinct, importées via `lib/seeds` et `lib/kramdown`.
Les tests couvrent composants, modèles, requêtes et parcours système.

## Comment c'est branché
```mermaid
flowchart TD
  ROUTES["config/routes"] --> CTL["app/controllers"]
  CTL --> MOD["app/models"]
  MOD --> DB["db/schema.rb"]
  CTL --> VIEW["app/views"]
  VIEW --> COMP["app/components"]
  SEED["lib/seeds"] --> DB
  SPEC["spec/"] --> CTL
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Héberger sa propre instance demande Ruby et Rails, sans instructions dans le README.

## Ce que ce n'est pas
Ce dépôt n'est pas le contenu des leçons.
Le cursus vise le web (Ruby, JavaScript, React, SQL), pas la data ni le ML.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour la data ; éventuellement un modèle d'application Rails bien testée.

