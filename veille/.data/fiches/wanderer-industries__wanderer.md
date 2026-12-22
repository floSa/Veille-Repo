---
schema: 1
depot: wanderer-industries/wanderer
source_readme_sha: 2fd912e54b9461ab
ecrite_le: 2026-12-22
nature: service
deploiement: SaaS
prerequis: [compte à créer]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# wanderer-industries/wanderer

> **Outil de cartographie** pour EVE Online, hébergé ou auto-hébergeable, destiné aux joueurs.

## Le problème
Naviguer à plusieurs personnages dans EVE Online demande une carte partagée et à jour. Le README se positionne comme remplaçant de Pathfinder.

## Ce que ça fait vraiment
Application web Elixir/Phoenix avec base PostgreSQL et carte interactive en React. Elle affiche tous les personnages sur une seule page. Une édition communautaire s'auto-héberge ; une version cloud est gérée par l'équipe et mise à jour plus souvent.

## Comment c'est branché
```mermaid
flowchart TD
  CONF["config/config.exs"] --> APPEX["wanderer_app/application.ex"]
  APPEX --> APP["lib/wanderer_app"]
  ROUTER["wanderer_app_web/api_router.ex"] --> WEB["lib/wanderer_app_web"]
  WEB --> APP
  APP --> REPO["priv/repo"]
  APP --> ACL["acls.ex"]
  REL["rel/docker-entrypoint.sh"] --> APPEX
```

## Essayer
```bash
mix setup
make yarn
make server
```
Copier d'abord `.env.example` vers `.env` et le remplir ; l'interface est sur `localhost:8000`.

## Coût et pièges
L'auto-hébergement laisse à ta charge serveur, sauvegardes et sécurité, sans garantie de support. L'édition communautaire reçoit les nouveautés avec retard.

## Ce que ce n'est pas
Ce n'est pas un outil de cartographie géographique : il ne sert qu'à EVE Online. Le financement repose sur des dons, selon le README.

## Alternatives
- Pathfinder : l'outil que Wanderer veut remplacer, à préférer si tu l'utilises déjà.

## Pour toi
À ignorer côté data / IA : usage limité à un jeu, même si l'application Phoenix et React peut se lire comme exemple d'architecture.

