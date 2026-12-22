# DapperLib/Dapper

> **Micro-ORM for .NET** that turns SQL results into objects, for C# developers.

## The problem
With bare ADO.NET, binding parameters and copying each column into an object is repetitive and error-prone.

## What it actually does
Adds `Execute`, `Query` and `QueryMultiple` methods to `DbConnection`, synchronous and asynchronous.
Named parameters, `IN` lists and stored procedures are supported.
Multi-mapping splits a joined row across several objects.
It works with any ADO.NET provider and caches information about each query.

## How it is wired
```mermaid
flowchart TD
  DP["DynamicParameters.cs"] --> SM["SqlMapper.cs"]
  CD["CommandDefinition.cs"] --> SM
  SM --> GR["SqlMapper.GridReader.cs"]
  SM --> TH["SqlMapper.TypeHandler.cs"]
  SM --> DT["DefaultTypeMap.cs"]
  SB["Dapper.SqlBuilder"] --> SM
```

## Trying it
No install command in the README (NuGet package). Benchmarks:
```bash
dotnet run --project .\benchmarks\Dapper.Tests.Performance\ -c Release -f net8.0 -- -f * --join
```

## Cost and gotchas
Free; you need .NET and a database. Generating SQL without parameters can bloat the memory cache.

## What it is not
Not a full ORM: no object tracking or schema generation.
SQL still has to be written by hand.

## Alternatives
The README cites other ORMs in its benchmarks, without recommending them as alternatives.

## For you
Skip it for a Python data or MLOps profile, as it is strictly a .NET building block; keep it only if you consume a database from a C# service.
