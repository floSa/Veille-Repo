---
schema: 1
depot: id577/FS25_AdvancedDamageSystem
source_readme_sha: 3f2ee51a09cc5027
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# id577/FS25_AdvancedDamageSystem

> **Mod Farming Simulator 25 qui simule usure, pannes et entretien des véhicules.**

## Le problème
Le système de dégâts d'origine du jeu se résout par une réparation en un clic, sans planification ni conséquences.

## Ce que ça fait vraiment
Découpe chaque véhicule en systèmes (moteur, transmission, hydraulique, refroidissement, etc.) avec une condition et un stress. Les pannes apparaissent selon l'usage : surcharge, moteur froid, patinage. L'entretien prend du temps ; batterie, alternateur et température sont simulés. Des commandes console servent au débogage.

## Comment c'est branché
Les extraits de code n'étaient pas disponibles, les liens restent prudents.
```mermaid
flowchart TD
  PLAYER["Joueur"] --> VEH["Véhicule"]
  VEH --> SPEC["ADS_Specialization.lua"]
  SPEC --> BRK["ADS_Breakdowns.lua"]
  VEH --> THERM["ADS_Thermal.lua"]
  PLAYER --> WORK["ADS_WorkshopDialog.lua"]
  WORK --> MAIN["ADS_Main.lua"]
```

## Essayer
Aucune commande d'installation documentée. En jeu, la console propose par exemple :
```bash
ads_debug
ads_listBreakdowns
```

## Coût et pièges
Il faut posséder Farming Simulator 25. Mod en cours de développement : sauvegarder sa partie avant de l'utiliser.

## Ce que ce n'est pas
Ce n'est pas un outil hors du jeu ni une simulation mécanique validée. Des mécaniques changent encore.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est un mod de jeu : ses règles de panne ne sont pas des données de maintenance prédictive réelles.

