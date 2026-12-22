---
schema: 1
depot: scriban/scriban
source_readme_sha: 12cf452f662ccea6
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

# scriban/scriban

> Moteur de templates et de script pour .NET, compatible avec la syntaxe Liquid.

## Le problème
Générer du texte en .NET par concaténation devient vite illisible. Laisser des utilisateurs écrire des modèles demande aussi de contrôler ce qu'ils peuvent appeler.

## Ce que ça fait vraiment
Il analyse un modèle en arbre syntaxique, puis l'évalue sur des objets .NET exposés par l'hôte. Il lit la syntaxe Scriban ou Liquid et peut convertir la seconde vers la première. L'exécution en bac à sable borne objets, chaînes et sorties. Le rendu asynchrone et la compilation AOT sont pris en charge.

## Comment c'est branché
```mermaid
flowchart TD
  G["src/Scriban.AsyncCodeGen"] --> L["src/Scriban"]
  B["src/Scriban.Benchmarks"] --> L
  A["src/Scriban.AppService"] --> L
  T["src/Scriban.Tests"] --> L
  S["site/docs"] -.-> L
```

## Essayer
```bash
dotnet add package Scriban
```

## Coût et pièges
Gratuit ; demande un runtime compatible .NET 6 ou .NET Framework 4.7.2. Les membres .NET sont exposés en minuscules avec `_`, sauf réglage de `MemberRenamer`.

## Ce que ce n'est pas
Ce n'est pas un moteur Liquid à l'identique : la compatibilité a des restrictions. Ce n'est pas utilisable hors de .NET.

## Alternatives
- Fluid : moteur Liquid pour .NET, si seule la syntaxe Liquid compte.
- dotliquid : portage .NET de Liquid.
- Handlebars.Net : si vos modèles sont déjà en Handlebars.

## Pour toi
À ignorer sauf projet .NET : en Python, le besoin de templating se couvre sans sortir de votre pile.

