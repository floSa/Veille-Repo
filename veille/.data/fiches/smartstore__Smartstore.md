---
schema: 1
depot: smartstore/Smartstore
source_readme_sha: daa63265f25fdc41
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# smartstore/Smartstore

> **Plateforme e-commerce modulaire** en ASP.NET Core pour boutiques multilingues et multidevises.

## Le problème
Monter une boutique avec catalogue, paiement, CMS et marketing oblige à assembler de nombreux services.

## Ce que ça fait vraiment
Catalogue, variantes, commandes, multi-boutiques, moteur de règles, recherche à facettes, API REST, constructeur de pages.
Des fonctions IA génèrent textes et images via des fournisseurs externes. Des modules s'ajoutent au coeur, avec images Docker.

## Comment c'est branché
```mermaid
flowchart TD
  A["Smartstore.Web"] --> B["Web.Common"]
  B --> C["Smartstore.Core"]
  C --> D["Smartstore noyau"]
  E["Smartstore.Modules"] --> C
  A --> E
  I["docker-compose.yml"] --> A
```

## Essayer
```bash
git clone https://github.com/smartstore/Smartstore.git
```
Puis `build/dockerize.linux.sh` ou `compose.mysql.sh`, selon le README.

## Coût et pièges
AGPL à évaluer ; les modules de la place de marché peuvent être payants. Il faut une base MySQL ou SQL Server.
Les fonctions IA facturent le fournisseur choisi.

## Ce que ce n'est pas
Ce n'est pas une solution légère ni un SaaS.
La démo en ligne partage un backend avec d'autres testeurs, et la migration n'est gérée que depuis la version 4.2.

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À ignorer sauf mission e-commerce en .NET, car l'écosystème est hors de ta pile Python.

