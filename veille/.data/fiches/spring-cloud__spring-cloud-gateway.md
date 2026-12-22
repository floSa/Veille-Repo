---
schema: 1
depot: spring-cloud/spring-cloud-gateway
source_readme_sha: 5c0e1d3af1757a89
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

# spring-cloud/spring-cloud-gateway

> **Passerelle d'API Java** sur Spring, pour router et filtrer le trafic de microservices.

## Le problème
Sans passerelle, chaque service réimplémente routage, en-têtes et coupe-circuit.

## Ce que ça fait vraiment
Route selon chemin, méthode, en-tête ou hôte, avec filtres sur requêtes et réponses, configuration ou API, et découverte de services. Deux moteurs : réactif (WebFlux) et servlet (WebMVC).

## Comment c'est branché
```mermaid
flowchart TD
  A["starter-gateway-server-webflux"] --> WF["server-webflux"]
  B["starter-gateway-server-webmvc"] --> WM["server-webmvc"]
  PX["proxyexchange-webflux"] --> WF
  IT["integration-tests"] --> WF
  DEP["dependencies BOM"] --> POM["pom.xml"]
  POM --> WF
  POM --> WM
```

## Essayer
```bash
./mvnw install
```

## Coût et pièges
Java 17, Spring Boot 3 et Spring Framework 6 requis. Certains tests exigent Docker (Redis).

## Ce que ce n'est pas
Pas un proxy autonome prêt à configurer comme un serveur : c'est une brique dans une application Spring.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : pertinent si tes modèles sont exposés derrière un système Java ; sinon une passerelle indépendante du langage convient mieux.

