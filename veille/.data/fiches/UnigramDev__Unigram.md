---
schema: 1
depot: UnigramDev/Unigram
source_readme_sha: 551e48cd5718bbf7
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# UnigramDev/Unigram

> **Client Telegram pour Windows**, pour utilisateurs qui veulent une application native.

## Le problème
Disposer sous Windows d'un client Telegram intégré au système, avec appels et médias.

## Ce que ça fait vraiment
Interface XAML s'appuyant sur TDLib, rendu média et appels en C++, 28 langues intégrées, raccourcis clavier et versions bêta en `.msixbundle`.

## Comment c'est branché
```mermaid
flowchart TD
  views["Telegram/Views"] --> vm["ViewModels"]
  vm --> svc["Services"]
  svc --> td["Libraries/tdjson"]
  views --> nat["Telegram.Native"]
  svc --> calls["Telegram.Native.Calls"]
  views --> msix["Telegram.Msix"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, compte Telegram nécessaire. Windows 10 N demande le Media Feature Pack.

## Ce que ce n'est pas
Pas une bibliothèque pour bots ni pour automatiser Telegram. La collecte de données suit la politique de Telegram.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : messagerie de bureau, sans intérêt technique direct pour la data.

