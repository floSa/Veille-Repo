---
schema: 1
depot: macmade/Hot
source_readme_sha: e997445ac9f9e8ac
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# macmade/Hot

> **Application de barre de menus macOS** montrant le bridage du CPU lié à la chaleur.

## Le problème
Un Mac qui chauffe ralentit sans le dire.
On ne sait pas si la lenteur vient du code ou du bridage thermique.

## Ce que ça fait vraiment
Sur Intel : température, limite de vitesse CPU, limite de l'ordonnanceur et nombre de CPU disponibles.
Sur Apple Silicon : température et pression thermique du système, avec graphe des capteurs.
Le texte vire à l'orange sous 60 % de vitesse ou dès que la pression n'est pas nominale.

## Comment c'est branché
```mermaid
flowchart TD
  ad["ApplicationDelegate.swift"] --> th["ThermalLog.swift"]
  th --> tts["TemperatureToString.swift"]
  th --> pts["PressureToString.swift"]
  ad --> gw["GraphWindowController.swift"]
  gw --> gv["GraphView.swift"]
  ad --> pw["PreferencesWindowController.swift"]
```

## Essayer
```bash
# Aucune commande documentée dans le README.
```

## Coût et pièges
Gratuit (MIT), macOS uniquement.
Les informations diffèrent selon Intel ou Apple Silicon ; dernier push en juillet 2024.

## Ce que ce n'est pas
Pas un outil de refroidissement ni de contrôle des ventilateurs.
La limite de vitesse CPU n'est pas disponible sur Apple Silicon.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer sauf si tu entraînes des modèles en local sur Mac : là, il indique si la chaleur fausse tes mesures de temps.

