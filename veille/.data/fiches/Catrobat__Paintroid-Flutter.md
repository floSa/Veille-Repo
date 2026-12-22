---
schema: 1
depot: Catrobat/Paintroid-Flutter
source_readme_sha: de97efe32a507283
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# Catrobat/Paintroid-Flutter

> **Éditeur de dessin mobile** Pocket Paint réécrit en Flutter, lié à Catroid.

## Le problème
Dessiner et rendre transparentes des parties d'image sur téléphone, avec un code commun aux plateformes.

## Ce que ça fait vraiment
Application Flutter : écrans dans `lib/ui`, logique et outils dans `lib/core`, sélecteur de couleur en paquet séparé. Trois niveaux de tests (unitaires, widgets, intégration), avec ou sans appareil.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> APP["lib/app.dart"]
  APP --> UI["lib/ui"]
  UI --> CORE["lib/core"]
  UI --> CP["packages/colorpicker"]
  UNIT["test/unit"] --> CORE
  INT["test/integration"] --> APP
```

## Essayer
```bash
make get
make run
make test
```

## Coût et pièges
Flutter à la version fixée dans le workflow CI (fvm recommandé). Les bugs se signalent sur Jira.

## Ce que ce n'est pas
Ce n'est pas forcément la version publiée sur les magasins : le README renvoie à Pocket Paint sans préciser laquelle.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : application de dessin, sans usage data ou IA.

