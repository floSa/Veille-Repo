---
schema: 1
depot: OpenSID/OpenSID
source_readme_sha: 04295a9d923892ad
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# OpenSID/OpenSID

> **Un système d'information de village pour les administrations rurales indonésiennes.**

## Le problème
La gestion villageoise manque d'outils pour les services publics et la transparence.

## Ce que ça fait vraiment
Application web avec une partie historique CodeIgniter en migration vers Laravel.
Modules optionnels, gestionnaire de fichiers et tests Playwright.
Version publique, et version premium recevant les nouveautés six mois plus tôt.

## Comment c'est branché
```mermaid
flowchart TD
  I["index.php"] --> C["donjo-app/controllers"]
  C --> M["donjo-app/models"]
  M --> E["app/Models"]
  R["app/Repositories"] --> E
  X["Modules"] --> R
  T["tests/playwright"] --> I
```

## Essayer
Aucune commande documentée. Une démo en ligne est proposée sur https://demosid.opendesa.id.

## Coût et pièges
Gratuit en version publique ; certaines fonctions restent réservées à la version premium.
Le README annonce une GPL-3.0 que GitHub n'identifie pas.

## Ce que ce n'est pas
Ce n'est pas un ERP généraliste : il est conçu pour les villages d'Indonésie, documentation en indonésien.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car le métier visé est l'administration villageoise indonésienne.

