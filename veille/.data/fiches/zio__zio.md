---
schema: 1
depot: zio/zio
source_readme_sha: 0d60ad173deef035
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# zio/zio

> **Bibliothèque Scala** de programmation asynchrone et concurrente par fibres, pour développeurs JVM.

## Le problème
Écrire du code concurrent sans fuites de ressources, interblocages ni erreurs perdues est difficile avec les primitives classiques.

## Ce que ça fait vraiment
Fournit des effets typés exécutés par des fibres non bloquantes, sans dépendance externe.
Gère les ressources, les erreurs et l'injection de services via `ZLayer`.
Offre flux (`ZStream`), mémoire transactionnelle (STM) et primitives (`Queue`, `Ref`, `Semaphore`).
Permet des tests déterministes avec des services de test.

## Comment c'est branché
```mermaid
flowchart TD
  USER["User Code"] --> ZIO["ZIO.scala"]
  SVC["Service Definitions"] --> ZL["ZLayer.scala"]
  ZIO --> RT["Runtime.scala"]
  RT --> FIB["Fiber.scala"]
  FIB --> SC["Scope.scala"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Il faut connaître Scala et la JVM, et le modèle fonctionnel demande un temps d'apprentissage.

## Ce que ce n'est pas
Pas un framework web ni un moteur de traitement distribué.
La liste d'entreprises du README n'est pas une mesure de qualité.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : pertinent seulement si ta stack est en Scala ; un profil data Python n'en tire rien.

