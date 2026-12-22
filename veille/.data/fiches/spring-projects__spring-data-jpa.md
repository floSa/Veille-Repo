---
schema: 1
depot: spring-projects/spring-data-jpa
source_readme_sha: ef1bafa33f019e93
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# spring-projects/spring-data-jpa

> **Module Spring qui génère les dépôts d'accès aux données JPA à partir d'interfaces.**

## Le problème
Les couches d'accès aux données accumulent du code répétitif pour requêtes, pagination et audit.

## Ce que ça fait vraiment
On déclare une interface de dépôt et Spring fournit l'implémentation.
Les noms de méthodes génèrent les requêtes, avec CRUD et requêtes nommées JPA.
L'audit (création, modification) est géré, et un module Envers ajoute l'historisation.

## Comment c'est branché
```mermaid
flowchart TD
  POM["pom.xml"] --> JPA["spring-data-jpa/src"]
  POM --> ENV["spring-data-envers/src"]
  POM --> DIST["spring-data-jpa-distribution"]
  ENV --> JPA
  ANT["org/antlr"] --> JPA
  MVN["mvnw"] --> POM
```

## Essayer
```bash
./mvnw clean install
```

## Coût et pièges
JDK 17 ou plus pour compiler depuis les sources ; en usage courant on ajoute la dépendance Maven.

## Ce que ce n'est pas
Pas un ORM : il repose sur un fournisseur JPA comme Hibernate. Les requêtes générées demandent à être surveillées.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Utile à connaître si tes services d'inférence parlent à un back-end Java, sinon hors pile Python.

