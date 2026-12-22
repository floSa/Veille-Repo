---
schema: 1
depot: ergoplatform/ergo
source_readme_sha: 358688c3713e42ff
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# ergoplatform/ergo

> **Nœud de référence de la cryptomonnaie Ergo, à preuve de travail, en Scala.**

## Le problème
Participer au réseau Ergo sans confiance en un tiers exige de valider soi-même les blocs.

## Ce que ça fait vraiment
Implémente le protocole : contrats ErgoScript, preuve de travail Autolykos2, portefeuille.
Propose un démarrage par instantané, NiPoPoW et un mode sans état pour les machines limitées.
Modules séparés : `ergo-core`, `ergo-wallet` et `avldb`.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["ergo-core"] --> SM["src/main - nœud"]
  WAL["ergo-wallet"] --> SM
  AVL["avldb"] --> CORE
  SM --> ST["src/test"]
  SM --> IT["src/it - Docker"]
```

## Essayer
Construction et lancement : voir la documentation officielle. Tests cités :
```bash
sbt test
```

## Coût et pièges
Disque et mémoire conséquents pour un nœud complet ; horloge synchronisée et machine de confiance requises.
La prérogative « beaucoup de RAM » est une estimation : le README ne chiffre rien.

## Ce que ce n'est pas
Pas un portefeuille grand public ni un conseil d'investissement.
Pas de protection contre les attaques par canal auxiliaire.

## Alternatives
Aucune nommée dans le README pour le nœud.

## Pour toi
À ignorer : blockchain, hors du périmètre data et IA.

