---
schema: 1
depot: rrousselGit/riverpod
source_readme_sha: 6133bde3695e2546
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

# rrousselGit/riverpod

> **Une bibliothèque de cache réactif** et de liaison de données pour applications Dart et Flutter.

## Le problème
Gérer à la main chargements, erreurs et rafraîchissements dans une interface produit du code répétitif et fragile.
La logique finit mêlée à l'affichage.

## Ce que ça fait vraiment
On écrit une fonction annotée `@riverpod` ; son résultat est mis en cache et exposé sous forme d'`AsyncValue`.
`ProviderContainer` stocke, résout et libère les providers ; l'interface les observe via `ref.watch`.
Le dépôt fournit aussi générateur de code, règles de lint, outil de debug et persistance SQLite.

## Comment c'est branché
```mermaid
flowchart TD
  anno["riverpod_annotation"] --> gen["riverpod_generator"]
  gen --> core["packages/riverpod"]
  flut["flutter_riverpod"] --> core
  hooks["hooks_riverpod"] --> core
  lint["riverpod_lint"] --> gen
  dev["riverpod_devtool"] --> core
  sql["riverpod_sqflite"] --> core
```

## Essayer
Aucune commande d'installation dans le README ; il renvoie à la documentation sur riverpod.dev.

## Coût et pièges
Gratuit. Demande le SDK Dart ou Flutter, et la génération de code ajoute une étape de build. La persistance est annoncée expérimentale.

## Ce que ce n'est pas
Ce n'est pas un framework d'application ni un client réseau.
Il n'a d'intérêt qu'en Dart.

## Alternatives
- Provider : le README présente Riverpod comme son anagramme et successeur, pour qui reste sur l'existant.

## Pour toi
À ignorer : utile au développement mobile Flutter, sans lien avec un travail data, IA ou MLOps.

