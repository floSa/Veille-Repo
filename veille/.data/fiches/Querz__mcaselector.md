---
schema: 1
depot: Querz/mcaselector
source_readme_sha: 2b577d08894650c4
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Querz/mcaselector

> **Outil de bureau** pour exporter ou supprimer des chunks d'un monde Minecraft Java.

## Le problème
Un monde Minecraft accumule des zones inutiles ou à régénérer, impossibles à retirer proprement à la main.

## Ce que ça fait vraiment
Sélectionne des chunks et régions d'une sauvegarde pour les exporter ou les supprimer. Gradle compile l'application Java et des installateurs sont produits pour Windows, Linux et macOS.

## Comment c'est branché
```mermaid
flowchart TD
  GP["gradle.properties"] --> BG["build.gradle"]
  BG --> SM["src/main"]
  SM --> W["installer/windows"]
  SM --> L["installer/linux"]
  SM --> M["installer/macos"]
```

## Essayer
Aucune commande documentée dans le README : téléchargement d'un installateur ou du jar.

## Coût et pièges
Gratuit. L'outil modifie et supprime des données : sauvegarder le monde avant. Télécharger uniquement depuis le dépôt officiel.

## Ce que ce n'est pas
Ni un mod, ni un outil pour l'édition Bedrock. Ce n'est pas un éditeur de blocs.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : outil de jeu, sans application data ou IA.

