---
schema: 1
depot: uxlfoundation/oneTBB
source_readme_sha: 5ac5321642dd22a0
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# uxlfoundation/oneTBB

> Bibliothèque C++ de parallélisme par gabarits, sans gérer les threads à la main.

## Le problème
Écrire du code multicœur avec des threads bruts est lourd, peu portable et difficile à composer.

## Ce que ça fait vraiment
Permet de décrire un parallélisme logique plutôt que des threads, avec des fonctions, interfaces et classes génériques pour la programmation parallèle de données. Elle reste compatible avec d'autres bibliothèques de threads. Le projet est gouverné par la UXL Foundation et implémente la spécification oneAPI.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A["Code C++ de l'application"] --> B["Gabarits oneTBB"]
  B --> C["Ordonnanceur de tâches"]
  C --> D["Threads du système"]
  D --> E["Cœurs du processeur"]
```

## Essayer
```bash
# Aucune commande dans le README : voir « Installation from Sources »
# et le README du système de build CMake.
```

## Coût et pièges
Gratuit. Il faut un compilateur C++ et CMake (ou Bazel, support basique). Le README renvoie la procédure d'installation à une documentation externe.

## Ce que ce n'est pas
Pas une bibliothèque de calcul distribué ni GPU : elle cible le multicœur d'une seule machine. Ce n'est pas la bibliothèque TBB historique : elle a été renommée oneTBB, avec un guide de migration.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : souvent une dépendance indirecte de bibliothèques de calcul ; utile à connaître, rarement à utiliser directement.

