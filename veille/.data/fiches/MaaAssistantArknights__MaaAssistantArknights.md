---
schema: 1
depot: MaaAssistantArknights/MaaAssistantArknights
source_readme_sha: 7b3595423f7d1163
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# MaaAssistantArknights/MaaAssistantArknights

> **Assistant d'automatisation** du jeu Arknights par reconnaissance d'image, pour joueurs.

## Le problème
Les tâches quotidiennes du jeu (combats, base, recrutement) sont répétitives et longues.

## Ce que ça fait vraiment
Il lit l'écran et pilote l'appareil pour enchaîner combats, rotation de base, recrutement, mode roguelike et scripts de combat JSON.
Il expose une interface graphique, une CLI et une API C avec des liaisons (Python, Java, Rust, Go et autres).
La reconnaissance s'appuie sur OpenCV, PaddleOCR et ONNX Runtime.

## Comment c'est branché
```mermaid
flowchart TD
  G["GUI et CLI"] --> A["AsstCaller.cpp"]
  A --> S["Assistant.cpp"]
  S --> R["ResourceLoader.cpp"]
  S --> T["InterfaceTask.cpp"]
  T --> F["tâches combat et base"]
  F --> C["Controller.cpp"]
  F --> Rp["ReportDataTask.cpp"]
```

## Essayer
Aucune commande documentée dans le README : télécharger depuis le site officiel ou les Releases, puis suivre le guide de prise en main.

## Coût et pièges
Gratuit, AGPL-3.0 avec un accord utilisateur en plus. Le logo n'est pas libre.
DirectML.dll est fourni pour le GPU sous Windows et n'est pas couvert par l'AGPL.

## Ce que ce n'est pas
Pas un framework d'automatisation générique : MaaFramework est le projet distinct.
Les serveurs étrangers sont peu testés. L'usage de bots peut heurter les règles du jeu, point non traité ici.

## Alternatives
- MaaFramework : le nouveau cadre générique du même projet.

## Pour toi
À ignorer : bot de jeu ; seule la chaîne OCR et vision embarquée en C++ peut inspirer.

