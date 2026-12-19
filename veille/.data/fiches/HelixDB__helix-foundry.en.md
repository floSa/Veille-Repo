# HelixDB/helix-foundry

> Knowledge graph builder that links databases, tools and documents into a queryable ontology.

## The problem
A company's data is scattered across databases, SaaS tools and documents, and an agent cannot query it as a single traceable whole.

## What it actually does
Connectors (PostgreSQL, Snowflake, Slack, Notion, S3 and others) feed an agent that drafts an ontology, loaded into HelixDB. Each value keeps its source (row or quote). An Explorer browses the graph, an Analyst answers with sources, and an MCP gives agents access.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A["Connecteurs / documents"] --> B["Agent d'ontologie"]
  B --> C["Revue de l'ontologie"]
  C --> D["Chargement HelixDB"]
  D --> E["Explorer"]
  D --> F["Analyst + MCP Helix"]
```

## Trying it
```bash
git clone https://github.com/helixdb/helix-foundry.git
cd helix-foundry
docker compose up -d --wait
# puis ouvrir http://localhost:3000
```

## Cost and gotchas
Docker Compose v2, ports 3000 and 8333 free, a few GB of images. An `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` key, otherwise a local Ollama or LM Studio model. Never run `docker compose down -v`: it erases the data and the key that seals the secrets. Anonymous telemetry can be disabled (`FOUNDRY_TELEMETRY=off`).

## What it is not
The local installation is for a single person, with no login. Roles and access control are reserved for Helix Cloud, own cloud or on-premises.

## Alternatives
Palantir Foundry, cited in the README as the proprietary reference for the ontology.

## For you
To watch: an interesting approach for giving agents a traced graph, but recent and dependent on an LLM; try the Acme Corp example locally first.
