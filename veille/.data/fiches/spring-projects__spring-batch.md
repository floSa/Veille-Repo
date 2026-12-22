---
schema: 1
depot: spring-projects/spring-batch
source_readme_sha: 0241d41e128c5999
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# spring-projects/spring-batch

> **Cadre Java de traitements par lots** pour les applications d'entreprise de l'écosystème Spring.

## Le problème
Écrire à la main des traitements de masse fiables, découpés en étapes et suivis, est répétitif.

## Ce que ça fait vraiment
Un job se compose de steps qui lisent, transforment et écrivent des données.
`spring-batch-core` orchestre, `spring-batch-infrastructure` fournit lecteurs et rédacteurs.
Modules d'intégration, de test et d'exemples.
Un guide montre un ETL d'un fichier plat vers une base relationnelle.

## Comment c'est branché
```mermaid
flowchart TD
  POM["pom.xml"] --> CORE["spring-batch-core"]
  CORE --> INFRA["spring-batch-infrastructure"]
  INTEG["spring-batch-integration"] --> CORE
  TEST["spring-batch-test"] --> CORE
  SAMP["spring-batch-samples"] --> CORE
```

## Essayer
```bash
git clone git@github.com:spring-projects/spring-batch.git
cd spring-batch
./mvnw package
./mvnw verify
```

## Coût et pièges
Java 17 ou plus pour l'utiliser, JDK 22 ou plus pour compiler le projet.
Certains tests d'intégration demandent Docker.

## Ce que ce n'est pas
Pas un ordonnanceur de workflows ni un moteur de calcul distribué d'après le README.
Plus de support sur StackOverflow depuis janvier 2026.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer pour une pile Python ; à connaître seulement si tu récupères des ETL Java existants.

