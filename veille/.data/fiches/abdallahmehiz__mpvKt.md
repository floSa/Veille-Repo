---
schema: 1
depot: abdallahmehiz/mpvKt
source_readme_sha: 27027f47faff47af
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [matière insuffisante]
verdict: ignorer
---

# abdallahmehiz/mpvKt

> **Lecteur vidéo Android** basé sur mpv-android, avec une interface retravaillée.

## Le problème
L'interface de mpv-android est jugée rudimentaire.

## Ce que ça fait vraiment
Interface de lecteur revue, historique, minuterie de veille, préréglages de vitesse et image dans l'image.

## Comment c'est branché
```mermaid
flowchart TD
  ROOT["build.gradle.kts"] --> ABG["app/build.gradle.kts"]
  V["libs.versions.toml"] --> ABG
  ABG --> SRC["app/src"]
  DET["detekt.yml"] --> SRC
  SRC --> FL["fastlane/metadata"]
```

## Essayer
Aucune commande documentée : télécharger l'application depuis les releases GitHub.

## Coût et pièges
Gratuit. README très court.

## Ce que ce n'est pas
Ce n'est pas un service de streaming.

## Alternatives
mpv-android : la base d'origine, avec son interface standard.

## Pour toi
À ignorer, car c'est un lecteur mobile sans rapport avec ton métier.

