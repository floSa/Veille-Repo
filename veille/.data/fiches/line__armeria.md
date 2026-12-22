---
schema: 1
depot: line/armeria
source_readme_sha: 94c746d4916f5917
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# line/armeria

> **Cadre Java** de microservices réactifs, gérant HTTP, gRPC et Thrift, soutenu par LINE.

## Le problème
Faire cohabiter REST, gRPC et Thrift impose souvent plusieurs serveurs et plusieurs piles d'outillage.

## Ce que ça fait vraiment
Un noyau fournit serveur et client HTTP, sur lequel se branchent les modules gRPC, Thrift, GraphQL et JSON-RPC.
Des modules d'intégration couvrent Spring Boot, Kotlin, Jetty, le traçage Brave et l'authentification OAuth2 ou SAML.
Les modules `xds` gèrent la configuration de type Envoy.
Retrofit, Reactive Streams et Dropwizard sont cités.

## Comment c'est branché
```mermaid
flowchart TD
  GRPC["grpc"] --> CORE["core/src"]
  THR["thrift"] --> CORE
  GQL["graphql"] --> CORE
  SPR["spring"] --> CORE
  XDS["xds"] --> CORE
  XDS --> API["xds-api"]
  EX["examples"] --> SPR
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au site officiel.

## Coût et pièges
Gratuit. Java 8 ou plus pour l'utiliser. Le README est mince, la documentation utile est sur le site externe.

## Ce que ce n'est pas
Ce n'est pas un service à déployer ni une passerelle prête à l'emploi. C'est une bibliothèque à intégrer dans du code JVM.

## Alternatives
Aucune alternative nommée dans le README, les technologies citées s'intégrant à Armeria.

## Pour toi
À garder en tête seulement si tes services tournent sur la JVM ; pour servir des modèles en Python, ce n'est pas la bonne pile.

