---
schema: 1
depot: MoonshotAI/kimi-code
source_readme_sha: 50ea102c7003c746
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [compte à créer, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# MoonshotAI/kimi-code

> **Agent de code en terminal de Moonshot AI, branché sur Kimi ou d'autres fournisseurs.**

## Le problème
Déléguer lecture, modification de code et commandes à un modèle demande un agent outillé en terminal.

## Ce que ça fait vraiment
Lit et édite le code, lance des commandes, cherche sur le web, accepte des vidéos, configure des serveurs MCP, installe des greffons, délègue à des sous-agents, exécute des hooks et s'intègre aux éditeurs via ACP.

## Comment c'est branché
```mermaid
flowchart TD
  cli["apps/kimi-code"] --> core["packages/agent-core-v2"]
  desk["apps/desktop"] --> client["packages/app-client"]
  vs["apps/vscode"] --> client
  client --> server["packages/kap-server"]
  server --> core
  e2e["tests/e2e"] --> cli
```

## Essayer
```bash
curl -fsSL https://code.kimi.com/kimi-code/install.sh | bash
kimi --version
cd your-project
kimi
```

## Coût et pièges
Compte Kimi Code ou clé Moonshot au premier lancement ; ton code part chez le fournisseur choisi. L'installeur s'exécute depuis le réseau. Développement : Node 24.15. 1 792 issues ouvertes.

## Ce que ce n'est pas
Pas un modèle local. Dépôt récent, créé en mai 2026.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : intéressant à comparer à ton agent actuel, surtout pour les hooks et ACP, après examen de la politique de données.

