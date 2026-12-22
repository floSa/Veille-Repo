---
schema: 1
depot: felangel/bloc
source_readme_sha: dba85ba93c100b79
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# felangel/bloc

> **Gestion d'état** selon le patron BLoC, pour applications Dart et Flutter.

## Le problème
Mêler logique métier et interface rend le code difficile à tester et à réutiliser.

## Ce que ça fait vraiment
`bloc` sépare présentation et logique ; `flutter_bloc` et `angular_bloc` l'intègrent à l'interface.
Des paquets ajoutent persistance (`hydrated_bloc`), rejeu (`replay_bloc`) et concurrence des événements.
Test, lint et outils en ligne de commande complètent l'ensemble.
De nombreux exemples et des extensions IntelliJ et VSCode sont fournis.

## Comment c'est branché
```mermaid
flowchart TD
  B["bloc"] --> FB["flutter_bloc"]
  B --> BC["bloc_concurrency"]
  BT["bloc_test"] --> B
  FB --> HB["hydrated_bloc"]
  FB --> RB["replay_bloc"]
  BL["bloc_lint"] --> B
```

## Essayer
Aucune commande documentée dans le README : les paquets sont sur pub.dev.

## Coût et pièges
Gratuit. Il faut Dart ou Flutter.
Certains articles et livres cités visent d'anciennes versions.

## Ce que ce n'est pas
Pas un framework d'interface ni un backend.
Sans intérêt hors de l'écosystème Dart, hormis le portage JavaScript cité.

## Alternatives
Aucune alternative concurrente nommée dans le README.

## Pour toi
À ignorer, car le développement mobile Flutter ne fait pas partie d'un travail data, IA ou MLOps.

