---
schema: 1
depot: nopSolutions/nopCommerce
source_readme_sha: d3b4e76b38da5d27
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# nopSolutions/nopCommerce

> **Boutique en ligne ASP.NET Core à plugins**, pour marchands et intégrateurs .NET.

## Le problème
Développer soi-même catalogue, panier, paiement, taxes et livraison coûte très cher.

## Ce que ça fait vraiment
Vitrine et administration avec catalogue, commandes, taxes, expédition, localisation et permissions.
Paiement, livraison et taxes passent par des plugins ; un plugin d'API REST existe.
Bases SQL Server, PostgreSQL ou MySQL.

## Comment c'est branché
```mermaid
flowchart TD
  S["Acheteur"] --> WEB["Nop.Web/Controllers"]
  WEB --> CAT["IProductService.cs"]
  WEB --> ORD["IOrderService.cs"]
  PLG["PluginManager.cs"] --> PAY["Payments"]
  PLG --> SHIP["Shipping"]
  CAT --> DATA["Nop.Data"]
```

## Essayer
Aucune commande documentée dans le README ; Docker est annoncé comme pris en charge.

## Coût et pièges
.NET 10 et une base de données. Intégrations de la marketplace et support premium peuvent être payants.
Lire la licence, non identifiée par GitHub.

## Ce que ce n'est pas
Ce n'est pas un SaaS clé en main : hébergement et mises à jour sont à ta charge.
Les chiffres d'adoption sont ceux de l'éditeur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : commerce en ligne .NET, sans lien avec un travail data ou IA hors source de données métier.

