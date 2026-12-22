---
schema: 1
depot: JeoJay127/RapidEFI-Tool
source_readme_sha: 1e65663fcac938bc
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# JeoJay127/RapidEFI-Tool

> **Générateur graphique** de configurations OpenCore pour installer macOS sur un PC standard.

## Le problème
Configurer `config.plist` et les SSDT à la main est long et propice aux erreurs.

## Ce que ça fait vraiment
Il lit le matériel, propose pilotes, paramètres de démarrage et SSDT, puis exporte un dossier EFI.
Un EFI déjà généré peut être retouché via `configModel`.
Fonctionne hors ligne ; l'interface Flutter est en chinois.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.dart"] --> A["application/app.dart"]
  A --> P["pages"]
  P --> U["utils"]
  P --> W["widgets"]
  T["test"] --> U
```

## Essayer
Aucune commande documentée : télécharger la version de son système, lancer la configuration automatique et tester sur une clé USB de secours.

## Coût et pièges
Un mauvais EFI peut empêcher le démarrage : sauvegarder avant.
Installer macOS hors matériel Apple relève de la licence d'Apple.

## Ce que ce n'est pas
Ce n'est pas un bouton magique : le résultat est une base à déboguer.
Les processeurs Intel portables récents ont un iGPU non géré.

## Alternatives
Aucune nommée dans le README ; il s'appuie sur OpenCore et le guide Dortania.

## Pour toi
À ignorer : bricolage de système, sans apport pour un travail data ou IA.

