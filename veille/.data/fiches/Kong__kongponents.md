---
schema: 1
depot: Kong/kongponents
source_readme_sha: a96a455b1a85eb8b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# Kong/kongponents

> **Composants d'interface Vue de Kong, réutilisables dans d'autres applications web.**

## Le problème
Recoder boutons et tableaux à chaque application crée des incohérences.

## Ce que ça fait vraiment
Composants Vue avec thème et types, documentés par VitePress.
Un serveur MCP, un module Nuxt et un CLI les exposent aussi.

## Comment c'est branché
```mermaid
flowchart TD
  I["components/index.ts"] --> B["KButton.vue"]
  I --> T["KTableView.vue"]
  B --> TH["defineKongponentsTheme.ts"]
  MC["mcp/server.ts"] --> D["docs/components"]
  N["nuxt/index.ts"] --> I
  C["cli/index.ts"] --> I
```

## Essayer
```bash
pnpm commit
```
C'est la commande de contribution ; l'installation est décrite dans la documentation externe.

## Coût et pièges
Gratuit (Apache-2.0). Demande un projet Vue.
Pensées d'abord pour les besoins de Kong.

## Ce que ce n'est pas
Pas lié à la passerelle Kong à l'exécution.
Inutile hors de Vue.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : composants front, à moins de construire une interface Vue ; le serveur MCP de documentation est une idée à noter.

