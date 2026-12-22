---
schema: 1
depot: simple-login/browser-extension
source_readme_sha: 1b281f9e1f358193
ecrite_le: 2026-12-22
nature: extension
deploiement: rien à installer
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS, dernier commit ancien]
verdict: ignorer
---

# simple-login/browser-extension

> **Extension navigateur** créant des alias e-mail SimpleLogin, pour protéger son adresse réelle.

## Le problème
Donner son adresse réelle à chaque site expose au spam et au pistage.

## Ce que ça fait vraiment
Crée des alias depuis une popup Vue ou un menu contextuel.
Le script de fond, le script de contenu et la popup passent par `APIService.js` pour joindre l'API.
Disponible pour Chrome, Firefox et Edge.

## Comment c'est branché
```mermaid
flowchart TD
  A["manifest.json"] --> B["background/index.js"]
  A --> C["content_script/input_tools.js"]
  A --> D["popup/popup.js"]
  B --> E["create-alias.js"]
  D --> F["Main.vue"]
  F --> G["APIService.js"]
```

## Essayer
```bash
npm install
npm run build
npm run build-zip
```

## Coût et pièges
Compte SimpleLogin requis. La tarification freemium n'est pas décrite dans le README.
Un contournement `NODE_OPTIONS=--openssl-legacy-provider` peut être nécessaire.

## Ce que ce n'est pas
Ce n'est pas un serveur de messagerie : sans le service, l'extension est inutile.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour la veille métier, car c'est un outil de vie privée personnel et non un sujet data.

