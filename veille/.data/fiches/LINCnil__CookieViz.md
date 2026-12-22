---
schema: 1
depot: LINCnil/CookieViz
source_readme_sha: cc96a59b6b58e8e0
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: [licence à vérifier, licence copyleft, dernier commit ancien]
verdict: ignorer
---

# LINCnil/CookieViz

> **Visualise les cookies et les échanges avec des tiers pendant ta navigation, pour le curieux.**

## Le problème
On ne voit pas à quels acteurs un site envoie des informations.
Les traceurs restent invisibles à l'usage.

## Ce que ça fait vraiment
Navigateur de bureau qui observe les requêtes vers les serveurs distants.
`analyses/` les classe dans une base et `visualization/` les dessine en graphe ou en voronoï.
Publié par le laboratoire LINC de la CNIL, interface en plusieurs langues.

## Comment c'est branché
```mermaid
flowchart TD
  UI["browser.html"] --> BR["core/browser.js"]
  BR --> VI["core/visit.js"]
  VI --> REQ["analyses/requests.mjs"]
  REQ --> DB["core/database.js"]
  DB --> GR["visualization/graph.js"]
  DB --> VO["visualization/voronoi.js"]
```

## Essayer
```bash
git clone https://github.com/LINCnil/CookieViz
npm install
npm run start
npm run dist
```

## Coût et pièges
Gratuit, avec Node et git. Aucun push depuis fin 2022 : les dépendances risquent d'être périmées.

## Ce que ce n'est pas
Ce n'est pas un bloqueur de traceurs : il les montre.
Le README annonce GPLv3, mais GitHub n'identifie pas la licence.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer en production : outil pédagogique non entretenu, éventuellement utile pour illustrer un sujet de vie privée.

