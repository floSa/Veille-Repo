---
schema: 1
depot: bazelbuild/bazel
source_readme_sha: bbfd66fce8bd6de6
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# bazelbuild/bazel

> **Système de build et de test** multilangage, pour équipes à gros dépôts de code.

## Le problème
Reconstruire tout un grand dépôt à chaque changement ralentit l'intégration continue.

## Ce que ça fait vraiment
Analyse les dépendances des cibles demandées et ne reconstruit que le nécessaire.
Cache local et distribué, exécution parallèle.
Gère Java, C++, Go, Android, iOS et s'étend avec des règles en Starlark.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> L["main.cc"]
  L --> B["blaze.cc"]
  B --> A["Analyse des dépendances"]
  S["Starlark Eval.java"] --> A
  A --> C["Caches"]
  A --> E["Exécution parallèle"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie aux guides d'installation et tutoriels.

## Coût et pièges
Gratuit, mais courbe d'apprentissage et fichiers de build à écrire.
Un cache distribué est une infrastructure à héberger.

## Ce que ce n'est pas
Pas un gestionnaire de paquets ni un ordonnanceur de pipelines data.
Disproportionné pour un petit dépôt.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : intéressant pour un monorepo ML multilangage, trop lourd sinon.

