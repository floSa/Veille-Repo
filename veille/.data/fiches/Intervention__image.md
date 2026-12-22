---
schema: 1
depot: Intervention/image
source_readme_sha: 972222dd2911c5ca
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Intervention/image

> **Traitement d'images** en PHP avec une interface unique sur GD, Imagick ou libvips.

## Le problème
Chaque extension d'image PHP a sa propre API verbeuse.

## Ce que ça fait vraiment
Lit, redimensionne, compose et encode des images avec une interface fluide.
Pilotes interchangeables, images animées prises en charge.
Indépendant du framework.

## Comment c'est branché
```mermaid
flowchart TD
  CMP["composer.json"] --> ITF["src/Interfaces"]
  ITF --> MOD["src/Modifiers"]
  ITF --> DRV["src/Drivers"]
  MOD --> DRV
  COL["src/Colors"] --> DRV
  UT["tests/Unit"] --> DRV
```

## Essayer
```bash
composer require intervention/image
```

## Coût et pièges
PHP 8.3 ou plus, Mbstring et une extension d'image (GD, Imagick ou libvips).

## Ce que ce n'est pas
Pas un outil de vision par ordinateur.
Inutile hors de PHP.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : bibliothèque PHP, alors que ton travail d'image se fait en Python.

