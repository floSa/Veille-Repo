---
schema: 1
depot: awslabs/swift-aws-lambda-runtime
source_readme_sha: 3b2566e5549dc8ef
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [Docker, compte à créer]
cout: freemium
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# awslabs/swift-aws-lambda-runtime

> **Un runtime pour écrire et déployer des fonctions AWS Lambda en Swift.**

## Le problème
Lambda ne fournit pas d'exécution Swift prête à l'emploi.

## Ce que ça fait vraiment
Implémente l'API Runtime de Lambda avec un client HTTP asynchrone sur SwiftNIO.
Des plugins SwiftPM initialisent, compilent et déploient la fonction.
`swift run` lance un serveur de test local sur le port 7000.
Gère réponses en flux et tâches de fond.

## Comment c'est branché
```mermaid
flowchart TD
  PKG["Package.swift"] --> RT["Sources/AWSLambdaRuntime"]
  PB["Plugins/AWSLambdaBuilder"] --> H["Sources/AWSLambdaPluginHelper"]
  PD["Plugins/AWSLambdaDeployer"] --> H
  PI["Plugins/AWSLambdaInitializer"] --> H
  MS["Sources/MockServer"] --> RT
  EX["Examples"] --> RT
```

## Essayer
```bash
swift package lambda-init --allow-writing-to-package-directory
swift run &
swift package --allow-network-connections docker lambda-build
swift package --allow-network-connections all:443 lambda-deploy
```

## Coût et pièges
Swift 6.x, Docker ou Apple container, AWS CLI configuré ; la facture AWS est à ta charge.
Paquet annoncé expérimental, réservé à l'évaluation.

## Ce que ce n'est pas
Ce n'est pas un runtime officiel garanti stable, ni utile pour des fonctions Python.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car tes Lambda data seront en Python et ce paquet reste en évaluation.

