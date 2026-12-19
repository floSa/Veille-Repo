---
schema: 1
depot: Prism-Shadow/penguin-harness
source_readme_sha: 66853b98fb7f6ca5
ecrite_le: 2026-12-19
nature: app
deploiement: npm
prerequis: [Node, clé d'API]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# Prism-Shadow/penguin-harness

> Plateforme d'agents qui partage jetons et mémoire entre applications d'agents et les améliore seule via des algorithmes RSI.

## Le problème
Chaque agent est bricolé à part, avec sa mémoire, ses clés et son coût. L'améliorer demande de réécrire prompts, skills et outils à la main.

## Ce que ça fait vraiment
Une appli de bureau, une appli web, une CLI et un SDK sur une même base. Centre d'applications créées à partir d'une phrase, marché de plugins, navigation et usage d'ordinateur par les agents, mémoire consultable, coffre pour les clés, bac à sable, tâches planifiées, bots Feishu/Telegram/QQ/WeChat, centre de coûts par modèle. Un atelier d'auto-évolution (OPRO, APE, ACE, plus de vingt algorithmes) garde une version seulement si son score monte sur un benchmark.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[Appli bureau Web CLI SDK] --> B[penguin-core]
  B --> C[Agents et applications]
  B --> D[Mémoire et Vault]
  B --> E[Modèles 1000+ providers]
  C --> F[Atelier auto-évolution]
  B --> G[Sandbox outils MCP]
```

## Essayer
```bash
npm install -g @prismshadow/penguin-cli
penguin web
penguin chat
penguin run -m "Analyze data.csv and summarize quarterly sales"
```

## Coût et pièges
Modèles et jetons à ta charge ; ajouter un modèle dans la page Models. Node 24 pour npm. Les installeurs sont des `curl | sh`. Le dépôt a 190 issues ouvertes et cinq mois d'existence.

## Ce que ce n'est pas
Les ratios de coût (1/70 de Claude Code, 1/58 de Codex) sont ceux de l'auteur : aucun protocole n'est donné dans le README. Les « moins de 2 dollars » pour régler un agent sont une promesse non vérifiée ici.

## Alternatives
Claude Code et OpenAI Codex, cités comme références de comparaison de coût : plus établis, sans l'auto-évolution.

## Pour toi
À surveiller : l'atelier d'auto-évolution sur benchmarks touche directement l'évaluation d'agents, mais il faut reproduire les mesures de coût avant de le croire.

