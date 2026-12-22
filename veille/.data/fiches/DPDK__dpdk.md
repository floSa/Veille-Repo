---
schema: 1
depot: DPDK/dpdk
source_readme_sha: 6406ee4502adbfec
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# DPDK/dpdk

> **Bibliothèques et pilotes** de traitement rapide de paquets réseau, pour développeurs système Linux et FreeBSD.

## Le problème
La pile réseau du noyau limite le débit de paquets des applications réseau intensives.

## Ce que ça fait vraiment
Fournit des bibliothèques et des pilotes en espace utilisateur.
`lib/ethdev` expose les ports réseau, `drivers/net` les cartes, et `lib/eal` abstrait l'environnement.
Construit avec Meson, testé par `app/test` et `dts`.
Supporte plusieurs architectures de processeurs.

## Comment c'est branché
```mermaid
flowchart TD
  MES["meson.build"] --> EAL["lib/eal"]
  PMD["app/test-pmd"] --> ETH["lib/ethdev"]
  EXS["examples/ l3fwd"] --> ETH
  ETH --> DNET["drivers/net"]
  EAL --> DBUS["drivers/bus"]
  DBUS --> DNET
```

## Essayer
Aucune commande documentée dans le README ; voir le dossier `doc`.

## Coût et pièges
Il faut compiler et disposer d'un matériel réseau pris en charge.
GitHub ne détecte pas de licence ; le README indique BSD-3-Clause pour le cœur et GPL-2.0 pour les composants noyau.

## Ce que ce n'est pas
Pas une application prête à l'emploi ni une pile TCP/IP complète décrite ici.
Le README est trop court pour juger de la prise en main.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : traitement de paquets bas niveau, pertinent seulement si tu gères toi-même le réseau d'un cluster.

