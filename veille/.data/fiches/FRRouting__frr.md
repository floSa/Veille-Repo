---
schema: 1
depot: FRRouting/frr
source_readme_sha: 97e1676b417b5322
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, licence copyleft]
verdict: ignorer
---

# FRRouting/frr

> **Suite de démons de routage IPv4 et IPv6** pour Linux et BSD, destinée aux opérateurs réseau.

## Le problème
Faire du routage dynamique sur des serveurs sans routeurs propriétaires demande une implémentation des protocoles.

## Ce que ça fait vraiment
Implémente BGP, OSPF, RIP, IS-IS, PIM, LDP, BFD, Babel, VRRP et d'autres ; EIGRP et NHRP sont en alpha.
Le démon `mgmtd` applique une configuration YANG, mais tous les démons n'ont pas migré.
`vtysh` fournit un CLI unifié.
Paquets APT et RPM disponibles.

## Comment c'est branché
Schéma simplifié d'après le diagramme fourni.
```mermaid
flowchart TD
  OP["Opérateur"] --> VT["vtysh.c"]
  OP --> MG["mgmtd"]
  MG --> NB["northbound.c"]
  NB --> BGP["bgpd"]
  NB --> OSPF["ospfd"]
  ZEB["zebra"] --> KER["Noyau"]
```

## Essayer
Aucune commande d'installation dans le README ; voir la documentation.

## Coût et pièges
Gratuit, sous GPLv2+ d'après le README.
Toutes les fonctions ne sont pas disponibles sur chaque plateforme ; 1 059 issues ouvertes.

## Ce que ce n'est pas
Pas un équipement réseau complet ni un outil de supervision.
La configuration centralisée est en cours de développement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : infrastructure réseau pure, utile seulement si tu opères toi-même le routage d'un cluster.

