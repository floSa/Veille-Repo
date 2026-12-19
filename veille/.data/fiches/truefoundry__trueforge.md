---
schema: 1
depot: truefoundry/trueforge
source_readme_sha: 8d3f2bde4e42cd33
ecrite_le: 2026-12-19
nature: outil
deploiement: npm
prerequis: [Node, clé d'API, service tiers]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# truefoundry/trueforge

> Harnais d'agents prêt à l'emploi : boucle d'exécution, outils MCP, sandbox, UI et SDK TypeScript.

## Le problème
Écrire un agent est facile, le faire tourner proprement ne l'est pas : streaming, sessions persistantes, serveurs d'outils, bac à sable, validations humaines et interface.

## Ce que ça fait vraiment
Exécute la boucle d'agent (appels de modèle, outils MCP, skills `SKILL.md`, approbations, compaction de contexte, sous-agents) et l'expose en interface de chat, API HTTP avec SDK TypeScript, et UI intégrable. Mode local (un processus, SQLite) ou hébergé (Postgres et Redis, Docker Compose, Helm, Railway). Le sandbox passe aujourd'hui par Daytona.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  UI["Chat UI / UI SDK"] --> API["API HTTP + SDK TypeScript"]
  API --> H["Harnais TrueForge"]
  H --> M["Fournisseurs de modèles"]
  H --> T["Serveurs MCP + skills"]
  H --> SB["Sandbox (Daytona)"]
  H --> DB[("SQLite ou Postgres + Redis")]
```

## Essayer
```bash
npx @truefoundry/trueforge@latest
```

## Coût et pièges
Clé d'un fournisseur de modèle à ta charge. Le sandbox suppose un compte Daytona. Le mode local n'a pas de login : localhost uniquement, jamais exposé.

## Ce que ce n'est pas
Pas un framework de prompts : c'est un serveur complet. Le benchmark contre Claude Managed Agents et deepagents est publié par l'éditeur, pas vérifié ici.

## Alternatives
deepagents et Claude Managed Agents : cités comme termes de comparaison dans le README, sans plus de détail.

## Pour toi
À surveiller : utile si tu veux déployer des agents en équipe sans tout recoder, à tester après lecture de la doc hébergée.

