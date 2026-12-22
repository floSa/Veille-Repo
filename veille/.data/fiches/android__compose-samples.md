---
schema: 1
depot: android/compose-samples
source_readme_sha: 59d4bd16ed812014
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# android/compose-samples

> **Collection de projets** Android Studio illustrant Jetpack Compose, pour développeurs Android.

## Le problème
La documentation d'une API d'interface ne montre pas comment structurer une application entière.

## Ce que ça fait vraiment
Il fournit des applications distinctes : blog (Jetnews), chat (Jetchat), commande (Jetsnack), podcast (Jetcaster), e-mail (Reply), suivi du sommeil.
Elles couvrent thèmes, animations, mises en page personnalisées, grands écrans, TV et montre.
Certaines anciennes démos ont été retirées.

## Comment c'est branché
Vue limitée à l'exemple Jetnews.
```mermaid
flowchart TD
  M["MainActivity"] --> N["JetnewsNavGraph"]
  N --> H["HomeRoute"]
  H --> V["HomeViewModel"]
  V --> A["AppContainerImpl"]
  A --> R["PostsRepository"]
  R --> F["FakePostsRepository"]
  G["widget Glance"] --> A
```

## Essayer
```bash
./scripts/format.sh
./gradlew spotlessCheck
```
Pour lancer les applications, importer le projet dans Android Studio.

## Coût et pièges
Android Studio requis. Chaque exemple se construit séparément.
Les données de démonstration sont factices.

## Ce que ce n'est pas
Pas une bibliothèque à importer ni un modèle d'application prêt à publier.
Les exemples supprimés ne se trouvent plus que dans l'historique.

## Alternatives
- Now in Android : application complète suivant les recommandations d'architecture.

## Pour toi
À ignorer : apprentissage de l'interface Android, sans intérêt pour un profil data ou MLOps.

