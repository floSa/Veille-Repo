---
schema: 1
depot: ipxe/ipxe
source_readme_sha: 4c989193a7e51025
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, licence copyleft]
verdict: surveiller
---

# ipxe/ipxe

> **Micrologiciel** de démarrage réseau qui étend PXE, pour administrateurs de parcs et de serveurs.

## Le problème
Le PXE d'origine est limité.
Démarrer des machines depuis le web ou un stockage réseau demande davantage.

## Ce que ça fait vraiment
Démarre depuis HTTP ou HTTPS, ou depuis un SAN iSCSI, FCoE ou AoE.
Pilote l'amorçage par scripts, avec menus et formulaires.
Remplace la ROM PXE d'une carte réseau ou se charge en chaîne depuis elle.

## Comment c'est branché
```mermaid
flowchart TD
  MK["src/Makefile"] --> CO["src/core"]
  AR["src/arch"] --> CO
  CO --> DR["src/drivers"]
  IN["src/include"] --> CO
  TE["src/tests"] --> CO
  CL["contrib/cloud"] --> MK
```

## Essayer
Aucune commande documentée. Des binaires continus et des versions stables sont téléchargeables.

## Coût et pièges
Gratuit. Flasher la ROM d'une carte comporte un risque : commencer par le chargement en chaîne.
Licence GPL avec des parties sous licences compatibles.

## Ce que ce n'est pas
Pas un système de déploiement complet : le serveur de démarrage et les images restent à fournir.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller si tu administres des nœuds GPU ou des serveurs nus en MLOps, car l'amorçage par HTTP simplifie leur réinstallation ; sinon sans usage.

