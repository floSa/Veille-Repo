---
schema: 1
depot: shareAI-lab/Kode-cli
source_readme_sha: e1cad6024c1d3f51
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# shareAI-lab/Kode-cli

> **Agent de code en terminal** multi-modèles, compatible AGENTS.md et fichiers `.claude`.

## Le problème
Les assistants liés à un seul modèle empêchent de répartir les tâches selon le coût et la force de chacun.

## Ce que ça fait vraiment
Lit le dépôt, édite des fichiers, lance des commandes, délègue à des sous-agents.
Des pointeurs de modèles distincts pour principal, sous-tâches, compaction et rapide.
Serveurs MCP, skills, plugins, mode ACP.

## Comment c'est branché
```mermaid
flowchart TD
  cli["apps/cli"] --> core["packages/core"]
  web["apps/web"] --> server["apps/server"]
  server --> core
  core --> tools["packages/tools"]
  core --> skills["packages/builtin-skills"]
  core --> config["packages/config"]
  cli --> rt["packages/runtime"]
```

## Essayer
```bash
npm install -g @shareai-lab/kode
kode --safe
kode -p "explain this function" path/to/file.js
```

## Coût et pièges
Par défaut en mode « YOLO » : toutes les permissions sont contournées. Utiliser `--safe`. Les appels aux modèles sont à ta charge.

## Ce que ce n'est pas
Le bac à sable n'est actif qu'en mode sûr ou via variable d'environnement, sous Linux avec `bwrap`.
Ce n'est pas un modèle : il en faut un accessible par API.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller pour le routage multi-modèles ; le défaut sans permissions interdit de le lancer sur un projet sensible.

