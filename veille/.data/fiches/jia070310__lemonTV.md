---
schema: 1
depot: jia070310/lemonTV
source_readme_sha: 5187f7db7d48b1b6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# jia070310/lemonTV

> **Application IPTV pour Android TV, pilotée à la télécommande, en chinois.**

## Le problème
Les lecteurs IPTV généralistes sont peu confortables sur un téléviseur.

## Ce que ça fait vraiment
Lit des sources M3U et TvBox, affiche le guide des programmes avec adresses de repli.
Gère favoris, numéros de chaînes et ajout de source depuis le téléphone sur le réseau local.
Décodage via Media3 et FFmpeg.

## Comment c'est branché
```mermaid
flowchart TD
  b1["settings.gradle.kts"] --> b2["build.gradle.kts"]
  b3["libs.versions.toml"] --> a2["app/build.gradle.kts"]
  b2 --> a2
  a2 --> a1["app/src"]
  o1["iptv-fe.m3u"] --> a1
  o2["generate_icons.py"] --> a1
```

## Essayer
Aucune commande documentée. Installer l'APK des Releases.

## Coût et pièges
Android 5 minimum ; les sources par défaut sont tierces et leur légalité n'est pas précisée.
Guide des programmes servi en partie en HTTP.

## Ce que ce n'est pas
Pas un fournisseur de chaînes garanti.
Développement dérivé d'un projet existant non nommé.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : application de télévision, sans intérêt pour la donnée ou l'IA.

