---
schema: 1
depot: block/buzz-app
source_readme_sha: 34f789cb49023109
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer, clé d'API]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# block/buzz-app

> **Messagerie d'équipe de bureau où des agents IA locaux répondent dans les conversations.**

## Le problème
Les agents de code vivent dans un terminal isolé de l'équipe.
Leurs échanges ne sont pas partagés avec les discussions.

## Ce que ça fait vraiment
Canaux et messages directs, avec des agents Claude, Codex, Goose ou Pi lancés sur ta machine.
Les agents peuvent exécuter des commandes et modifier des fichiers dans `~/.buzz`.
Extensible par plugins ; une ligne de commande `buzz` est fournie. L'identité est une clé privée stockée dans le trousseau.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/main.tsx"] --> FEAT["src/features/"]
  PLUG["src/plugins/"] --> FEAT
  FEAT --> TAURI["src-tauri/src/"]
  TAURI --> AGENT["crates/agent-controller"]
  TAURI --> PM["crates/plugin-manager"]
  TAURI --> CRED["crates/credential-store"]
```

## Essayer
```bash
git clone https://github.com/block/buzz-app.git
cd buzz-app
bin/just desktop
```

## Coût et pièges
Les agents demandent un compte Claude ou OpenAI, ou une clé de fournisseur. La clé d'identité n'est pas sauvegardée : la copier, sinon elle est perdue. L'installeur Windows n'est pas signé.

## Ce que ce n'est pas
Version bêta sans canal stable : les builds viennent de `main` et une mise à jour peut casser les plugins.
Claude et Codex ne marchent pas sous Windows. Les agents ne tournent que lorsque Buzz est ouvert.

## Alternatives
block/buzz : la version 0.X, encore disponible et maintenue.

## Pour toi
À surveiller : le partage d'agents dans une discussion d'équipe est intéressant pour un AI engineer, mais l'API et les builds bougent trop vite.

