---
schema: 1
depot: Spotui/Spotui
source_readme_sha: 8f87c6d4d1b25ac5
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# Spotui/Spotui

> **Clone Android** de Spotify relié au compte de l'utilisateur, en Jetpack Compose.

## Le problème
L'auteur veut l'expérience Spotify dans une application tierce. Le README ne formule pas d'autre besoin.

## Ce que ça fait vraiment
Gère playlists, titres aimés, paroles synchronisées et file de recommandations du compte. Le flux audio vient de YouTube, avec téléchargements, dont du FLAC résolu via un projet tiers.

## Comment c'est branché
```mermaid
flowchart TD
  SET["settings.gradle.kts"] --> APP["app - interface Compose"]
  APP --> SPO["spotify - métadonnées"]
  APP --> INN["innertube - flux YouTube"]
  SPO --> INN
  SIGN["sign-release.sh"] --> APP
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Compte Spotify nécessaire. L'écoute et le téléchargement hors des canaux officiels risquent d'enfreindre les conditions de Spotify et les droits d'auteur, avec suspension possible du compte.

## Ce que ce n'est pas
Ce n'est pas une application officielle ; elle se dit à but éducatif. Toute évolution des services sous-jacents peut la casser.

## Alternatives
- Meld : la couche métadonnées et flux dont il reprend le travail.
- Neptune : le clone d'origine.

## Pour toi
À ignorer : risque juridique et de compte, sans valeur pour un profil data.

