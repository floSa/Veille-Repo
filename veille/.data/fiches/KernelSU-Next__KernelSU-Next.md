---
schema: 1
depot: KernelSU-Next/KernelSU-Next
source_readme_sha: b555d9bfb9208143
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# KernelSU-Next/KernelSU-Next

> **Gestion des droits root** au niveau du noyau Android, pour utilisateurs avancés de leurs appareils.

## Le problème
Contrôler finement quelles applications obtiennent les droits root sur Android est difficile depuis l'espace utilisateur seul.

## Ce que ça fait vraiment
Gère `su` dans le noyau (4.4 à 6.18, arm64 et x86_64), avec profils par application, modules sans modification du système, sauvegarde et blocage de modules jugés suspects. Une application de gestion pilote un démon Rust.

## Comment c'est branché
```mermaid
flowchart TD
  UI["MainActivity.kt"] --> N["Natives.kt"]
  N --> J["jni.cc"]
  D["ksud main.rs"] --> MO["module.rs"]
  D --> PR["profile.rs"]
  SC["supercall.c"] --> AL["allowlist.c"]
  H["syscall hooks"] --> AL
  D --> SE["selinux.c"]
```

## Essayer
Aucune commande documentée dans le README : voir le guide d'installation du site.

## Coût et pièges
Exige de flasher un noyau ou de charger un module ; risque de panne. Des noyaux x86_64 récents peuvent provoquer un kernel panic.

## Ce que ce n'est pas
Pas une application à installer sans préparation. Le root affaiblit la sécurité de l'appareil et peut bloquer des applications.

## Alternatives
- KernelSU : projet d'origine dont celui-ci dérive.
- Magisk : source d'inspiration pour l'implémentation root.

## Pour toi
Ignorer : modification bas niveau d'Android, hors du périmètre data et MLOps.

