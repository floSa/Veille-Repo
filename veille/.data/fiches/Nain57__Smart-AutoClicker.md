---
schema: 1
depot: Nain57/Smart-AutoClicker
source_readme_sha: 52cfc99ef26a77e1
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Nain57/Smart-AutoClicker

> **Auto-clic Android déclenché par détection d'image**, pour automatiser des gestes répétitifs sur téléphone.

## Le problème
Répéter les mêmes touches sur une application sans API prend du temps ; un clic à position fixe ne suit pas l'écran.

## Ce que ça fait vraiment
Clics et balayages déclenchés par image détectée, minuteries, compteurs ou diffusions Android.
Un mode simple sert d'auto-clic classique ; des tutoriels interactifs l'enseignent.

## Comment c'est branché
```mermaid
flowchart TD
  APP["smartautoclicker"] --> FSC["feature/smart-config"]
  APP --> FDC["feature/dumb-config"]
  FSC --> CSM["core/smart"]
  FDC --> CDU["core/dumb"]
  CSM --> CCO["core/common"]
  CDU --> CCO
  OCR["scripts/ocr-models"] --> CSM
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, GPL-3.0. Certaines applications peuvent bloquer l'outil ; l'auteur propose une version obfusquée. L'automatisation peut violer les conditions d'un service.

## Ce que ce n'est pas
Pas un cadre de test d'applications ni un agent IA. La détection repose sur des images de référence à configurer.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour ton métier : utile pour un usage personnel, mais non pilotable comme une brique de test ou de pipeline d'après le README.

