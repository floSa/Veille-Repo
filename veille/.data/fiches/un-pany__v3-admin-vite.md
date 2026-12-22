---
schema: 1
depot: un-pany/v3-admin-vite
source_readme_sha: 663d79c468274ef6
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# un-pany/v3-admin-vite

> **Un gabarit de back-office Vue 3** avec Element Plus, pour développeurs d'interfaces d'administration.

## Le problème
Chaque back-office recommence connexion, permissions, mises en page et routage.

## Ce que ça fait vraiment
Fournit authentification de démonstration, permissions par page et par bouton, routes pilotées par le serveur.
Plusieurs thèmes et mises en page, adaptation mobile.
S'appuie sur Vite, TypeScript, Pinia, Axios et UnoCSS.

## Comment c'est branché
```mermaid
flowchart TD
  router["src/router"] --> pages["src/pages"]
  pages --> http["src/http/axios.ts"]
  http --> api["src/common/apis"]
  pages --> store["src/pinia/stores"]
  app["src/App.vue"] --> layouts["src/layouts"]
  app --> plugins["src/plugins"]
```

## Essayer
```bash
git clone https://github.com/un-pany/v3-admin-vite.git
cd v3-admin-vite
pnpm i
pnpm dev
```

## Coût et pièges
Gratuit ; Node 20.19 ou 22.12 au minimum et pnpm 10. Des prestations payantes sont proposées ; la version 4 n'est plus maintenue.

## Ce que ce n'est pas
Ce n'est pas un backend : les droits réels doivent être vérifiés côté serveur.

## Alternatives
- MobVue : gabarit du même auteur pour des applications web mobiles.
- v3-electron-vite : version bureau Electron.

## Pour toi
À ignorer, sauf besoin d'une console d'administration Vue autour d'un service de modèles.

