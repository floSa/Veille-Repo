---
schema: 1
depot: Sam42a/DUNE
source_readme_sha: 56c25cb655388bee
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, archivé, mainteneur unique]
verdict: ignorer
---

# Sam42a/DUNE

> **Fork** du client Jellyfin Android TV à l'interface retravaillée, pour téléviseurs.

## Le problème
Des utilisateurs veulent un accueil et une personnalisation différents du client officiel.

## Ce que ça fait vraiment
Accueil redessiné, thèmes dont OLED, rangées personnalisables, réglages de sous-titres.
Recherche vocale et mises à jour intégrées.
La lecture passe par media3 et le serveur Jellyfin.

## Comment c'est branché
```mermaid
flowchart TD
  UI["app/src"] --> CORE["playback/core"]
  CORE --> M3["playback/media3"]
  CORE --> JF["playback/jellyfin"]
  UI --> PREF["preference"]
  GR["app/build.gradle.kts"] --> CAT["libs.versions.toml"]
```

## Essayer
```bash
git clone https://github.com/Sam42a/DUNE.git
cd DUNE-main
./gradlew assembleStandardRelease
```

## Coût et pièges
Gratuit, serveur Jellyfin requis, OpenJDK 21 et SDK 35 pour compiler. Dépôt archivé : plus de correctifs.

## Ce que ce n'est pas
Pas un produit officiel Jellyfin.
Pas un serveur multimédia.

## Alternatives
- jellyfin/jellyfin-androidtv : le client officiel, maintenu.

## Pour toi
À ignorer : dépôt archivé et sans rapport avec la data ; le client officiel est préférable.

