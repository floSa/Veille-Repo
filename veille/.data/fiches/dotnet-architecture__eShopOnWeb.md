---
schema: 1
depot: dotnet-architecture/eShopOnWeb
source_readme_sha: 3de57b721fad25e8
ecrite_le: 2026-12-22
nature: doc
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# dotnet-architecture/eShopOnWeb

> **Application ASP.NET Core de référence monolithique**, pour apprendre l'architecture propre en .NET.

## Le problème
Sans exemple complet, les principes d'architecture restent théoriques pour un développeur .NET.

## Ce que ça fait vraiment
Une boutique d'exemple en ASP.NET Core 8 : `ApplicationCore` porte entités et services sans dépendance technique, `Infrastructure` les implémente avec Entity Framework.
`Web`, `PublicApi` et l'admin Blazor les consomment. Accompagne un eBook gratuit.

## Comment c'est branché
```mermaid
flowchart TD
  WEB["Web/Program.cs"] --> SVC["OrderService.cs"]
  API["PublicApi/Program.cs"] --> SVC
  BLZ["BlazorAdmin"] --> API
  SVC --> ITF["IRepository.cs"]
  REPO["EfRepository.cs"] --> ITF
  REPO --> CTX["CatalogContext.cs"]
```

## Essayer
```bash
docker-compose build
docker-compose up
```

## Coût et pièges
Le déploiement `azd up` crée des ressources Azure facturées.
En local, il faut SQL Server ou la base en mémoire.

## Ce que ce n'est pas
Ce n'est pas un vrai site marchand : des fonctions essentielles manquent volontairement.
Le dépôt est archivé ; le développement continue sur dotnet/eShop.

## Alternatives
- dotnet/eShop : la version maintenue, orientée suite.
- NimblePros/eShopOnWeb : reprise communautaire de cette application.

## Pour toi
À ignorer : archivé et centré .NET ; les principes hexagonaux s'apprennent sur un exemple maintenu.

