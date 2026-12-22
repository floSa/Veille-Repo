---
schema: 1
depot: G-Ray/pikatorrent
source_readme_sha: 7c8ae14da953e5ca
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# G-Ray/pikatorrent

> **Client** torrent multiplateforme avec lecture en continu, pour le grand public.

## Le problème
Les clients torrent sont souvent pensés pour des utilisateurs avertis et mal adaptés au mobile.

## Ce que ça fait vraiment
Application Flutter pour Windows, Linux, macOS, Android et iOS (ce dernier expérimental).
Télécharge et lit les médias en continu.
Le dossier `www` porte le site, `docs` le développement et le streaming.

## Comment c'est branché
```mermaid
flowchart TD
  LIB["app/lib main.dart"] --> AND["app/android"]
  LIB --> IOS["app/ios"]
  LIB --> MAC["app/macos"]
  LIB --> WIN["app/windows"]
  DST["docs/streaming.md"] --> LIB
  WC["www/content"] --> WL["www/lib"]
```

## Essayer
Aucune commande dans le README : installation par les magasins d'applications ou les archives publiées.

## Coût et pièges
Gratuit. Le zip Linux exige `mpv`. La version 0.10.0 ne reprend pas les anciens torrents sans copie manuelle.

## Ce que ce n'est pas
Pas un anonymiseur ni un fournisseur de contenus.
Les versions sont annoncées en bêta : des fonctions peuvent changer ou casser.

## Alternatives
- WebTorrent desktop : cité comme référence pour le streaming sur ordinateur.

## Pour toi
À ignorer : utile à titre personnel seulement, sans apport pour un travail data ou MLOps.

