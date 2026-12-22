---
schema: 1
depot: osfans/trime
source_readme_sha: a2fd576cd6f1c056
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# osfans/trime

> **Clavier Android** basé sur le moteur Rime, pour saisir le chinois et ses dialectes.

## Le problème
Les claviers courants couvrent mal les dialectes et les méthodes de saisie par forme.

## Ce que ça fait vraiment
Frontal Android de librime via JNI, avec méthodes phonétiques et par forme configurables. Code Kotlin et Java, données Rime, génération de code et correctif de dépendance.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> BL["build-logic"]
  BL --> GV["libs.versions.toml"]
  GV --> SRC["app/src"]
  CG["codegen"] --> SRC
  DAT["app/data"] --> SRC
  PA["patches/lua.patch"] --> SRC
```

## Essayer
```bash
git clone git@github.com:osfans/trime.git
git submodule update --init --recursive
make debug
```

## Coût et pièges
Compiler demande SDK et NDK Android, JDK 17 et Python 3. Les configurations de saisie s'ajoutent à part.

## Ce que ce n'est pas
Pas un clavier généraliste orienté français ou anglais.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : saisie chinoise sur mobile, sans lien avec data ou IA.

