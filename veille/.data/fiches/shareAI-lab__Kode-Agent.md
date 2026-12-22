---
schema: 1
depot: shareAI-lab/Kode-Agent
source_readme_sha: e1cad6024c1d3f51
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# shareAI-lab/Kode-Agent

> **Agent de code en terminal** multi-modèles, au README identique à celui de Kode-cli.

## Le problème
Un assistant de code limité à un seul modèle ne permet pas d'arbitrer entre coût et capacité.

## Ce que ça fait vraiment
Édite le code, exécute des commandes et délègue à des sous-agents avec un modèle par rôle.
Prend en charge MCP, skills, plugins et mode ACP.
L'arborescence est la même que Kode-cli.

## Comment c'est branché
```mermaid
flowchart TD
  cli["apps/cli"] --> core["packages/core"]
  server["apps/server"] --> core
  core --> tools["packages/tools"]
  core --> config["packages/config"]
  build["scripts/build-binary.mjs"] --> cli
  sec["scripts/seccomp"] --> rt["packages/runtime"]
```

## Essayer
```bash
npm install -g @shareai-lab/kode
kode --safe
kode models list
```

## Coût et pièges
Mode « YOLO » par défaut, sans vérification de permissions. Clé d'API d'un fournisseur à ta charge.

## Ce que ce n'est pas
Ce n'est pas un projet distinct à évaluer : le README et les liens pointent vers Kode-CLI.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : doublon apparent de Kode-cli, une seule fiche suffit à suivre.

