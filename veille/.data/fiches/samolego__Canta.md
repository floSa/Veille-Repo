---
schema: 1
depot: samolego/Canta
source_readme_sha: 67cc4b435bf19852
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# samolego/Canta

> **Désinstalleur d'applications Android** préinstallées, sans root, via Shizuku.

## Le problème
Les applications imposées par le constructeur ne se désinstallent pas depuis les réglages.

## Ce que ça fait vraiment
Désinstalle applications système ou utilisateur en passant par Shizuku.
Propose des recommandations issues de la Universal Debloat List.
Retrouve les applications déjà retirées.
Version web utilisable par USB depuis un navigateur Chromium.

## Comment c'est branché
```mermaid
flowchart TD
  AND["androidApp/src"] --> UI["composeApp/src"]
  WEB["webApp/src"] --> UI
  UI --> PKG["packages/src"]
  PKG --> STUB["hiddenApiStubs"]
  PKG --> HLP["helper/src"]
```

## Essayer
Aucune commande documentée : installer et activer Shizuku, puis Canta, et toucher la corbeille.

## Coût et pièges
Gratuit (LGPL-3.0). Android 9 minimum. Retirer une application critique peut provoquer un redémarrage en boucle et imposer une réinitialisation d'usine.

## Ce que ce n'est pas
Pas une garantie contre la perte de données : usage à tes risques.
Certaines applications d'appareils Oplus résistent.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : nettoyage de téléphone personnel, sans lien avec ton métier.

