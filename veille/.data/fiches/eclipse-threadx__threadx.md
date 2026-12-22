---
schema: 1
depot: eclipse-threadx/threadx
source_readme_sha: bb6fe763526ef7fe
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# eclipse-threadx/threadx

> Système d'exploitation temps réel pour applications fortement embarquées, porté sur de nombreux processeurs.

## Le problème
Sur microcontrôleur, ordonnancer des tâches et des interruptions à la main devient ingérable.
Il faut un noyau temps réel portable.

## Ce que ça fait vraiment
Fournit ordonnancement, passage de messages, gestion des interruptions et seuil de préemption.
Le noyau générique est dans `common`, la variante multicœur dans `common_smp`, les adaptations dans `ports`.
Offre des couches de compatibilité avec d'autres API de RTOS (FreeRTOS, POSIX, OSEK).
Permet de charger dynamiquement des modules compilés à part.

## Comment c'est branché
```mermaid
flowchart TD
  C["common"] --> P["ports"]
  CS["common_smp"] --> PS["ports_smp"]
  CM["common_modules"] --> PM["ports_module"]
  CMK["cmake"] --> C
  U["utility"] --> C
  S["demo_threadx.c"] --> C
```

## Essayer
```bash
git clone https://github.com/eclipse-threadx/threadx.git
cmake -Bbuild -GNinja -DCMAKE_TOOLCHAIN_FILE=cmake/cortex_m4.cmake .
cmake --build ./build
```

## Coût et pièges
Gratuit. Il faut CMake, la chaîne Arm GNU et Ninja, ou l'environnement d'un fabricant de puces.
La branche `master` contient du code non publié : préférer les versions étiquetées.

## Ce que ce n'est pas
Pas un Linux embarqué ni une pile réseau complète : les autres composants vivent dans des dépôts séparés.
La sécurité du produit final reste à la charge du fabricant.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer sauf projet d'inférence sur microcontrôleur : c'est de l'infrastructure embarquée bas niveau.

