---
schema: 1
depot: nisrulz/flutter-examples
source_readme_sha: 83602626abddd834
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# nisrulz/flutter-examples

> **Une collection de petites applications Flutter**, une par fonctionnalité, pour apprendre par l'exemple.

## Le problème
La documentation d'un framework ne montre pas toujours une fonction isolée dans une application qui tourne.

## Ce que ça fait vraiment
Des dizaines d'applications autonomes, une par dossier.
Dans chacune, `lib/main.dart` installe l'application et `lib/example.dart` porte le code démontré.
Un `Makefile` racine prépare les dépendances de tous les exemples.

## Comment c'est branché
```mermaid
flowchart TD
  mk["Makefile"] --> ex["dossiers d'exemples"]
  ex --> main["lib/main.dart"]
  main --> code["lib/example.dart"]
  code --> android["android"]
  code --> ios["ios"]
  mk --> ad["using_platform_adaptive"]
```

## Essayer
```bash
git clone https://github.com/nisrulz/flutter-examples.git
cd flutter-examples
make packages
cd <example-folder>
flutter run
```

## Coût et pièges
Gratuit ; demande le SDK Flutter et un émulateur ou appareil pour les exemples mobiles.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque ni un gabarit d'application complet.

## Alternatives
Le README mentionne les Official Flutter Samples et Awesome Flutter comme lieux où le dépôt est cité.

## Pour toi
À ignorer sauf si tu dois prototyper une application mobile autour d'un modèle : c'est du matériel d'apprentissage Flutter.

