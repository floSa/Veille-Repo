---
schema: 1
depot: bdfinst/agentic-dev-team
source_readme_sha: d3d3e7fa48ef8611
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# bdfinst/agentic-dev-team

> **Trois plugins Claude Code : équipe d'agents, audit de sécurité et outillage de plugins.**

## Le problème
Un assistant de code seul saute la spécification, les tests et la relecture.

## Ce que ça fait vraiment
`dev-team` enchaîne `/specs`, `/plan`, `/build`, `/pr` avec validation humaine entre les étapes.
Un hook bloque chaque commit tant que `/code-review` n'est pas passé sur les fichiers indexés.
`security-assessment` lance les outils SAST puis des agents qui filtrent les faux positifs.
`marketplace-dev` génère et audite des plugins.

## Comment c'est branché
```mermaid
flowchart TD
  MP[".claude-plugin/marketplace.json"] --> DT["plugins/dev-team"]
  MP --> SA["plugins/security-assessment"]
  MP --> MD["plugins/marketplace-dev"]
  DT --> SA
  EV["evals/"] --> SC["scripts/"]
  TS["tests/"] --> DT
```

## Essayer
```bash
claude plugin marketplace add bdfinst/agentic-dev-team
claude plugin install dev-team@bfinster
```

## Coût et pièges
Claude Code requis, avec `jq` et `gh` ; la revue multi-agents consomme des jetons à ta charge.
Le volet sécurité demande Python 3.10 et plusieurs outils SAST.

## Ce que ce n'est pas
Le blocage du commit n'est pas infranchissable : `git commit --no-verify` le contourne.
La détection de sécurité repose sur des outils tiers ; les agents ne font que juger.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À surveiller : la porte de revue avant commit et les évaluations d'agents valent d'être étudiées pour tes propres plugins.

