---
schema: 1
depot: pablodelucca/pixel-agents
source_readme_sha: 59d3182fe861b94b
ecrite_le: 2026-12-22
nature: extension
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# pablodelucca/pixel-agents

> **Bureau en pixel art qui anime tes agents Claude Code**, dans VS Code ou le navigateur.

## Le problème
Avec plusieurs agents en terminal, on ne voit pas lequel travaille ni lequel attend une autorisation.

## Ce que ça fait vraiment
Des hooks Claude envoient les événements à un serveur local qui anime un personnage par agent ; à défaut, lecture des transcripts JSONL.
Alerte sur les attentes, affiche sous-agents et équipes, éditeur de bureau.
Terminal intégré en mode autonome.

## Comment c'est branché
```mermaid
flowchart TD
  HK["claudeHookInstaller.ts"] --> HE["hookEventHandler.ts"]
  HE --> AR["agentRuntime.ts"]
  AR --> SV["server.ts"]
  SV --> WS["webSocketTransport.ts"]
  WS --> OF["officeState.ts"]
  OF --> CV["OfficeCanvas.tsx"]
```

## Essayer
```bash
cd /path/to/your/project
npx pixel-agents
```

## Coût et pièges
Claude Code et Node 20 requis. L'installation des hooks modifie `~/.claude/settings.json`.
L'URL avec jeton est un secret ; éviter `0.0.0.0` et l'option qui saute les permissions.

## Ce que ce n'est pas
Ce n'est pas encore un orchestrateur : passage de tâches et équipes sont une feuille de route.
Seul Claude Code est pris en charge aujourd'hui.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : agréable pour suivre plusieurs sessions d'agents, mais le gain reste visuel tant que l'orchestration n'existe pas.

