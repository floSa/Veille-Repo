---
schema: 1
depot: DapperLib/Dapper
source_readme_sha: 9e8ad061ea72ff89
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# DapperLib/Dapper

> **Micro-ORM pour .NET** qui transforme les résultats SQL en objets, pour développeurs C#.

## Le problème
Avec ADO.NET nu, lier les paramètres et recopier chaque colonne dans un objet est répétitif et source d'erreurs.

## Ce que ça fait vraiment
Ajoute à `DbConnection` des méthodes `Execute`, `Query` et `QueryMultiple`, synchrones et asynchrones.
Les paramètres nommés, les listes `IN` et les procédures stockées sont pris en charge.
Le multi-mapping répartit une ligne jointe entre plusieurs objets.
Il fonctionne avec tout fournisseur ADO.NET et met en cache les informations de chaque requête.

## Comment c'est branché
```mermaid
flowchart TD
  DP["DynamicParameters.cs"] --> SM["SqlMapper.cs"]
  CD["CommandDefinition.cs"] --> SM
  SM --> GR["SqlMapper.GridReader.cs"]
  SM --> TH["SqlMapper.TypeHandler.cs"]
  SM --> DT["DefaultTypeMap.cs"]
  SB["Dapper.SqlBuilder"] --> SM
```

## Essayer
Aucune commande d'installation dans le README (paquet NuGet). Benchmarks :
```bash
dotnet run --project .\benchmarks\Dapper.Tests.Performance\ -c Release -f net8.0 -- -f * --join
```

## Coût et pièges
Gratuit ; il faut .NET et une base. Générer du SQL sans paramètres peut faire gonfler le cache mémoire.

## Ce que ce n'est pas
Pas un ORM complet : pas de suivi des objets ni de génération de schéma.
Le SQL reste à écrire à la main.

## Alternatives
Le README cite d'autres ORM dans ses benchmarks, sans les recommander comme alternatives.

## Pour toi
À ignorer pour un profil data ou MLOps en Python, car c'est strictement une brique .NET ; à retenir seulement si tu consommes une base depuis un service C#.

