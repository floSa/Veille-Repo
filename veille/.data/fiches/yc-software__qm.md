---
schema: 1
depot: yc-software/qm
source_readme_sha: f61b8db3a7380bf3
ecrite_le: 2026-12-19
nature: service
deploiement: docker
prerequis: [Docker, clé d'API, Node]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# yc-software/qm

> Plateforme d'agents multi-utilisateurs pour Slack et le web, auto-hébergée avec ses propres clés de modèle.

## Le problème
Les agents hébergés par des éditeurs tournent chez eux ; une équipe veut des agents toujours actifs dans son propre cloud, isolés par personne et canal.

## Ce que ça fait vraiment
Un noyau headless en TypeScript (Node, Fastify) stocke sessions, mémoire et file d'attente dans Postgres. La boucle d'agent s'appuie sur Pi, avec un bac à sable isolé par périmètre pour exécuter des commandes. Surfaces Slack et web, crons, webhooks, applications internes publiées par les agents, compétences partagées, connecteurs MCP. Postures de sécurité Strict, Auto ou Dangerous.

## Comment c'est branché
```mermaid
flowchart LR
  DB[("Postgres")] <--> API["API, identité, politique, planificateur"]
  API <--> LOOP["Boucle d'agent Pi"]
  LOOP <--> SBX["Bac à sable par périmètre"]
  API --> WEB["Interface web Lit"]
  API --> SLK["Plugin Slack"]
```

## Essayer
```bash
npm exec --yes --package=@yc-software/qm@latest -- qm init . --org acme --target docker
npm install
npm exec qm -- check
npm exec qm -- setup
npm exec qm -- up
npm exec qm -- admin-login
```

## Coût et pièges
Node 24.22.1 ou plus, Docker, clé de fournisseur (Anthropic par défaut, OpenAI ou OpenRouter), ou modèle local via Ollama. Les fournisseurs de modèle reçoivent les prompts. Plus de 1 400 issues ouvertes.

## Ce que ce n'est pas
Le README le dit : logiciel précoce et expérimental ; l'isolation n'est pas une garantie formelle ni une frontière multi-locataire publique durcie. Pas un agent personnel.

## Alternatives
Aucune alternative nommée dans le README (il se compare à des agents hébergés par des éditeurs).

## Pour toi
À surveiller : pertinent pour un déploiement d'agents d'équipe auto-hébergé, mais jeune et expérimental ; teste avec un modèle local avant d'y mettre des données.

