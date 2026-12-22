---
schema: 1
depot: qualcomm-linux/kernel
source_readme_sha: d9e6892ff2c83807
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# qualcomm-linux/kernel

> **Arbre du noyau Linux** suivi par Qualcomm, pour développeurs de pilotes et de matériel.

## Le problème
Un fabricant de puces doit préparer le support de son matériel par rapport au noyau Linux.

## Ce que ça fait vraiment
C'est le noyau Linux : gestion du matériel, ordonnanceur, systèmes de fichiers, réseau et pilotes.
Les programmes passent par les interfaces `include/uapi` ; le code propre au processeur vit dans `arch/`.
Le README est celui du noyau amont, sans précision sur les apports Qualcomm.

## Comment c'est branché
```mermaid
flowchart TD
  UA["include/uapi"] --> KE["kernel/sched"]
  KE --> FS["fs"]
  KE --> NE["net"]
  FS --> DR["drivers"]
  NE --> DR
  DR --> AR["arch/arm64"]
  MK["Makefile et Kconfig"] --> KE
```

## Essayer
```bash
make htmldocs
```
La construction du noyau est décrite dans `Documentation/admin-guide/quickly-build-trimmed-linux.rst`.

## Coût et pièges
Compilation longue et chaîne d'outils à installer (voir `Documentation/process/changes.rst`).
Les assistants IA doivent lire `Documentation/process/coding-assistants.rst` avant de contribuer.

## Ce que ce n'est pas
Pas une distribution prête à installer.
La différence avec le noyau amont n'est pas documentée.

## Alternatives
- kernel.org : le noyau amont, cité par le README.

## Pour toi
À ignorer : utile seulement pour du développement noyau sur matériel Qualcomm, pas pour entraîner ou servir des modèles.

