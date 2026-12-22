---
schema: 1
depot: devMEremenko/XcodeBenchmark
source_readme_sha: 36d76919635d96af
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# devMEremenko/XcodeBenchmark

> **Mesure du temps de compilation Xcode sur Mac**, pour choisir sa machine de développement.

## Le problème
Les fiches techniques disent mal quel Mac compile le plus vite au meilleur prix.

## Ce que ça fait vraiment
Compile un grand projet Swift avec ses dépendances et chronomètre.
Le README publie les temps soumis par des contributeurs, classés par version d'Xcode.
Des scripts relèvent les caractéristiques de la machine.

## Comment c'est branché
```mermaid
flowchart TD
  BS["benchmark.sh"] --> SI["system-info.sh"]
  BS --> XW["XcodeBenchmark.xcworkspace"]
  XW --> XP["XcodeBenchmark.xcodeproj"]
  XP --> SRC["Source/"]
  PF["Podfile"] --> PD["Pods/"]
  XW --> PD
```

## Essayer
Aucune commande lisible : la section d'installation est coupée dans l'extrait ; le script s'appelle `benchmark.sh`.

## Coût et pièges
Mac et Xcode requis. Les résultats de versions d'Xcode différentes ne se comparent pas.

## Ce que ce n'est pas
Pas un banc d'essai pour l'apprentissage automatique ni le GPU : seulement la compilation.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour l'IA : utile seulement si tu choisis un Mac pour développer en Swift.

