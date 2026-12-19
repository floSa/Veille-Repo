---
schema: 1
depot: hindsightai/hindsight
source_readme_sha: 62c0f1ee9f42c5fc
ecrite_le: 2026-12-19
nature: service
deploiement: docker
prerequis: [Docker, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: adopter
---

# hindsightai/hindsight

> Serveur de mémoire pour agents IA : retenir, rappeler et consolider ce qu'ils apprennent au fil du temps.

## Le problème
Un agent oublie tout entre deux sessions, et la recherche vectorielle seule rappelle des faits sans en tirer de croyances consolidées.

## Ce que ça fait vraiment
Trois opérations : `retain` (un LLM extrait faits, entités, dates), `recall` (quatre recherches en parallèle : sémantique, mots-clés, graphe, temporelle, avec reranking) et `reflect`. En tâche de fond, il consolide les faits en observations avec preuves et maintient des « modèles mentaux ». Stockage PostgreSQL avec pgvector. Clients Python, Node, Go, CLI, point d'accès MCP par banque. Option cloud payante.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  AG["Agent ou client"] --> API["API :8888"]
  API --> RET["retain : extraction par LLM"]
  RET --> PG["PostgreSQL pgvector"]
  API --> REC["recall : 4 stratégies"]
  PG --> REC
  PG --> OBS["Observations et modèles mentaux"]
```

## Essayer
```bash
export OPENAI_API_KEY=sk-xxx
docker run -it --pull always --name hindsight --restart unless-stopped -p 8888:8888 -p 9999:9999 \
  -e HINDSIGHT_API_LLM_API_KEY=$OPENAI_API_KEY \
  -v hindsight-data:/home/hindsight/.pg0 \
  images.hindsight.ai/hindsight:latest
pip install hindsight-client -U
```

## Coût et pièges
Chaque `retain` appelle un LLM : facture à ta charge, sauf modèle local (ollama, lmstudio). Des abonnements existants peuvent servir. Hindsight Cloud est facturé à l'usage. Les benchmarks sont publiés par l'éditeur, avec une reproduction annoncée par des tiers.

## Ce que ce n'est pas
Pas un simple historique de conversation. Le README admet que c'est exagéré pour des workflows simples n8n.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À adopter pour un projet d'agents avec mémoire longue : déploiement Docker simple, MIT, clients multi-langages ; mesure d'abord le coût en appels LLM.

