---
schema: 1
depot: processwire/processwire
source_readme_sha: ac07d11321025df6
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [service tiers]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# processwire/processwire

> **CMS et framework** PHP à champs personnalisés, pour développeurs et designers de sites.

## Le problème
Beaucoup de CMS imposent leur structure de contenu et leur balisage.
Leurs mises à jour sont parfois risquées.

## Ce que ça fait vraiment
On définit champs et gabarits, puis on manipule le contenu par une API PHP.
Une interface d'administration sert aux clients.
La mise à jour consiste surtout à remplacer le dossier `wire/`.

## Comment c'est branché
```mermaid
flowchart TD
  I["index.php"] --> C["wire/core"]
  C --> M["wire/modules"]
  M --> A["wire/templates-admin"]
  I --> S["site-blank/config.php"]
  S --> T["site-blank/templates"]
  INS["install.php"] --> SI["site-blank/install"]
```

## Essayer
Aucune commande : extraire les fichiers dans un dossier servi en HTTP puis ouvrir l'URL pour lancer l'installateur.

## Coût et pièges
Cœur gratuit, certains modules Pro sont payants. Il faut PHP, une base de données et un serveur web. Ne pas laisser le mode débogage en production.

## Ce que ce n'est pas
Pas un constructeur de site sans code. Ce n'est pas un outil Python.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour un profil data ou IA, sauf si tu dois maintenir un site PHP.

