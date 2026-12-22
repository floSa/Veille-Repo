---
schema: 1
depot: dotnet/android
source_readme_sha: 7e28036bcd3c9308
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# dotnet/android

> **Liaisons** .NET du SDK Android et outillage, pour développer des applications Android en C#.

## Le problème
Le SDK Android s'adresse à Java et Kotlin.
Une équipe .NET a besoin de liaisons et d'une chaîne de build pour viser Android sans changer de langage.

## Ce que ça fait vraiment
Fournit les liaisons open source du SDK Android pour C# et l'outillage de compilation.
Livré comme charge de travail optionnelle pour .NET 6 et plus, mise à jour indépendamment.
Fait partie de .NET MAUI et s'utilise aussi seul pour du développement Android natif.

## Comment c'est branché
```mermaid
flowchart TD
  JI["external/Java.Interop"] --> GEN["src/generator"]
  GEN --> MONO["src/Mono.Android"]
  TASKS["src/Xamarin.Android.Build.Tasks"] --> MSTASKS["src/Microsoft.Android.Build.Tasks"]
  TPL["src/Microsoft.Android.Templates"] --> MONO
  GT["tests/generator-Tests"] --> GEN
  MT["tests/Mono.Android-Tests"] --> MONO
```

## Essayer
```bash
dotnet workload install android
```

## Coût et pièges
Gratuit. Exige le SDK .NET 6 ou plus.
Les anciens installateurs Xamarin.Android classiques ne sont plus pris en charge.

## Ce que ce n'est pas
Ce n'est pas un cadre d'interface multiplateforme : ce rôle revient à .NET MAUI.
Ce dépôt ne concerne qu'Android.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : utile seulement si tu développes des applications Android en C#, ce qui sort d'un travail data ou MLOps.

