---
schema: 1
depot: VERT-sh/VERT
source_readme_sha: 75b4faf25ff7cd2d
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# VERT-sh/VERT

> **Convertisseur de fichiers** dans le navigateur par WebAssembly, pour éviter l'envoi au cloud.

## Le problème
Les convertisseurs en ligne imposent d'envoyer ses fichiers à un tiers et limitent leur taille.

## Ce que ça fait vraiment
Il convertit images, audio et documents localement, avec plus de 250 formats annoncés.
Interface Svelte, Web Workers et modules WASM dont pandoc.
La vidéo peut passer par un démon serveur `vertd`, auto-hébergeable.

## Comment c'est branché
```mermaid
flowchart TD
  NX["Nginx"] --> UI["SvelteKit UI"]
  UI --> PW["workers/pandoc.ts"]
  UI --> VW["workers/vips.ts"]
  PW --> WASM["WASM"]
  VW --> WASM
  UI --> VD["vertd"]
```

## Essayer
Aucune commande dans le README ; une instance vert.sh existe et la documentation couvre Docker.

## Coût et pièges
Gratuit. La vidéo sur l'instance officielle est traitée côté serveur, donc pas entièrement locale.
AGPL-3.0 si l'on modifie et expose le service ; l'architecture mentionne aussi Plausible.

## Ce que ce n'est pas
Ce n'est pas un outil en ligne de commande pour des lots en pipeline.
Pas une garantie de confidentialité totale pour la vidéo.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : intéressant à héberger en interne pour convertir des documents sensibles sans les confier à un tiers.

