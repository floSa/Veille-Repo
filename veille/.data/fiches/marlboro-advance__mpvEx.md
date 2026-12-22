---
schema: 1
depot: marlboro-advance/mpvEx
source_readme_sha: 05f65ed065809b00
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# marlboro-advance/mpvEx

> **Lecteur vidéo Android** fondé sur libmpv, avec une interface simplifiée, pour les utilisateurs mobiles.

## Le problème
mpv-android est puissant mais son interface reste austère.

## Ce que ça fait vraiment
Dérivé de mpv-android avec une interface Material 3.
Lecture en arrière-plan, image dans l'image, sous-titres et pistes audio externes.
Partages SMB, FTP et WebDAV, listes de lecture et recherche.

## Comment c'est branché
```mermaid
flowchart TD
  G["settings.gradle.kts"] --> A["app/build.gradle.kts"]
  L["libs.versions.toml"] --> A
  A --> SRC["app/src"]
  SRC --> DB["app/schemas : Room"]
  F["fastlane/metadata"] --> SRC
  W["website"] --> D["docs/index.html"]
```

## Essayer
Aucune commande de build documentée. Installer depuis Google Play ou les Releases.

## Coût et pièges
Gratuit et sans publicité. Compiler demande JDK 17 et le SDK Android.

## Ce que ce n'est pas
Ce n'est pas une version finie : le projet se dit en développement avec des bogues attendus.
Android uniquement.

## Alternatives
- mpv-android : la base d'origine, cité en remerciements.
- mpvKt : autre projet cité en remerciements.

## Pour toi
À ignorer, car c'est un lecteur multimédia sans lien avec la data ou le MLOps.

