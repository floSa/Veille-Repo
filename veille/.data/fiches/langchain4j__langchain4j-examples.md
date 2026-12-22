---
schema: 1
depot: langchain4j/langchain4j-examples
source_readme_sha: 22fc87bfbdbdd30c
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: communauté
alertes: [matière insuffisante]
verdict: surveiller
---

# langchain4j/langchain4j-examples

> **Exemples Java** d'applications LLM avec LangChain4j : RAG, agents, outils, mémoire.

## Le problème
Les développeurs Java manquent d'exemples concrets pour brancher des LLM à leurs applications.

## Ce que ça fait vraiment
Dépôt Maven multimodule : chaque dossier est une démonstration autonome par fournisseur, base vectorielle ou cadre (Spring Boot, Quarkus, Helidon, Wildfly), dont un agent de support client avec mémoire, outils et RAG.

## Comment c'est branché
```mermaid
flowchart TD
  A["pom.xml"] --> B["tutorials"]
  A --> C["rag-examples"]
  A --> D["spring-boot-example"]
  A --> E["customer-support-agent-example"]
  E --> F["CustomerSupportAgent.java"]
  F --> G["BookingTools.java"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Java et Maven nécessaires. La plupart des exemples appellent un fournisseur de LLM ou une base vectorielle : clés et facture à ta charge.

## Ce que ce n'est pas
Pas la bibliothèque LangChain4j elle-même ni une application prête à déployer.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller : utile uniquement si tu dois intégrer un LLM dans un système Java ; en Python, inutile.

