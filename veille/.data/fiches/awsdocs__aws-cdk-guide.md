---
schema: 1
depot: awsdocs/aws-cdk-guide
source_readme_sha: a1aa68afa410954f
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: surveiller
---

# awsdocs/aws-cdk-guide

> **Sources du guide** du développeur AWS CDK, pour signaler et corriger la documentation.

## Le problème
La documentation d'un outil d'infrastructure vieillit vite et les lecteurs veulent pouvoir la corriger.

## Ce que ça fait vraiment
Contient les sources du guide CDK v2 ; `book.adoc` assemble les chapitres, des concepts à la référence CLI.
`build.xml` sert à générer le rendu publié.
Les demandes de fusion visent la branche `main`.
Le README mentionne des fichiers Markdown, l'architecture d'après le code parle d'AsciiDoc.

## Comment c'est branché
```mermaid
flowchart TD
  BD["build.xml"] --> BK["book.adoc"]
  BK --> HM["home.adoc"]
  HM --> GS["getting-started.adoc"]
  GS --> CO["constructs.adoc"]
  CO --> ST["stacks.adoc"]
  BK --> RC["ref-cli-cmd.adoc"]
```

## Essayer
Les commandes du README sont internes à Amazon (`brazil-build server`) et inutilisables à l'extérieur.

## Coût et pièges
Lecture gratuite. La compilation dépend d'outils internes et échoue sur Mac.
Les retours envoyés par le bouton des pages publiées vont dans un traqueur interne.

## Ce que ce n'est pas
Pas le CDK lui-même ni la référence d'API, qui ont leurs propres dépôts.
Pas un tutoriel exécutable.

## Alternatives
- Dépôt AWS CDK : pour les problèmes de référence d'API.
- Dépôt CDK Workshop : pour apprendre par la pratique.

## Pour toi
Surveiller : à consulter si tu déploies des pipelines ML sur AWS en infrastructure as code, sinon inutile.

