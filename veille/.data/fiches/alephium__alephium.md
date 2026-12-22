---
schema: 1
depot: alephium/alephium
source_readme_sha: d4208a53ebfd9b4f
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# alephium/alephium

> **Implémentation de référence d'une blockchain fragmentée à preuve de travail, pour opérateurs de nœuds.**

## Le problème
Les chaînes à preuve de travail passent mal à l'échelle.
Les contrats de type EVM exposent aussi des classes d'attaques connues.

## Ce que ça fait vraiment
Nœud en Scala avec l'algorithme BlockFlow sur un modèle UTXO à état.
La VM Ralph exécute les contrats.
Le module `app` assemble le nœud avec API HTTP, WebSocket et portefeuille.

## Comment c'est branché
```mermaid
flowchart TD
  CR["crypto/src"] --> PR["protocol/src"]
  PR --> FL["flow/src"]
  FL --> RA["ralph/src"]
  FL --> APP["app/src"]
  API["api/src"] --> APP
  WA["wallet/src"] --> APP
```

## Essayer
```bash
make assembly
make docker
make test
```

## Coût et pièges
Java 11 ou plus, et SBT pour compiler. Sur le réseau principal, un seul broker est admis, sinon le nœud refuse de démarrer.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque à intégrer dans une application.
Les affirmations de sécurité et d'énergie sont celles du projet.

## Alternatives
Aucune citée ; le README se compare à Bitcoin et Ethereum.

## Pour toi
À ignorer : blockchain, hors du périmètre data, IA et MLOps.

