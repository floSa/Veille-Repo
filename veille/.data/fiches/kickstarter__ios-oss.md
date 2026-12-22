---
schema: 1
depot: kickstarter/ios-oss
source_readme_sha: 4e3b53b64d17b6a7
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# kickstarter/ios-oss

> **Code source de l'application iOS de Kickstarter, exemple d'architecture Swift réelle.**

## Le problème
Les tutoriels iOS montrent rarement l'organisation d'une grosse application en production.
Les bonnes pratiques de test restent théoriques.

## Ce que ça fait vraiment
Contient l'application, découpée en framework d'écrans, ViewModels et client d'API GraphQL.
Les ViewModels sont des transformations de signaux, testées.
Près de 600 captures de référence couvrent langues, appareils et cas limites.

## Comment c'est branché
```mermaid
flowchart TD
  APP["Kickstarter-iOS"] --> FW["Kickstarter-Framework"]
  FW --> LIB["Library"]
  FW --> KDS["KDS"]
  LIB --> API["KsApi"]
  API --> GQL["GraphAPI"]
  TEST["LibraryTests"] --> LIB
```

## Essayer
```bash
make test-all
```

## Coût et pièges
Xcode requis, donc un Mac ; le README cite Xcode 14.3 et Swift 5.8.
Mettre `KsApi.Secrets.isOSS` à `true` pour des données fictives.

## Ce que ce n'est pas
Pas un modèle réutilisable clé en main.
Aucune clé ni accès au service réel.

## Alternatives
Aucune citée dans le README ; l'équivalent Android est publié à part.

## Pour toi
À ignorer : développement mobile iOS, hors du champ data et MLOps.

