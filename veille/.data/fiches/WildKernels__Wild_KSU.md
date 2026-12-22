---
schema: 1
depot: WildKernels/Wild_KSU
source_readme_sha: 2e50c18a1d384d4f
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft, archivé]
verdict: ignorer
---

# WildKernels/Wild_KSU

> **Solution de root** au niveau noyau pour appareils Android, dérivée de KernelSU.

## Le problème
Obtenir et limiter un accès administrateur sur son propre Android demande un mécanisme intégré au noyau.

## Ce que ça fait vraiment
Le module noyau filtre les demandes selon une liste d'autorisation, le démon Rust `ksud` gère `su`, modules et profils, et une application sert de gestionnaire. Les noyaux 4.4 à 6.6 sont visés.

## Comment c'est branché
```mermaid
flowchart TD
  app["SuperUser.kt"] --> natives["Natives.kt"]
  natives --> super["kernel/supercalls.c"]
  daemon["ksud src/su.rs"] --> super
  super --> allow["kernel/allowlist.c"]
  hook["lsm_hook.c"] --> compat["sucompat.c"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au guide d'installation.

## Coût et pièges
Le root fragilise la sécurité de l'appareil. Des noyaux récents peuvent provoquer un kernel panic sur x86_64. Dépôt archivé.

## Ce que ce n'est pas
Ce n'est pas une application à installer seule : le noyau doit intégrer le pilote ou utiliser une image préparée.

## Alternatives
KernelSU : la base d'origine du projet.

## Pour toi
À ignorer : modification de noyau risquée, projet archivé et sans rapport avec la data.

