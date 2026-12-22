---
schema: 1
depot: Lumon-Industries/Macrodata-Refinement
source_readme_sha: 0a1328a6a0ebcf37
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# Lumon-Industries/Macrodata-Refinement

> **Jeu web** qui reproduit le tri de nombres de la série Severance.

## Le problème
Aucun besoin pratique : c'est un hommage ludique à une fiction.

## Ce que ça fait vraiment
Affiche une grille de nombres ; on repère des groupes et on les range dans cinq bacs jusqu'à raffiner le fichier.
Rendu avec shaders CRT, installable hors ligne.

## Comment c'est branché
```mermaid
flowchart TD
  IX["index.html"] --> SK["sketch.js"]
  SK --> MD["macrodata.js"]
  MD --> DA["data.js"]
  SK --> CF["crt.frag.glsl"]
  IX --> MF["manifest.json"]
  MF --> SW["service-worker.js"]
```

## Essayer
Aucune commande documentée ; le README renvoie au site lumon-industries.com.

## Coût et pièges
Gratuit. Dernier push début 2025, sans licence.

## Ce que ce n'est pas
Pas un outil de traitement de données malgré son nom.

## Alternatives
- Aucune citée dans le README.

## Pour toi
Ignorer : divertissement ; au mieux un exemple de shader CRT en p5.

