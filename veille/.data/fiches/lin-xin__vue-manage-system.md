---
schema: 1
depot: lin-xin/vue-manage-system
source_readme_sha: e05046989d770bb5
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# lin-xin/vue-manage-system

> **Modèle de back-office** Vue 3 et Element Plus, pour développeurs livrant vite des interfaces.

## Le problème
Chaque interface d'administration redemande connexion, menus, tableaux, graphiques et droits.

## Ce que ça fait vraiment
Fournit login, tableau de bord, formulaires, graphiques, éditeurs, recadrage d'images, permissions, menus à trois niveaux et thèmes. Les données viennent de maquettes JSON. Documentation en chinois, avec une version anglaise.

## Comment c'est branché
```mermaid
flowchart TD
  MN["src/main.ts"] --> RT["router/index.ts"]
  RT --> VW["views/dashboard.vue"]
  RT --> SY["views/system/user.vue"]
  PM["store/permiss.ts"] --> SD["sidebar.vue"]
  SY --> API["src/api/index.ts"]
  API --> RQ["utils/request.ts"]
  RQ --> MK["public/mock/user.json"]
```

## Essayer
```bash
git clone https://github.com/lin-xin/vue-manage-system.git
cd vue-manage-system
npm install
npm run dev
```

## Coût et pièges
Gratuit sous MIT. Node 14.18+ requis. Dernier commit en août 2024.

## Ce que ce n'est pas
Pas de back-end : les données sont factices et l'authentification reste à brancher.

## Alternatives
- tsrpc-manage-system : version avec fonctions côté serveur.

## Pour toi
À ignorer, car c'est un gabarit front figé sans rapport avec la data, et Streamlit couvre mieux un prototype.

