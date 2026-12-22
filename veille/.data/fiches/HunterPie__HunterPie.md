---
schema: 1
depot: HunterPie/HunterPie
source_readme_sha: 92d3fa87d92689de
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# HunterPie/HunterPie

> **Surcouche à l'écran** pour les jeux Monster Hunter, avec widgets de suivi.

## Le problème
Le jeu n'affiche pas certaines informations de combat, comme les dégâts ou les états.

## Ce que ça fait vraiment
Lit la mémoire du jeu et affiche des widgets : monstres, dégâts, altérations, horloge.
Présence Discord, sauvegardes automatiques, export des quêtes.

## Comment c'est branché
```mermaid
flowchart TD
  APP["HunterPie App"] --> UI["HunterPie.UI"]
  APP --> INT["HunterPie.Integrations"]
  INT --> CORE["HunterPie.Core"]
  INT --> PL["HunterPie.Platforms"]
  PL --> NAT["HunterPie.Native"]
  UI --> CORE
```

## Essayer
Aucune commande documentée : extraire l'archive puis lancer `HunterPie.exe`.

## Coût et pièges
.NET Desktop Runtime 10. Éviter le Bureau comme dossier d'installation.

## Ce que ce n'est pas
Ce n'est pas un mod de contenu ni un outil pour d'autres jeux.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car c'est un outil de joueur sans usage data ou IA.

