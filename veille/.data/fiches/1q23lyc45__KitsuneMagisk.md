---
schema: 1
depot: 1q23lyc45/KitsuneMagisk
source_readme_sha: 95527864a970ac11
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, archivé]
verdict: ignorer
---

# 1q23lyc45/KitsuneMagisk

> **Fork archivé de Magisk, gestionnaire d'accès root pour appareils Android.**

## Le problème
Administrer le root d'un appareil Android demande de patcher l'image de démarrage. Ce fork en proposait une variante.

## Ce que ça fait vraiment
`build.py` pilote Gradle pour compiler l'application, le code natif et le stub. `tools/` et `scripts/` servent au patch de boot. Le README n'est plus qu'un avis d'arrêt : ni commit, ni revue, ni version à venir.

## Comment c'est branché
```mermaid
flowchart TD
  BPY["build.py"] --> GRD["build.gradle.kts"]
  GRD --> APP["app/src"]
  GRD --> NAT["native/src"]
  GRD --> STUB["stub/src"]
  SHD["app/shared"] --> APP
  SCR["scripts/"] --> NAT
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Aucun correctif de sécurité promis, sur un logiciel qui agit au niveau root. L'auteur qualifie de contrefaçons les variantes fermées ou obfusquées, qui peuvent contenir des logiciels malveillants.

## Ce que ce n'est pas
Pas le Magisk d'origine, ni un projet maintenu. Le code reste réutilisable sous GPL-3.0 ou ultérieure.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car un outil root archivé est un risque de sécurité et n'apporte rien à un travail data ou IA.

