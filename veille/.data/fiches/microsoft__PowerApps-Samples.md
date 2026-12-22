---
schema: 1
depot: microsoft/PowerApps-Samples
source_readme_sha: 87da205f744b7d8c
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS, matière insuffisante]
verdict: ignorer
---

# microsoft/PowerApps-Samples

> **Exemples de code** pour Power Apps et Dataverse, destinés aux développeurs de la plateforme Microsoft.

## Le problème
La documentation seule ne montre pas comment enchaîner les appels aux API de la plateforme.

## Ce que ça fait vraiment
Rassemble des exemples pour Dataverse (services SOAP et Web API), les applications pilotées par modèle et canevas, les contrôles de composants, les portails, AI Builder et des scripts PowerShell.

## Comment c'est branché
```mermaid
flowchart TD
  A["component-framework"] --> B["dataverse/webapi"]
  C["portals"] --> B
  D["model-driven-apps"] --> B
  E["powershell/admin-center"] --> F["dataverse/orgsvc"]
  G["ai-builder"] --> F
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Les exemples supposent un environnement Power Platform, dont la licence est payante selon l'offre Microsoft ; le README ne détaille rien.

## Ce que ce n'est pas
Pas une bibliothèque ni un SDK : du code d'illustration à adapter, sans garantie de production.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : intéressant seulement si ton organisation construit sur Power Platform, qui n'est pas un outil data ou MLOps courant.

