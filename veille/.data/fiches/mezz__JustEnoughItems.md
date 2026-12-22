---
schema: 1
depot: mezz/JustEnoughItems
source_readme_sha: 1d4dfd1e15e1f9ca
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# mezz/JustEnoughItems

> Mod Minecraft qui affiche objets et recettes, avec une API pour les moddeurs.

## Le problème
Avec de nombreux mods, retrouver comment fabriquer un objet devient impraticable.

## Ce que ça fait vraiment
Il montre la liste des objets et leurs recettes et expose une API que d'autres mods utilisent. La logique commune est partagée entre les adaptations NeoForge, Fabric et Forge, sur plusieurs versions du jeu.

## Comment c'est branché
```mermaid
flowchart TD
  LIB["Library/src"] --> COM["Common/src"]
  GUI["Gui/src"] --> COM
  COM --> NEO["NeoForge/src"]
  COM --> FAB["Fabric/src"]
  NEO --> JEN["Jenkinsfile"]
  FAB --> JEN
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, MIT. Il faut Minecraft et le chargeur de mods de la même version.

## Ce que ce n'est pas
Ce n'est pas un coremod ni un mod de contenu : objets et recettes uniquement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : mod de jeu, sans rapport avec le travail data ou MLOps.

