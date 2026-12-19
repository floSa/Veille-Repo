---
schema: 1
depot: HelixDB/helix-foundry
source_readme_sha: d798bb7e9bc3fb64
ecrite_le: 2026-12-19
nature: app
deploiement: docker
prerequis: [Docker, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: entreprise
alertes: [télémétrie]
verdict: surveiller
---

# HelixDB/helix-foundry

> Constructeur de graphe de connaissances qui relie bases, outils et documents en une ontologie interrogeable.

## Le problème
Les données d'une entreprise sont dispersées entre bases, SaaS et documents, et un agent ne peut pas les interroger comme un tout traçable.

## Ce que ça fait vraiment
Des connecteurs (PostgreSQL, Snowflake, Slack, Notion, S3 et d'autres) alimentent un agent qui rédige une ontologie, chargée dans HelixDB. Chaque valeur garde sa source (ligne ou citation). Un Explorer parcourt le graphe, un Analyst répond avec sources, et un MCP donne accès aux agents.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["Connecteurs / documents"] --> B["Agent d'ontologie"]
  B --> C["Revue de l'ontologie"]
  C --> D["Chargement HelixDB"]
  D --> E["Explorer"]
  D --> F["Analyst + MCP Helix"]
```

## Essayer
```bash
git clone https://github.com/helixdb/helix-foundry.git
cd helix-foundry
docker compose up -d --wait
# puis ouvrir http://localhost:3000
```

## Coût et pièges
Docker Compose v2, ports 3000 et 8333 libres, quelques Go d'images. Une clé `ANTHROPIC_API_KEY` ou `OPENAI_API_KEY`, sinon un modèle local Ollama ou LM Studio. Ne jamais lancer `docker compose down -v` : il efface les données et la clé qui scelle les secrets. Télémétrie anonyme désactivable (`FOUNDRY_TELEMETRY=off`).

## Ce que ce n'est pas
L'installation locale est pour une seule personne, sans connexion. Les rôles et le contrôle d'accès sont réservés à Helix Cloud, cloud propre ou sur site.

## Alternatives
Palantir Foundry, cité dans le README comme référence propriétaire de l'ontologie.

## Pour toi
À surveiller : approche intéressante pour donner un graphe tracé à des agents, mais récente et dépendante d'un LLM ; teste d'abord l'exemple Acme Corp en local.

