---
schema: 1
depot: Humanizr/Humanizer
source_readme_sha: 64f6f57eeb1619a3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# Humanizr/Humanizer

> **Bibliothèque .NET qui rend dates, nombres et durées lisibles**, selon la langue.

## Le problème
Formater « il y a 2 minutes » ou des nombres en toutes lettres dans plusieurs langues est fastidieux.

## Ce que ça fait vraiment
Extensions pour chaînes, enums, dates, durées, nombres, quantités, collections et tailles en octets.
Pluriels et cas grammaticaux selon la culture.
Un générateur de source produit les profils de locale.

## Comment c'est branché
```mermaid
flowchart TD
  APP["Application"] --> DATE["DateHumanizeExtensions.cs"]
  APP --> NUM["NumberToWordsExtension.cs"]
  APP --> BYTE["ByteSizeExtensions.cs"]
  CFG["Configurator.cs"] --> LOC["LocaliserRegistry.cs"]
  GEN["HumanizerSourceGenerator.cs"] --> LOC
```

## Essayer
```bash
dotnet add package Humanizer
```

## Coût et pièges
Gratuit, MIT selon le README. Certaines fonctions citées sont des préversions v4.
Une locale sans cas vérifié lève `NotSupportedException`.

## Ce que ce n'est pas
Ce n'est pas un moteur de traduction.
Elle n'ajoute pas les prépositions autour des durées.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : réservée à .NET, sans usage dans une chaîne data en Python.

