---
schema: 1
depot: Footagesus/WindUI
source_readme_sha: a7e53fb1e26f43f9
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [matière insuffisante]
verdict: ignorer
---

# Footagesus/WindUI

> **Bibliothèque d'interface en Luau pour scripts Roblox.**

## Le problème
Construire des menus, boutons et sélecteurs dans un script Roblox est répétitif.

## Ce que ça fait vraiment
Fournit composants et éléments (boutons, sélecteur de couleur, notifications, système de clé) avec des icônes. Elle se charge à distance avec `loadstring`. L'auteur la dit en bêta.

## Comment c'est branché
```mermaid
flowchart TD
  ML["main.lua"] --> IN["src/Init.lua"]
  EX["main_example.lua"] --> IN
  IN --> CP["components"]
  IN --> EL["elements"]
  CP --> MD["modules/Creator.lua"]
  EL --> MD
  MD --> UT["utils"]
```

## Essayer
```bash
# ligne Luau à exécuter dans Roblox, pas dans un shell
loadstring(game:HttpGet('https://raw.githubusercontent.com/Footagesus/WindUI/refs/heads/main/main_example.lua'))()
```

## Coût et pièges
Charger du code distant sans version figée exécute ce que la branche principale contient à cet instant.

## Ce que ce n'est pas
Ce n'est pas un framework d'interface web malgré son nom. Bugs et instabilités annoncés ; une réécriture est envisagée.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : interface pour scripts de jeu, aucun usage data ou IA.

