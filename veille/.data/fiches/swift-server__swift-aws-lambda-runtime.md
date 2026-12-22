---
schema: 1
depot: swift-server/swift-aws-lambda-runtime
source_readme_sha: 3b2566e5549dc8ef
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [Docker, compte à créer]
cout: freemium
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: ignorer
---

# swift-server/swift-aws-lambda-runtime

> **Une entrée du catalogue pour le runtime Swift sur AWS Lambda.**

## Le problème
Exécuter du Swift sur Lambda demande un runtime qui parle à l'API d'AWS.

## Ce que ça fait vraiment
Même README que awslabs/swift-aws-lambda-runtime, qui est l'adresse utilisée dans les commandes.
Runtime asynchrone sur SwiftNIO et plugins pour créer, compiler et déployer.
Un serveur mock permet de tester en local.

## Comment c'est branché
```mermaid
flowchart TD
  PKG["Package.swift"] --> RT["Sources/AWSLambdaRuntime"]
  I["Plugins/AWSLambdaInitializer"] --> H["Sources/AWSLambdaPluginHelper"]
  B["Plugins/AWSLambdaBuilder"] --> H
  D["Plugins/AWSLambdaDeployer"] --> H
  M["Sources/MockServer"] --> RT
  EX["Examples"] --> RT
```

## Essayer
```bash
swift package add-dependency https://github.com/awslabs/swift-aws-lambda-runtime.git --from 3.0.0
swift package lambda-init --allow-writing-to-package-directory
swift run &
```

## Coût et pièges
Swift 6.x, Docker, AWS CLI ; facture AWS à ta charge. Statut expérimental.

## Ce que ce n'est pas
Ce n'est pas un projet distinct à évaluer en plus de la version awslabs.

## Alternatives
- awslabs/swift-aws-lambda-runtime : adresse donnée par le README pour la dépendance.

## Pour toi
À ignorer : doublon d'une fiche voisine et langage hors de ta pile data.

