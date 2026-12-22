---
schema: 1
depot: UdashFramework/udash-core
source_readme_sha: 81525c3d31627476
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# UdashFramework/udash-core

> **Framework Scala.js** pour écrire frontend et backend web avec des types partagés.

## Le problème
Maintenir séparément un client JavaScript et un serveur Scala fait diverger les modèles et les interfaces. Les erreurs n'apparaissent qu'à l'exécution.

## Ce que ça fait vraiment
Il compile Scala en JavaScript et offre des liaisons de données réactives, du routage et de l'internationalisation. Un RPC typé, bidirectionnel par WebSocket, et du REST typé relient client et serveur. Des composants Bootstrap et un gabarit Giter8 sont inclus.

## Comment c'est branché
```mermaid
flowchart TD
  macros["macros/src"] --> core["core/src : bindings et routing"]
  utils["utils/src"] --> core
  core --> rpc["rpc/src"]
  rpc --> rest["rest/src"]
  core --> boot["bootstrap4"]
  boot --> guide["guide : application"]
  rpc --> back["guide/backend"]
```

## Essayer
Aucune commande documentée dans le README, qui mentionne seulement un gabarit Giter8.

## Coût et pièges
Il faut connaître Scala et sbt, avec une JVM côté serveur. Licence Apache-2.0.

## Ce que ce n'est pas
Ce n'est pas un framework serveur : Udash n'impose rien à l'implémentation du backend.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf équipe déjà en Scala : pour une interface data, l'écart avec l'écosystème Python est trop grand.

