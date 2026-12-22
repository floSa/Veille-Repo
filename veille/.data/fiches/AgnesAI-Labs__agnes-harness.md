---
schema: 1
depot: AgnesAI-Labs/agnes-harness
source_readme_sha: 9bdbc64b126f809e
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [Node, clé d'API]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# AgnesAI-Labs/agnes-harness

> **Harnais d'agents métier** à plugins, pour équipes déployant de l'IA chez des clients.

## Le problème
Chaque déploiement d'agent diffère par les systèmes, les approbations et les écrans, et finit forké.

## Ce que ça fait vraiment
Outils, boucles, adaptateurs de modèles, panneaux et Skills sont des plugins. Sessions persistantes partagées entre Web, CLI et SDK, approbation des commandes, trace des appels, mise à jour sans casser les sessions.

## Comment c'est branché
```mermaid
flowchart TD
  E["agnes.mjs"] --> CLI["packages/cli"]
  CLI --> H["packages/host"]
  W["packages/web"] --> H
  H --> C["packages/core"]
  C --> B["packages/base"]
  T["templates"] --> H
```

## Essayer
```bash
mise trust
mise install
mise exec -- node tools/toolchain/run.mjs install --frozen-lockfile
mise exec -- node tools/toolchain/run.mjs --filter @agnes/cli build:local
mise exec -- node agnes.mjs serve
```

## Coût et pièges
Node 24.10 ou plus, compilation depuis les sources, appels modèles facturables. Les plugins backend s'exécutent sans bac à sable.

## Ce que ce n'est pas
Pas prêt pour la production ni un service hébergé. Le protocole de périphériques MHS est encore en intégration.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : les idées de sessions figées et d'approbations traçables sont intéressantes, mais c'est une pré-alpha.

