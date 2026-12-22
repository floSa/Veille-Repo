---
schema: 1
depot: CircuitVerse/mobile-app
source_readme_sha: dcf4383bb4ac622f
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# CircuitVerse/mobile-app

> **Application mobile Flutter** de CircuitVerse pour gérer circuits logiques, groupes et devoirs.

## Le problème
Enseignants et élèves veulent accéder à la plateforme CircuitVerse depuis un téléphone.

## Ce que ça fait vraiment
Groupes et devoirs avec notation, fork et gestion de projets de circuits, profil.
Architecture MVVM : vues, viewmodels, services API et stockage local, injection par `locator`.
Une fonctionnalité de livre interactif est autonome.

## Comment c'est branché
```mermaid
flowchart TD
M["lib/main.dart"] --> D["lib/locator.dart"]
M --> R["utils/router.dart"]
R --> V["ui/views"]
V --> VM["viewmodels"]
VM --> API["services/API"]
VM --> LS["local_storage_service.dart"]
API --> MO["lib/models"]
```

## Essayer
```bash
git clone https://github.com/CircuitVerse/mobile-app.git
flutter pub get
flutter pub run build_runner build --delete-conflicting-outputs
flutter run
```

## Coût et pièges
Flutter 3.32.2 et Dart 3.8.1 ; identifiants OAuth à demander sur Slack, non obligatoires pour démarrer.
En web local, contourner CORS impose `--disable-web-security`, à ne jamais utiliser hors développement.

## Ce que ce n'est pas
Pas le simulateur web ni le backend, seulement un client de l'API.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est un client éducatif pour circuits logiques sans lien avec ton métier.

