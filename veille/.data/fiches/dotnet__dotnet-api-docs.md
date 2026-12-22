---
schema: 1
depot: dotnet/dotnet-api-docs
source_readme_sha: d52dcecc0895b1c9
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# dotnet/dotnet-api-docs

> **Source** de la référence d'API .NET 8 et ultérieures, pour développeurs et contributeurs.

## Le problème
La référence d'une grande plateforme doit être corrigée et complétée en continu.

## Ce que ça fait vraiment
Contient textes XML et extraits de code dont est construite la référence, avec des exemples venant de dotnet/samples.
Pour certaines assemblies, la documentation se corrige dans leur code source et est reportée ici.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  SRC["Commentaires du code source"] --> XML["XML de ce dépôt"]
  SNIP["Extraits de code"] --> XML
  SAMP["dotnet/samples"] --> SITE["Référence publiée"]
  XML --> SITE
  ISS["Issues GitHub"] --> XML
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit. Plus de 1 600 issues ouvertes ; certaines pages ne sont pas modifiables ici.

## Ce que ce n'est pas
Pas la documentation conceptuelle (dotnet/docs) ni celle du .NET Framework.

## Alternatives
- dotnet/dotnetfw-api-docs : référence du .NET Framework.
- dotnet/docs : guides conceptuels.

## Pour toi
À ignorer : sans développement .NET, la référence publiée en ligne suffit.

