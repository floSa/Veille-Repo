---
schema: 1
depot: itskovacs/trip
source_readme_sha: 8abcad63787a4783
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# itskovacs/trip

> **Planificateur de voyages** auto-hébergé avec carte de points d'intérêt, pour particuliers.

## Le problème
Les lieux repérés et les étapes d'un voyage s'éparpillent entre notes et services qui collectent les données.

## Ce que ça fait vraiment
Permet de placer des points d'intérêt sur une carte, de bâtir des itinéraires sur plusieurs jours et de les partager avec des compagnons. Un frontend Angular appelle une API Python, aussi exposée à un serveur MCP. L'authentification OIDC est configurable.

## Comment c'est branché
```mermaid
flowchart TD
  A["src/src main.ts"] --> B["backend/trip"]
  C["mcp-server/auth.py"] --> B
  D["alembic migrations"] --> B
  E["Dockerfile"] --> A
  E --> B
  F["docker-compose.yml"] --> E
```

## Essayer
```bash
docker-compose up -d
docker pull ghcr.io/itskovacs/trip:1
docker run -d -p 8080:8000 -v ./storage:/app/storage ghcr.io/itskovacs/trip:1
```

## Coût et pièges
Gratuit, avec dons facultatifs. Il faut un hôte Docker ; les données vivent dans le volume `storage`, à sauvegarder toi-même.

## Ce que ce n'est pas
Pas un service de réservation ni de navigation GPS. Le README ne documente pas l'usage du serveur MCP, seul le schéma du code le mentionne.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller : petit exemple lisible d'application Python exposée aussi à un agent par MCP, mais l'usage reste personnel.

