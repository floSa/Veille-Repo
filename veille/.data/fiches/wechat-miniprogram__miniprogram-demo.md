---
schema: 1
depot: wechat-miniprogram/miniprogram-demo
source_readme_sha: 993ff8d43b021e06
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [Node, compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# wechat-miniprogram/miniprogram-demo

> **Le code d'exemple officiel des mini-programmes WeChat**, pour développeurs de cette plateforme.

## Le problème
La documentation seule ne montre pas comment assembler API, composants et fonctions cloud d'un mini-programme.
Il faut du code qui tourne.

## Ce que ça fait vraiment
`app.json` déclare les pages réparties en sous-paquets : API, composants, XR, extensions, chat.
Certaines démos appellent des fonctions cloud (`cloudfunctions`).
Une démo d'agent couvre une commande de café : recherche, choix d'options, paiement, avec cartes d'autorisation.

## Comment c'est branché
```mermaid
flowchart TD
  appjs["miniprogram/app.js"] --> appjson["miniprogram/app.json"]
  appjson --> api["packageAPI"]
  appjson --> comp["packageComponent"]
  appjson --> xr["packageXRFrame"]
  api --> login["cloudfunctions/login"]
  gulp["gulpfile.js"] --> appjs
```

## Essayer
```bash
npm run init
npm install
npm run lint
```

## Coût et pièges
Demande les outils développeur WeChat (puis « construire npm ») et le client 6.7.2 ou plus ; les démos cloud exigent un environnement à configurer.

## Ce que ce n'est pas
Ce n'est pas un framework ni un gabarit d'application.
Sans intérêt hors de l'écosystème WeChat ; la documentation est en chinois.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, sauf si tu dois publier un service sur WeChat : sinon rien n'est transposable à un travail data.

