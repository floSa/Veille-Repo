---
schema: 1
depot: apache/shenyu
source_readme_sha: 8a71182bb92c7d99
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# apache/shenyu

> **Passerelle d'API en Java à greffons, pour équipes exploitant des microservices et services IA.**

## Le problème
Router, sécuriser et limiter des services hétérogènes dans chaque application duplique le travail.
Les appels aux modèles échappent au contrôle des coûts.

## Ce que ça fait vraiment
Traite chaque requête par une chaîne de greffons : routage HTTP, Dubbo, gRPC, WebSocket, authentification, limitation.
Une console Admin distribue la configuration aux répliques.
Volet IA : proxy de modèles, limite de jetons, filtrage de mots sensibles, serveur MCP.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["shenyu-client"] --> REG["shenyu-register-center"]
  REG --> ADM["shenyu-admin"]
  ADM --> SYNC["shenyu-sync-data-center"]
  SYNC --> WEB["shenyu-web"]
  WEB --> PLG["shenyu-plugin"]
  K8S["shenyu-kubernetes-controller"] --> ADM
```

## Essayer
```bash
docker network create shenyu
docker run -d --name shenyu-demo --network shenyu nginx:stable-alpine
curl -fsS http://localhost:9095/actuator/health
curl -i http://localhost:9195/index.html
```

## Coût et pièges
Base H2 en mémoire par défaut : configurer une base persistante en production.
Secrets à générer (JWT, jeton WebSocket, clé locale).

## Ce que ce n'est pas
Pas un service géré ni une passerelle légère.
Plusieurs fonctions sortent du cœur vers le dépôt de greffons ou sont dépréciées (Apollo, Hystrix).

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller pour centraliser des appels LLM avec quotas si ton équipe connaît Java ; sinon l'exploitation pèse lourd.

