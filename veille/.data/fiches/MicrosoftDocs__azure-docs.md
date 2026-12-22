---
schema: 1
depot: MicrosoftDocs/azure-docs
source_readme_sha: 5cc914e99574f505
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: ignorer
---

# MicrosoftDocs/azure-docs

> **Sources publiques de la documentation Azure**, pour lecteurs et contributeurs.

## Le problème
Signaler ou corriger une erreur dans la documentation d'un nuage demande un accès à ses sources.

## Ce que ça fait vraiment
Héberge des articles sur les produits Azure : identité, API Management, App Service, Analysis Services.
Accepte les contributions selon un guide dédié.
Aucun code applicatif.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  reader["Lecteur"] --> corpus["articles/"]
  corpus --> api["api-management"]
  corpus --> app["app-service"]
  corpus --> b2c["active-directory-b2c"]
  contrib["Contributeur"] --> corpus
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, CC-BY-4.0. Contribuer demande un compte GitHub et des outils d'édition. 1 803 issues ouvertes.

## Ce que ce n'est pas
Pas un SDK ni des exemples exécutables.
La lecture est plus commode sur le site de documentation que dans le dépôt.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer comme dépôt à suivre ; il ne sert que si tu dois indexer la documentation Azure dans un RAG, avec attribution.

