---
schema: 1
depot: jameskokoska/Cashew
source_readme_sha: e94ba8ae671c694e
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [compte à créer]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# jameskokoska/Cashew

> **Application de budget** Flutter multiplateforme pour particuliers suivant dépenses et objectifs.

## Le problème
Suivre budgets, abonnements et dettes dans un tableur demande une discipline fastidieuse.

## Ce que ça fait vraiment
Budgets par période, limites par catégorie, objectifs, multi-devises, import CSV et Google Sheets, verrou biométrique, synchronisation et sauvegarde via Google Drive. Base locale Drift et Firebase.

## Comment c'est branché
```mermaid
flowchart TD
  P["lib/pages"] --> F["functions.dart"]
  W["lib/widgets"] --> F
  F --> DB["lib/database Drift"]
  DB --> S["drift_schemas"]
  F --> FB["firebase_options.dart"]
  W --> BP["budget/packages"]
```

## Essayer
```bash
flutter build appbundle --release
```
L'application est aussi disponible sur les magasins et en PWA.

## Coût et pièges
La connexion Google sert à l'accès et à la sauvegarde. L'application génère des revenus, détail des offres non documenté.

## Ce que ce n'est pas
Pas un projet ouvert aux contributions : les pull requests sont refusées. Pas de synchronisation bancaire annoncée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : outil de finance personnelle ; le code peut tout au plus servir d'exemple Flutter avec base locale.

