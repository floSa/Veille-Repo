---
schema: 1
depot: Azure/azure-functions-core-tools
source_readme_sha: 04868aead20b772f
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [télémétrie, dépend d'un SaaS]
verdict: surveiller
---

# Azure/azure-functions-core-tools

> **Commande locale pour développer des Azure Functions**, avant déploiement sur le cloud Microsoft.

## Le problème
Tester une fonction serverless uniquement dans le cloud rend le débogage lent.

## Ce que ça fait vraiment
La commande `func` crée, lance, teste et débogue des fonctions en local. La version 4 est autonome et multiplateforme.

## Comment c'est branché
```mermaid
flowchart TD
  SLN["Azure.Functions.Cli.sln"] --> CLI["src/Cli"]
  SLN --> H["src/CoreToolsHost"]
  SLN --> A["src/ArtifactAssembler"]
  T["test/Cli"] --> CLI
  CI["eng/ci"] --> A
  A --> D["docker/Dockerfile"]
```

## Essayer
```bash
npm i -g azure-functions-core-tools@4
func --help
```

## Coût et pièges
L'outil est gratuit ; l'exécution dans Azure est facturée. Télémétrie activée par défaut : définir `FUNCTIONS_CORE_TOOLS_TELEMETRY_OPTOUT=1`. 681 issues ouvertes.

## Ce que ce n'est pas
Pas un émulateur de tout Azure, ni utile pour d'autres fournisseurs. La version 1 reste réservée à Windows.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller si vos modèles ou pipelines sont servis par Azure Functions : indispensable dans ce cas, inutile autrement.

