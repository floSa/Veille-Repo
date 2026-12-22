---
schema: 1
depot: ReSukiSU/ReSukiSU
source_readme_sha: ee7d46361b48f785
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# ReSukiSU/ReSukiSU

> **Solution** de gestion des droits root au niveau du noyau Android, dérivée de KernelSU.

## Le problème
Un utilisateur qui veut les droits root sur son téléphone doit les encadrer.
Les anciens noyaux sont mal servis par les solutions récentes.

## Ce que ça fait vraiment
Gère `su` et les accès root depuis le noyau, avec des profils par application et des modules sans modification du système.
Propose plusieurs modes d'accroche, dont un manuel pour les noyaux 3.4 à 6.18.
Le projet est renommé BakaSU.

## Comment c'est branché
```mermaid
flowchart TD
  KH["kernel/hook"] --> KF["kernel/feature"]
  KF --> UA["uapi/ksu.h"]
  UA --> KS["userspace/ksud"]
  UA --> KU["userspace/ksuinit"]
  KS --> MA["manager/app"]
```

## Essayer
Aucune commande documentée. Le README renvoie à la documentation d'intégration.

## Coût et pièges
Gratuit. Prise en charge officielle des appareils GKI 2.0 (noyau 5.10 et plus) ; au-delà, compiler son noyau.
Rooter peut bloquer l'appareil, annuler la garantie et casser des applications sensibles.

## Ce que ce n'est pas
Pas une application à installer sur un téléphone non préparé.
La partie SUSFS ne se rétroporte que sur les noyaux 4.3 et plus.

## Alternatives
- tiann/KernelSU : le projet amont.
- SukiSU-Ultra/SukiSU-Ultra : la source du fork.
- Magisk : autre outil root cité.

## Pour toi
À ignorer : modification bas niveau d'Android, risquée et sans rapport avec la donnée ou le ML.

