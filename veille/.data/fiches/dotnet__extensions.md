---
schema: 1
depot: dotnet/extensions
source_readme_sha: cc6e4547ff668add
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# dotnet/extensions

> **Suite de bibliothèques .NET pour applications de production, IA comprise.**

## Le problème
Résilience, télémétrie, conformité et abstractions IA se réécrivent à chaque service.

## Ce que ça fait vraiment
Abstractions et middlewares pour modèles génératifs, ingestion de documents en morceaux.
Résilience HTTP bâtie sur Polly, diagnostics ASP.NET, rédaction de données sensibles.
Évaluation de réponses IA avec stockage Azure, analyseurs et outils de test.

## Comment c'est branché
```mermaid
flowchart TD
  APP["Développeur"] --> ING["IngestionPipeline.cs"]
  ING --> RD["Lecteur de documents"]
  ING --> CW["Écriture des chunks"]
  APP --> RES["HTTP resilience"]
  APP --> EV["AzureStorageResultStore.cs"]
  APP --> RT["OpenAIRealtimeClientSession.cs"]
```

## Essayer
Aucune commande dans le README ; il renvoie aux instructions de build.

## Coût et pièges
Gratuit, mais les services IA appelés sont facturés séparément.
Demande le SDK .NET.

## Ce que ce n'est pas
Pas une application ni un modèle : ce sont des briques à composer.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller pour les abstractions IA et l'évaluation si ton organisation développe en .NET.

