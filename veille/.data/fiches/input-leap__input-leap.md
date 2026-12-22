---
schema: 1
depot: input-leap/input-leap
source_readme_sha: 2e9a5c9499b3a1f2
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier, archivé, dernier commit ancien]
verdict: ignorer
---

# input-leap/input-leap

> **Commutateur clavier-souris logiciel pour piloter plusieurs ordinateurs avec un seul jeu de périphériques.**

## Le problème
Travailler sur plusieurs machines oblige à multiplier les claviers ou à acheter un boîtier KVM.

## Ce que ça fait vraiment
Fork de Barrier : un serveur capte clavier et souris et les envoie aux clients quand la souris franchit le bord de l'écran. Partage le presse-papiers, fonctionne sur Windows, macOS, Linux et BSD, avec une interface Qt.

## Comment c'est branché
```mermaid
flowchart TD
  gui["src/gui"] --> srv["src/server"]
  gui --> cli["src/client"]
  lib["src/lib"] --> srv
  lib --> cli
  test["src/test"] --> lib
```

## Essayer
Aucune commande documentée : installer sur chaque machine, désigner un serveur et placer les écrans dans l'interface.

## Coût et pièges
Dépôt archivé. Presse-papiers non géré sous Linux avec Wayland, glisser-déposer absent sous Linux, UTF-8 limité.

## Ce que ce n'est pas
Pas compatible avec Synergy, pas un bureau à distance : l'image n'est pas transmise.

## Alternatives
- Barrier : projet d'origine, considéré comme non maintenu par le README.
- Synergy : le produit dont la lignée est issue.

## Pour toi
À ignorer : un dépôt archivé ne recevra plus de correctifs pour un outil qui transporte tes frappes.

