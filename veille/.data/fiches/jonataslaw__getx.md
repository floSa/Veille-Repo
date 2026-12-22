---
schema: 1
depot: jonataslaw/getx
source_readme_sha: 1c26cdce8fd7d0a2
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

# jonataslaw/getx

> **Boîte à outils Flutter** : état, navigation et injection de dépendances avec peu de code.

## Le problème
Gérer l'état et les routes en Flutter demande beaucoup de code répétitif et dépend du contexte des widgets.

## Ce que ça fait vraiment
Rend une variable observable avec `.obs` et rafraîchit l'interface avec `Obx`.
Navigue et affiche des dialogues sans contexte.
Fournit un conteneur de dépendances, la traduction, les thèmes et un client HTTP et WebSocket.
Chaque module n'est compilé que s'il est utilisé.

## Comment c'est branché
```mermaid
flowchart TD
  ui["GetMaterialApp"] --> core["get_core"]
  core --> sm["get_state_manager"]
  core --> di["get_instance"]
  core --> nav["get_navigation"]
  core --> http["get_connect"]
  sm --> rx["get_rx"]
```

## Essayer
Aucune commande : ajouter `get` à `pubspec.yaml` puis importer `package:get/get.dart`.

## Coût et pièges
Gratuit, MIT. Plus de 1 100 issues ouvertes.
Adopter routes, état et injection ensemble lie fortement l'application à la bibliothèque.

## Ce que ce n'est pas
Pas le mécanisme officiel de Flutter.
Les affirmations de performance du README ne sont pas vérifiables ici.

## Alternatives
Le README évoque BLoC et Provider sans lien de dépôt.

## Pour toi
À ignorer : développement mobile Flutter, sans rapport avec un travail data ou IA.

