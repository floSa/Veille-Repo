---
schema: 1
depot: pure-admin/vue-pure-admin
source_readme_sha: bc6ff052816aa007
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# pure-admin/vue-pure-admin

> **Modèle d'interface d'administration** en Vue 3 et Element Plus, pour équipes front-end.

## Le problème
Monter un back-office demande à chaque fois navigation, droits, tableaux et graphiques. Ce modèle les fournit déjà assemblés.

## Ce que ça fait vraiment
Application monopage Vue 3, Vite, TypeScript, Pinia et Tailwindcss, avec routes, store, appels d'API, plugins (Element Plus, ECharts, i18n, vxeTable) et directives. Une version allégée est recommandée pour les vrais projets. Documentation en chinois.

## Comment c'est branché
```mermaid
flowchart TD
  I["index.html"] --> M["src/main.ts"]
  M --> R["src/router"]
  M --> S["src/store"]
  M --> P["src/plugins"]
  R --> V["src/views"]
  L["src/layout"] --> V
  A["src/api"] --> V
```

## Essayer
```bash
git clone https://github.com/pure-admin/vue-pure-admin.git
cd vue-pure-admin
pnpm install
pnpm dev
```

## Coût et pièges
Gratuit sous MIT. Nécessite Node et pnpm ; des services avancés payants semblent proposés à part (non documenté ici).

## Ce que ce n'est pas
Ce n'est pas un back-end : les données et l'authentification restent à construire. La version complète embarque beaucoup de démonstrations à retirer.

## Alternatives
Non documenté.

## Pour toi
À ignorer sauf besoin d'un back-office Vue, car un profil data prototype plus vite ses interfaces en Python.

