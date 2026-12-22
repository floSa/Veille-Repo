---
schema: 1
depot: usetrmnl/terminus
source_readme_sha: 005c7672519df994
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# usetrmnl/terminus

> **Serveur auto-hébergé pour gérer des écrans TRMNL sur son propre réseau.**

## Le problème
Le service hébergé TRMNL ne convient pas à qui veut garder réseau et données chez soi.

## Ce que ça fait vraiment
Offre tableau de bord, appareils, capteurs, API, écrans, playlists, extensions et comptes.
Prend en charge des appareils virtuels.
Reste compatible avec le serveur Core, avec des fonctions propres.

## Comment c'est branché
```mermaid
flowchart TD
  DK["Dockerfile et compose.yml"] --> CR["config.ru"]
  CR --> ACT["app/actions"]
  ACT --> CT["app/contracts"]
  ACT --> VW["app/views"]
  ACT --> AS["app/aspects"]
  CR --> SA["slices/authentication"]
```

## Essayer
```bash
git clone https://github.com/usetrmnl/terminus
cd terminus
bin/setup
```

## Coût et pièges
Logiciel gratuit ; l'écran TRMNL s'achète. Hors Docker, il faut Ruby, Node, PostgreSQL et Valkey. Le firmware 1.6.10 ou plus demande Terminus 0.42.0 ou plus.

## Ce que ce n'est pas
Ce n'est pas un produit stable : bêta avant 1.0, des changements à gérer sont possibles.

## Alternatives
- pradeepbbl/terminus-kubernetes : variante de déploiement Kubernetes.

## Pour toi
Ignorer, car c'est un gadget d'affichage, sauf envie d'un écran de suivi de métriques à la maison.

