---
schema: 1
depot: firebase/quickstart-ios
source_readme_sha: 13d721cfdec6c284
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# firebase/quickstart-ios

> **Exemples d'applications iOS** montrant les API Firebase en Swift et Objective-C.

## Le problème
La documentation seule ne montre pas un projet complet qui compile avec chaque service.

## Ce que ça fait vraiment
Chaque dossier produit est un projet Xcode autonome.
Couvre authentification, Firestore, stockage, messagerie, Crashlytics, Firebase AI, Data Connect et autres.
Chaque exemple lit son propre `GoogleService-Info.plist`.
Des scripts installent les prérequis et contrôlent le style.

## Comment c'est branché
Schéma simplifié d'après le diagramme du code.
```mermaid
flowchart TD
  gs["GoogleService-Info.plist"] --> ai["FirebaseAIExample"]
  gs --> fs["FirestoreSwiftUIExample"]
  gs --> au["AuthenticationExample"]
  sc["scripts/install_prereqs"] --> tu["TestUtils"]
  sh["scripts/style.sh"] --> st["storage/Shared"]
```

## Essayer
```bash
brew install mint
mint bootstrap
./scripts/style.sh
```

## Coût et pièges
macOS avec Xcode, et un projet Firebase à créer avec le bon bundleID par exemple.
La facturation suit les tarifs Firebase, non détaillés ici.

## Ce que ce n'est pas
Pas le SDK Firebase lui-même.
Pas une base d'application prête pour la production.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, sauf si tu dois intégrer Firebase AI dans une app iOS : l'exemple correspondant sert alors de point de départ.

