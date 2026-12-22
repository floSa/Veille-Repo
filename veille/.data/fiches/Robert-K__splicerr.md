---
schema: 1
depot: Robert-K/splicerr
source_readme_sha: 0b2c25ab92d4614c
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# Robert-K/splicerr

> **Client de bureau alternatif** à la bibliothèque de samples Splice, sans authentification.

## Le problème
Parcourir et glisser des samples dans son logiciel de musique demande l'application officielle avec compte.

## Ce que ça fait vraiment
Cherche des samples avec suggestions, tags et tri par popularité ou tempo.
Prévisualise les formes d'onde et permet le glisser-déposer.
Interroge une API GraphQL depuis une interface Svelte dans une coque Tauri.

## Comment c'est branché
```mermaid
flowchart TD
  RT["src/routes"] --> LB["src/lib"]
  GQ["schema.graphql"] --> LB
  LB --> RS["src-tauri/src"]
  TC["tauri.conf.json"] --> RS
  VC["vite.config.js"] --> RT
```

## Essayer
```bash
git clone https://github.com/robert-k/splicerr
pnpm i
pnpm tauri dev
```

## Coût et pièges
Prérequis Tauri (Rust) et pnpm. Accéder à des samples d'un service payant sans compte pose une question de droits.
L'API non documentée peut changer à tout moment.

## Ce que ce n'est pas
Pas affilié à Splice.
Aucune licence déclarée pour le code.

## Alternatives
- ascpixi/Splicedd : le projet d'origine dont celui-ci est une réécriture.

## Pour toi
Ignorer : outil musical à la légalité douteuse et sans rapport avec la data.

