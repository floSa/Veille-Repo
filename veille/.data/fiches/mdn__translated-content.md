---
schema: 1
depot: mdn/translated-content
source_readme_sha: 190174a5db02efb8
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# mdn/translated-content

> **Traductions** de la documentation web MDN, pour les contributeurs et relecteurs par langue.

## Le problème
La documentation de référence du web en anglais freine une partie des développeurs.

## Ce que ça fait vraiment
Héberge les pages traduites sous `files/`, une arborescence par langue.
N'accepte des mises à jour que pour les langues ayant une équipe active : fr, ja, ko, pt-BR, ru, zh, es.
Des scripts et un lint vérifient les documents avant relecture.

## Comment c'est branché
```mermaid
flowchart TD
  C["CONTRIBUTING.md"] --> FR["files/fr"]
  FR --> L["lint markdown"]
  ZH["files/zh-cn"] --> D["check-document-locale.js"]
  RU["files/ru"] --> U["check-url-locale.js"]
  L --> P["PEERS_GUIDELINES.md"]
  D --> P
```

## Essayer
Aucune commande documentée. Lire `CONTRIBUTING.md` puis choisir un ticket `l10n-fr`.

## Coût et pièges
Gratuit. Les pages traduites peuvent retarder sur l'original anglais.

## Ce que ce n'est pas
Pas le contenu anglais ni le moteur du site MDN.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : on consulte MDN sur le site ; ce dépôt ne sert qu'à contribuer aux traductions.

