---
schema: 1
depot: dotnet/AspNetCore.Docs
source_readme_sha: a651f1676d24bd3b
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# dotnet/AspNetCore.Docs

> **Sources de la documentation officielle d'ASP.NET Core, publiée sur Microsoft Learn.**

## Le problème
Développer avec ASP.NET Core sans référence à jour et corrigeable ralentit le travail.

## Ce que ça fait vraiment
Articles Markdown classés par thème dans `aspnetcore/`, publication par docfx, contrôles de style, orthographe et liens.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["aspnetcore/index.yml"] --> FUND["fundamentals"]
  IDX --> TUT["tutorials"]
  DFX["docfx.json"] --> IDX
  OPS[".openpublishing.publish.config.json"] --> DFX
  MDL[".markdownlint.json"] --> FUND
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, sous CC-BY-4.0. Les problèmes se signalent depuis le formulaire en bas de chaque article.

## Ce que ce n'est pas
Pas le code d'ASP.NET Core ni la documentation 4.x.

## Alternatives
- dotnet/AspNetDocs : documentation d'ASP.NET 4.x.

## Pour toi
Hors sujet pour un profil Python et ML, sauf service .NET à intégrer.

