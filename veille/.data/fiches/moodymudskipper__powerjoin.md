---
schema: 1
depot: moodymudskipper/powerjoin
source_readme_sha: 8bcff62b2f9f47d0
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# moodymudskipper/powerjoin

> **Jointures dplyr enrichies** en R, avec contrôles, gestion des conflits et jointures floues.

## Le problème
Une jointure silencieuse duplique des lignes ou renomme des colonnes sans prévenir.

## Ce que ça fait vraiment
`check_specs()` ignore, informe, avertit ou interrompt sur doublons, clés non appariées, types.
`conflict` fusionne les colonnes homonymes ; `fill` remplit les non-appariés.
Offre jointures floues par formule, récursives et prétraitement des clés.

## Comment c'est branché
```mermaid
flowchart TD
  PP["R/preprocess.R"] --> PJ["R/power_join_mutate.R"]
  PJ --> CK["R/check.R"]
  PJ --> CO["R/conflict.R"]
  CO --> CA["R/coalesce.R"]
  PJ --> FZ["R/fuzzy.R"]
  FZ --> EQ["extended-equality.R"]
```

## Essayer
```bash
Rscript -e 'install.packages("powerjoin")'
```
Le README donne l'appel R `install.packages("powerjoin")`.

## Coût et pièges
Gratuit, il faut R. Les jointures floues calculent un produit cartésien, coûteux sur gros volumes.

## Ce que ce n'est pas
Ne remplace pas dplyr, il l'étend.
Remplace l'ancien paquet safejoin.

## Alternatives
- safejoin : prédécesseur, à éviter selon le README.

## Pour toi
À surveiller si tu travailles en R : des jointures qui échouent bruyamment évitent des erreurs de données.

