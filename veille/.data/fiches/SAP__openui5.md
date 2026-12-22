---
schema: 1
depot: SAP/openui5
source_readme_sha: a98316e4e2dea355
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# SAP/openui5

> **Cadre JavaScript de SAP pour applications web d'entreprise responsives.**

## Le problème
Bâtir des interfaces d'entreprise homogènes à partir de zéro est long.

## Ce que ça fait vraiment
Rendu HTML5 côté client avec une large bibliothèque de contrôles.
Liaison de données vers des modèles JSON, XML et OData.
Bibliothèques organisées sous src, autour du socle sap.ui.core.
UI5 CLI est l'outil recommandé pour les dépendances et les builds.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["src/sap.ui.core"] --> M["src/sap.m"]
  CORE --> F["src/sap.f"]
  CORE --> MDC["src/sap.ui.mdc"]
  M --> I["src/sap.ui.integration"]
  GR["grunt/tasks"] --> CORE
  B["lib/builder/builder.mjs"] --> M
```

## Essayer
Aucune commande dans le README ; il renvoie à UI5 CLI et au Developer Guide.

## Coût et pièges
Gratuit sous Apache-2.0, avec modules tiers aux licences propres.

## Ce que ce n'est pas
Pas un produit SAP métier ni un back-end : uniquement la couche interface.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf si tu dois livrer des interfaces dans un environnement SAP.

