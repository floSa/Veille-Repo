---
schema: 1
depot: youlaitech/vue3-element-admin
source_readme_sha: fb5de90aa6c5c5f2
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# youlaitech/vue3-element-admin

> **Gabarit de console d'administration** Vue 3, TypeScript et Element Plus, documenté en chinois.

## Le problème
Chaque back-office refait droits, routes dynamiques, mise en page et CRUD.
C'est du travail répétitif avant la première fonction métier.

## Ce que ça fait vraiment
Routes et boutons filtrés selon les rôles, multi-tenant, i18n, mode sombre, générateur de code.
Les vues appellent `src/api` via `request.ts`, qui rafraîchit le jeton.
Des mocks permettent de travailler sans serveur ; neuf backends compatibles existent à part.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.ts"] --> G["router/guards.ts"]
  G --> P["stores/permission.ts"]
  P --> L["BaseLayout.vue"]
  L --> V["views/system/user"]
  V --> A["src/api"]
  A --> R["utils/request.ts"]
  K["mock/"] -.-> R
```

## Essayer
```bash
git clone https://gitee.com/youlaiorg/vue3-element-admin.git
cd vue3-element-admin
npm install --global pnpm@10.34.5
pnpm install
pnpm run dev
```

## Coût et pièges
Node 24 et pnpm 10.34.5 sont imposés.
Par défaut le front parle à une API en ligne : activer `VITE_MOCK_ENABLED` ou pointer son backend.

## Ce que ce n'est pas
Ce n'est pas un backend : il faut en déployer un.
La documentation est en chinois ; les identifiants de démonstration doivent être changés.

## Alternatives
- vue3-element-template : version allégée.
- vue3-naiveui-admin : même idée avec Naive UI.

## Pour toi
À surveiller comme base d'un back-office autour d'un service de modèles, si tu acceptes la documentation en chinois.

