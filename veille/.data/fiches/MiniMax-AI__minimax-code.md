---
schema: 1
depot: MiniMax-AI/minimax-code
source_readme_sha: a85c3a8e00103f0e
ecrite_le: 2026-12-19
nature: outil
deploiement: npm
prerequis: [Node, clé d'API, compte à créer]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# MiniMax-AI/minimax-code

> Agent de code en terminal (`mcode`) avec SDK et serveur ACP, utilisable avec MiniMax ou ta propre clé OpenAI, Anthropic, Gemini.

## Le problème
Les agents de code relisent un contexte qui grossit à chaque tour et facturent de plus en plus de jetons.

## Ce que ça fait vraiment
Une interface terminale, un mode CI sans écran (`mcode exec`, `exec review`), des SDK TypeScript et Python, un serveur ACP pour Zed, JetBrains, Neovim. Les appels d'outils passent par du JavaScript dans un QuickJS WebAssembly (`run_code`) pour regrouper lectures et recherches, avec compaction de contexte. Sous-agents, tâches de fond jusqu'à 24 h, MCP avec OAuth, plugins, hooks, bac à sable OS. Un coordinateur « Bunny » en préversion, désactivé par défaut en production. Le rapport technique annonce 57 % de jetons en moins que Claude Code à qualité égale.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[TUI exec ACP] --> B[CliService]
  B --> C[local-runtime-v2]
  C --> D[harness agent-core]
  D --> E[Fournisseurs de modèles]
  D --> F[Outils sandbox run_code]
  C --> G[Bunny SQLite]
```

## Essayer
```bash
curl -fsSL https://filecdn.minimax.chat/public/install.sh | bash
mcode login --region global
mcode "Find a failing test, fix the implementation, and run the relevant tests."
mcode exec review --cwd /path/to/repo -o review-report.md
```

## Coût et pièges
Compte MiniMax avec crédits (Token Plan) ou clé d'API d'un fournisseur ; les appels de modèle peuvent être facturés. Node 22.19+ pour npm. Installeur en `curl | bash`. 253 issues ouvertes.

## Ce que ce n'est pas
Pas un modèle : c'est le harnais. Le chiffre de 57 % vient du rapport de l'éditeur sur 230 tâches, non reproduit ici.

## Alternatives
Claude Code, cité dans le README comme référence de qualité : plus répandu, mais le rapport annonce un coût en jetons presque double.

## Pour toi
À surveiller : le SDK Python et le mode `exec` en CI sont exploitables pour de l'automatisation, et la compaction de contexte mérite d'être lue, mais à valider sur tes propres dépôts.

