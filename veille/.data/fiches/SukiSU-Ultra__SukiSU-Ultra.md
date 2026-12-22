---
schema: 1
depot: SukiSU-Ultra/SukiSU-Ultra
source_readme_sha: 4b550dec2063e06e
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

# SukiSU-Ultra/SukiSU-Ultra

> **Solution de root Android au niveau du noyau**, dérivée de KernelSU.

## Le problème
Obtenir et contrôler l'accès root sur son propre appareil demande une intégration au noyau.

## Ce que ça fait vraiment
Gère `su` et les droits root par application avec des profils.
Une application gestionnaire et un démon `ksud` parlent au noyau.
Prend en charge les modules KPM et la configuration susfs, qui masque le root.

## Comment c'est branché
```mermaid
flowchart TD
  UI["MainActivity.kt"] --> SVC["KsuService.kt"]
  SVC --> SC["dispatch.c"]
  KSUD["ksud"] --> UAPI["supercall.h"]
  SC --> UAPI
  SC --> AL["allowlist.c"]
  SC --> SEL["sepolicy.c"]
```

## Essayer
Aucune commande documentée : flasher une image de démarrage (GKI) ou compiler le noyau, selon `guide/installation.md`.

## Coût et pièges
Gratuit (GPL-3.0). Flasher un noyau peut rendre l'appareil inutilisable. Surtout `arm64-v8a` ; noyaux anciens à compiler à la main.

## Ce que ce n'est pas
Ce n'est pas KernelSU officiel : la compatibilité diverge.
Le masquage du root peut enfreindre les conditions de certaines applications.

## Alternatives
- tiann/KernelSU : le projet d'origine.
- Magisk : autre outil de root cité.

## Pour toi
Ignorer : personnalisation Android à risque, sans rapport avec la data ou le MLOps.

