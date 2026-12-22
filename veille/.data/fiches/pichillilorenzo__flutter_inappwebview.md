---
schema: 1
depot: pichillilorenzo/flutter_inappwebview
source_readme_sha: dc880c07a3e7ebdf
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# pichillilorenzo/flutter_inappwebview

> Plugin Flutter qui intègre des vues web riches sur mobile, bureau et web.

## Le problème
Afficher du contenu web dans une application Flutter avec un contrôle fin demande du code natif par plateforme.

## Ce que ça fait vraiment
Une API Dart unique s'appuie sur une interface commune et une implémentation par plateforme : WebView Android, WKWebView Apple, WebView2 Windows, DOM sur le web. Le dépôt contient aussi un exemple, des générateurs de code et un serveur de test.

## Comment c'est branché
```mermaid
flowchart TD
  E["example"] --> C["flutter_inappwebview"]
  C --> I["platform_interface"]
  I --> A["android"]
  I --> IOS["ios"]
  I --> W["windows"]
  G["generators"] -.-> C
```

## Essayer
Aucune commande shell : ajouter `flutter_inappwebview` dans `pubspec.yaml`.

## Coût et pièges
Flutter 3.32 minimum. Linux demande de compiler WPE WebKit, Windows le CLI NuGet.

## Ce que ce n'est pas
Ce n'est pas un navigateur complet. Le support varie selon la plateforme.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : brique d'application mobile, hors de la chaîne data et modèles.

