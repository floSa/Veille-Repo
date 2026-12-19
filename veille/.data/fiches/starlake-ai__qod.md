---
schema: 1
depot: starlake-ai/qod
source_readme_sha: 3a4152af592f8bc0
ecrite_le: 2026-12-19
nature: service
deploiement: pip
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: surveiller
---

# starlake-ai/qod

> Passerelle sécurisée pour DuckDB et DuckLake : accès gouverné pour humains, BI et agents IA.

## Le problème
DuckDB n'a ni utilisateurs, ni écoute réseau, ni droits : l'exposer à plusieurs équipes ou agents est risqué.

## Ce que ça fait vraiment
Un binaire unique lance des nœuds DuckDB à la demande et route les requêtes. Il applique sécurité de table, de ligne et de colonne (masquage) dans le moteur. Les clients se branchent en Arrow Flight SQL (JDBC, ODBC, ADBC), en protocole Quack natif de DuckDB, par une API REST en lecture seule ou par MCP. Les agents écrivent sur des branches qu'un humain fusionne. Une requête lourde peut être répartie sur plusieurs nœuds.

## Comment c'est branché
```mermaid
flowchart LR
    A["BI, JDBC, ADBC, agents MCP"] --> B["Passerelle QoD : Flight SQL 31338"]
    B --> C["Authentification et droits"]
    C --> D["Pool de nœuds DuckDB"]
    D --> E["Catalogue DuckLake : Postgres"]
    D --> F["Stockage objet S3"]
```

## Essayer
```bash
uvx qod@latest serve --demo
uvx qod@latest serve ./sales.duckdb
docker run --rm -p 20900:20900 -p 31338:31338 starlakeai/quack-on-demand demo
```

## Coût et pièges
La démo ne demande que `uv`, mais elle est volontairement non sécurisée. Pour la production, il faut ton propre Postgres et ton stockage objet. La voie REST exige un proxy inverse avec limitation de débit. macOS Intel n'est pas pris en charge. README tronqué : la fin n'a pas été lue.

## Ce que ce n'est pas
Pas un moteur distribué pour des centaines de nœuds avec écritures réparties : la répartition ne vise que des `SELECT` seuls, sur quelques nœuds à quelques dizaines. Pas un DuckDB embarqué simple.

## Alternatives
Trino, Dremio et StarRocks pour un moteur distribué à grande échelle ; DuckDB seul pour une application unique.

## Pour toi
À surveiller : couche de gouvernance utile pour exposer un lac DuckLake à des agents et à la BI, mais la surface est large et le projet jeune.

