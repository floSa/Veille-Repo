---
schema: 1
depot: Azure/azure-functions-durable-extension
source_readme_sha: 3c1b004e9a413da1
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# Azure/azure-functions-durable-extension

> **Extension Azure Functions** pour écrire des workflows longs et avec état en code.

## Le problème
Les fonctions serverless sont sans état : enchaîner des étapes, reprendre après panne ou attendre des heures oblige à bricoler files et bases.

## Ce que ça fait vraiment
Elle ajoute trois types de fonctions : orchestrateurs (workflows longs), activités (unités de travail) et entités (état explicite). Le moteur in-process vit dans un module, le modèle isolé dans un autre, et des analyseurs C# vérifient le code utilisateur. Publication par paquets NuGet.

## Comment c'est branché
```mermaid
flowchart TD
  WK["Worker.Extensions.DurableTask"] --> WJ["WebJobs.Extensions.DurableTask"]
  AN["Analyzers"] --> WJ
  SC["FunctionsScale"] --> WJ
  TI["TypedInterfaces"] --> WJ
  E2["test/e2e"] --> WK
  AZ["azure-pipelines.yml"] --> WJ
  SMP["samples"] --> WK
```

## Essayer
```bash
func extensions install -p Microsoft.Azure.WebJobs.Extensions.DurableTask -v <latest version on Nuget.org>
```

## Coût et pièges
Extension sous MIT, mais l'exécution passe par Azure Functions, facturée selon le plan. Elle peut tourner en local ou sur Kubernetes. Les bundles d'extensions ne valent que pour les langages hors .NET.

## Ce que ce n'est pas
Ce n'est pas un orchestrateur indépendant de Functions, ni un planificateur de pipelines data avec interface. Il y a 206 issues ouvertes.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller si votre infrastructure MLOps est sur Azure : les orchestrateurs conviennent aux chaînes d'inférence longues ; sinon le couplage à Functions n'en vaut pas la peine.

