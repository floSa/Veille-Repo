---
schema: 1
depot: termux/termux-packages
source_readme_sha: 1075c182a96572aa
ecrite_le: 2026-12-22
nature: outil
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# termux/termux-packages

> **Recettes de compilation** des paquets de Termux, l'environnement Linux sur Android.

## Le problème
Les logiciels Linux ne se compilent pas tels quels pour Android.

## Ce que ça fait vraiment
Chaque paquet a un `build.sh` et des correctifs, rangé selon son type.
`build-package.sh`, dans l'image Docker fournie, compile la recette avec les correctifs du NDK.
`build-all.sh` enchaîne les paquets.

## Comment c'est branché
```mermaid
flowchart TD
  BA["build-all.sh"] --> BP["build-package.sh"]
  DK["scripts/Dockerfile"] --> BP
  NDK["ndk-patches"] --> BP
  BP --> PK["packages"]
  BP --> X["x11-packages"]
  BP --> RT["root-packages"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Compiler demande du temps et de l'espace disque ; licence à vérifier, chaque paquet ayant la sienne.

## Ce que ce n'est pas
Pas l'application Termux elle-même.
Pas nécessaire pour simplement installer des paquets.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car cela ne sert qu'à empaqueter pour Android, hors de tes usages data et MLOps.

