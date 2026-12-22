---
schema: 1
depot: ztx888/HaloWebUI
source_readme_sha: e15ef44bc8e1cbbc
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# ztx888/HaloWebUI

> **Interface de chat** auto-hébergée, dérivée d'Open WebUI, réunissant plusieurs fournisseurs de modèles.

## Le problème
Utiliser Claude, Gemini, Grok, OpenAI et des modèles locaux oblige à multiplier les interfaces.
Les clés et l'historique se dispersent.

## Ce que ça fait vraiment
Un backend FastAPI et un frontend Svelte connectent ces fournisseurs, avec des appels natifs pour Claude et Gemini.
Il ajoute une passerelle de messagerie, du RAG et des serveurs MCP stdio.
Deux images existent, complète ou `slim`.

## Comment c'est branché
```mermaid
flowchart TD
  UI["src/routes"] --> LIB["src/lib"]
  LIB --> BE["backend/open_webui"]
  BE --> CFG["config.py"]
  DOCK["Dockerfile"] --> BE
  COMP["docker-compose.yaml"] --> DOCK
  K8S["kubernetes/"] --> DOCK
```

## Essayer
```bash
docker compose up -d
docker compose -f docker-compose.yaml -f docker-compose.slim.yaml up -d
```
Puis ouvrir `http://localhost:3000`.

## Coût et pièges
Les appels aux modèles sont facturés par leurs fournisseurs. Définir `WEBUI_SECRET_KEY`, monter le volume de données ; le premier inscrit devient administrateur.

## Ce que ce n'est pas
Pas un moteur d'inférence. La liste des fonctions du README reste à écrire et le suivi des versions d'Open WebUI n'est pas documenté.

## Alternatives
- Open WebUI : la base d'origine, à préférer pour suivre le projet amont.

## Pour toi
À surveiller si tu veux une interface unique avec MCP, mais un fork porté par une personne incite à préférer Open WebUI pour l'instant.

