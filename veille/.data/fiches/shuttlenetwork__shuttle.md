---
schema: 1
depot: shuttlenetwork/shuttle
source_readme_sha: 19056a22b03167b8
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# shuttlenetwork/shuttle

> **Site de proxy web avec service workers, hébergé sur un serveur Node.js.**

## Le problème
Accéder à des sites via un relais depuis le navigateur.
Le README ne formule pas le besoin.

## Ce que ça fait vraiment
Sert des pages EJS et enregistre un service worker Ultraviolet ou Dynamic qui relaie les requêtes.

## Comment c'est branché
```mermaid
flowchart TD
  I["index.js"] --> L["views/layout.ejs"]
  L --> H["views/index.ejs"]
  L --> S["views/settings.ejs"]
  H --> U["uv.sw-handler.js"]
  S --> D["dynamic.config.js"]
  D --> W["dynamic.sw-handler.js"]
```

## Essayer
```bash
git clone https://github.com/shuttlenetwork/shuttle.git
cd shuttle
npm install
npm start
```

## Coût et pièges
Gratuit (GPL-3.0). Certains hébergeurs interdisent les proxys ; les vues incluent de la publicité.
Aucun push depuis plus d'un an.

## Ce que ce n'est pas
Pas un VPN ni une garantie d'anonymat.
La documentation est presque vide.

## Alternatives
- Shuttle Lite : la version recommandée par le README pour les hébergeurs qui bannissent les proxys.

## Pour toi
Ignorer : proxy web peu documenté, inactif et sans usage data ou IA.

