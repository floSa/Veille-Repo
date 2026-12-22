---
schema: 1
depot: aws/aws-sdk-net
source_readme_sha: f245c3ef6ed4e62b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# aws/aws-sdk-net

> **SDK officiel AWS** pour appeler les services Amazon depuis des applications .NET.

## Le problème
Appeler les API AWS à la main impose signature, sérialisation et gestion d'erreurs pour chaque service.

## Ce que ça fait vraiment
Publie un paquet NuGet par service autour d'un noyau commun.
Génère le code à partir des modèles de services.
Embarque des analyseurs qui signalent les valeurs invalides.
En V4, les collections valent `null` par défaut.

## Comment c'est branché
```mermaid
flowchart TD
  mod["generator/ServiceModels"] --> src["sdk/src"]
  smi["generator/SmithyDotNet"] --> src
  ana["sdk/code-analysis"] --> src
  test["sdk/test"] --> src
  bt["buildtools/CustomTasks"] --> src
  src --> doc["docgenerator"]
```

## Essayer
```bash
dotnet test AWSSDK.ProtocolTests.NetStandard.csproj
```

## Coût et pièges
Services AWS facturés. Les tests d'intégration créent des ressources : jamais sur un compte de production.
Certaines fonctions exigent le paquet CRT ; la V4 peut provoquer des références nulles.

## Ce que ce n'est pas
Pas un SDK Python.
Pas un émulateur local des services AWS.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : en data et MLOps sous Python, ce SDK .NET ne sert que dans un projet C#.

