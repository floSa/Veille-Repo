---
schema: 1
depot: e2e-inc/e2e
source_readme_sha: 450de8839392b901
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: npm
prerequis: [Node, clé d'API]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: entreprise
alertes: [télémétrie]
verdict: surveiller
---

# e2e-inc/e2e

> Framework de tests de bout en bout web et mobile où un agent atteint un objectif décrit en langage naturel.

## Le problème
Les tests d'interface cassent à chaque changement de sélecteur, et l'écriture des scénarios est longue.

## Ce que ça fait vraiment
Un test décrit un but (`agent.act`), puis le vérifie avec des locators et assertions classiques. Les actions d'un `act` sont enregistrées dans `.e2e/cache/` et rejouées en CI sans appel au modèle, avec `--strict-cache`. Web via Chromium en CDP, Firefox et WebKit via Playwright, mobile par simulateurs. Serveur MCP (`npx e2e mcp`) pour piloter l'appli depuis un agent de code. Abonnements Claude Code, Codex ou Copilot utilisables sans clé séparée.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  T["tests/*.e2e.ts"] --> RUN["e2e SDK et runner"]
  RUN --> AG["agent.act"]
  AG --> CACHE[".e2e/cache"]
  RUN --> WEB["@e2e-dev/web"]
  RUN --> MOB["@e2e-dev/mobile"]
  MCP["npx e2e mcp"] --> RUN
```

## Essayer
```bash
npx e2e init
npx e2e run --strict-cache
npx e2e mcp
```

## Coût et pièges
`agent.assert`, `agent.waitFor` et `agent.extract` appellent le modèle à chaque exécution avec l'agent intégré. Télémétrie anonyme (désactivable avec `npx e2e telemetry disable`). APIs encore instables avant la 1.0. Fournisseurs de navigateurs hébergés possiblement payants.

## Ce que ce n'est pas
Pas déterministe par défaut : sans rejeu du cache, les étapes d'agent dépendent d'un modèle. Pas un outil de test de modèles.

## Alternatives
- Playwright : il fait tourner Firefox et WebKit pour ce projet, il n'est donc pas un remplaçant direct mais la base d'une partie du moteur.

## Pour toi
À surveiller : intéressant pour tester des interfaces d'applications IA ; attends la 1.0 avant de bâtir une CI critique dessus.

