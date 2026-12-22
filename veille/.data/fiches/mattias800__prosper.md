---
schema: 1
depot: mattias800/prosper
source_readme_sha: b2300fc423cb73ea
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée]
verdict: surveiller
---

# mattias800/prosper

> **Couche de compatibilité PS5 vers PC, et expérience de développement mené par des agents IA.**

## Le problème
La préservation de jeux demande une rétro-ingénierie longue, avec peu de monde pour la faire.
L'auteur teste si des agents IA peuvent l'assurer.

## Ce que ça fait vraiment
Le code x86-64 s'exécute nativement : chargement des modules SELF, bibliothèques système réimplémentées et traduction GPU vers Vulkan.
Les agents suivent une charte, des tests numériques et d'images, des hypothèses réfutées consignées.
L'humain oriente et relit sans écrire de code.

## Comment c'est branché
```mermaid
flowchart TD
  SELF["src/self/"] --> LOAD["src/loader/"]
  LOAD --> HOST["src/host/"]
  LOAD --> HLE["src/hle/"]
  HLE --> GPU["src/gpu/"]
  FRONT["frontends/"] --> HLE
  TEST["tests/"] --> GPU
```

## Essayer
```bash
cmake -S prosper -B prosper/build-linux -G Ninja
cmake --build prosper/build-linux
ctest --test-dir prosper/build-linux --no-tests=error
```

## Coût et pièges
Il faut Vulkan 1.4, un compilateur C++20 et un dump déjà déchiffré obtenu légalement. Sans licence déclarée, la réutilisation n'est pas autorisée par défaut.

## Ce que ce n'est pas
Pas un produit : ni support ni promesse qu'un titre fonctionne hors du parcours documenté.
Il ne déchiffre rien et ne détient aucune clé.

## Alternatives
Aucune citée ; le README compare la démarche à Wine.

## Pour toi
À surveiller pour la méthode : `CLAUDE.md` et les règles de preuve sont un cas concret d'agents sur un projet long.

