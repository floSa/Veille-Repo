---
schema: 1
depot: oxc-project/tsrs
source_readme_sha: 274106063d5e4bcc
ecrite_le: 2026-12-19
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: surveiller
---

# oxc-project/tsrs

> Remplaçant en Rust du compilateur TypeScript 7 et de son serveur de langage, pour projets TypeScript.

## Le problème
La vérification de types TypeScript consomme beaucoup de mémoire et de temps sur les gros projets.

## Ce que ça fait vraiment
Compilateur et serveur de langage compatibles TypeScript 7, visant 100 % de conformité avec TypeScript 7.1. Un mode `--fast` adapte le nombre de vérificateurs et active des caches. `tsrs-lint` peut servir de backend aux règles typées d'Oxlint. Un paquet `@tsrs/wasm` cible WebAssembly.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  P["Projet TypeScript"] --> T["tsrs : vérification et émission"]
  T --> F["--fast : caches, vérificateurs adaptatifs"]
  T --> L["tsrs-lint"]
  L --> O["Oxlint 1.92+"]
  T --> W["@tsrs/wasm"]
```

## Essayer
```bash
pnpm add -D tsrs
pnpm exec tsrs --noEmit --fast
pnpm add -D oxlint tsrs
TSRS_FAST=1 pnpm exec oxlint --type-aware --type-check
```

## Coût et pièges
Gratuit, Apache-2.0. Conformité incomplète : des différences de diagnostics avec TypeScript sont documentées. Le versionnage suit celui de TypeScript, avec un compteur propre aux préversions.

## Ce que ce n'est pas
Pas encore une version stable : la cible est la 7.1. Pas un nouveau langage, il suit TypeScript.

## Alternatives
tsgolint est cité comme backend actuel des règles typées d'Oxlint, que `tsrs-lint` peut remplacer.

## Pour toi
À surveiller : intéressant si tu maintiens des interfaces ou outils en TypeScript, mais encore jeune et loin du cœur data / IA.

