---
schema: 1
depot: android/snippets
source_readme_sha: 85079016d88349a3
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# android/snippets

> **Extraits de code** de la documentation Android officielle, pour développeurs d'applications.

## Le problème
Des extraits figés en HTML manquent de contexte et peuvent cesser de compiler.
Le lecteur ne voit pas comment les intégrer.

## Ce que ça fait vraiment
Des modules Gradle par thème rassemblent les extraits de developer.android.com, vérifiés en intégration continue.
Un lanceur WebAssembly et un générateur de captures produisent les aperçus Compose.
La migration depuis le HTML reste en cours.

## Comment c'est branché
```mermaid
flowchart TD
  G["settings.gradle.kts"] --> C["compose/snippets"]
  G --> V["views/src"]
  G --> R["room/src"]
  W["preview/wasm"] --> C
  GEN["preview/generator"] --> C
  K["kmp/shared"] --> C
```

## Essayer
Aucune commande dans le README : la compilation locale est décrite dans `preview/README.md`.

## Coût et pièges
Gratuit. Il faut l'environnement de développement Android pour exécuter les extraits.

## Ce que ce n'est pas
Pas une application complète ni un modèle de projet.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf si tu développes pour Android, car il ne traite ni data ni MLOps.

