---
schema: 1
depot: babalae/bettergi-pocket
source_readme_sha: 7845b75ef198eeb8
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# babalae/bettergi-pocket

> **Application Android qui automatise dialogues et trajets de Genshin Impact par vision d'écran.**

## Le problème
Les dialogues et la collecte de ressources du jeu sont répétitifs.

## Ce que ça fait vraiment
Bulle flottante qui capture l'écran, reconnaît des motifs et simule des clics par accessibilité.
Le suivi de carte est calibré sur une seule tablette.
Deux APK : complet ou dialogues seuls.

## Comment c'est branché
```mermaid
flowchart TD
  R["build.gradle.kts"] --> A["app/build.gradle.kts"]
  C["libs.versions.toml"] --> A
  A --> S["app/src"]
  L["app/libs - Baidu Mtj"] --> S
  G["tools/bgi-golden"] --> S
  T["tools scripts"] --> V["version.properties"]
```

## Essayer
Aucune commande documentée : installer l'APK depuis les Releases.

## Coût et pièges
Gratuit, sans licence déclarée ; accessibilité et capture d'écran donnent un accès étendu.
Automatiser un jeu en ligne risque de violer ses conditions et d'entraîner un bannissement.

## Ce que ce n'est pas
Pas fiable sur toutes les résolutions : vol et escalade restent à valider.
Interface et documentation en chinois.

## Alternatives
- BetterGI : la version d'origine dont c'est le portage Android.

## Pour toi
Ignorer : bot de jeu, avec risque de compte et sans apport professionnel.

