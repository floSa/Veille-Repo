---
schema: 1
depot: BtbN/FFmpeg-Builds
source_readme_sha: 4f6f817fd57c5524
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: adopter
---

# BtbN/FFmpeg-Builds

> **Builds statiques FFmpeg** automatiques pour Windows et Linux, x86_64 et arm64.

## Le problème
Obtenir un FFmpeg récent et complet, sans le compiler soi-même avec toutes ses dépendances, est pénible.

## Ce que ça fait vraiment
Publie des builds quotidiens ; celui de fin de mois est gardé deux ans et `latest` a une URL stable.
Une compilation en conteneurs Docker assemble chaque dépendance depuis `scripts.d`.
Les variantes règlent licence et liaison, statique ou partagée.

## Comment c'est branché
```mermaid
flowchart TD
  B["build.sh"] --> M["makeimage.sh"]
  M --> IMG["images/base"]
  B --> V["variants/"]
  V --> S["scripts.d/"]
  S --> P["patches/"]
  CI[".github/workflows/build.yml"] --> B
```

## Essayer
```bash
./makeimage.sh target variant
./build.sh target variant
```

## Coût et pièges
Gratuit ; compilation maison : bash et Docker. Linux à partir de glibc 2.28.
`gpl` et `nonfree` limitent la redistribution ; `lto` est très expérimental.

## Ce que ce n'est pas
Pas FFmpeg lui-même, et pas de builds automatiques 32 bits ni macOS annoncés.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À adopter pour figer un FFmpeg récent dans des pipelines audio ou vidéo, en épinglant un build mensuel.

