---
schema: 1
depot: lukilabs/craft-agents-oss
source_readme_sha: fbc903c4289089df
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# lukilabs/craft-agents-oss

> **Une application de bureau pour piloter des agents IA** en sessions multiples, connectés à des API et serveurs MCP.

## Le problème
Travailler avec plusieurs agents en terminal rend le suivi des sessions et le branchement d'outils pénibles.
La configuration MCP à la main est fastidieuse.

## Ce que ça fait vraiment
Interface Electron avec boîte de réception de sessions, statuts, diff multi-fichiers et trois niveaux de permissions.
S'appuie sur le Claude Agent SDK et le Pi SDK ; se connecte à des serveurs MCP, API REST et fichiers locaux.
Peut tourner en serveur distant avec client léger, et propose une CLI pour scripts et CI.
Des automatisations créent des sessions sur événement ou planification.

## Comment c'est branché
```mermaid
flowchart TD
  el["apps/electron"] --> ui["packages/ui"]
  el --> sh["packages/shared"]
  cli["apps/cli"] --> sc["packages/server-core"]
  sc --> sh
  sc --> st["packages/session-tools-core"]
  sc --> pi["packages/pi-agent-server"]
```

## Essayer
```bash
git clone https://github.com/craft-ai-agents/craft-agents-oss.git
cd craft-agents-oss
bun install
bun run electron:start
```

## Coût et pièges
Clé ou abonnement fournisseur à ta charge ; Ollama fonctionne sans clé. Les connexions Google exigent de créer ses propres identifiants OAuth.
Le mode `allow-all` approuve tout, et c'est le défaut de la commande `run`.

## Ce que ce n'est pas
Ce n'est pas un modèle ni un framework d'agents à intégrer dans ton code.
« Craft » est une marque déposée : le fork ne reprend pas le nom.

## Alternatives
Aucune alternative directe nommée dans le README ; il cite Claude Code comme expérience de référence.

## Pour toi
À surveiller : essai pertinent si tu jongles avec plusieurs agents et sources, mais 552 issues ouvertes invitent à la prudence.

