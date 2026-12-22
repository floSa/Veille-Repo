---
schema: 1
depot: http-party/node-http-proxy
source_readme_sha: 700d84a730fbfd21
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# http-party/node-http-proxy

> **Bibliothèque de proxy** HTTP et WebSocket programmable pour Node.

## Le problème
Relayer des requêtes et des WebSockets à la main en Node est source d'erreurs.

## Ce que ça fait vraiment
Crée un proxy avec `web` et `ws`, réécrit en-têtes, cookies et redirections, gère HTTPS.
Des événements permettent d'intercepter requêtes et réponses.
Sert à bâtir des proxys inverses ou des répartiteurs.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["index.js"] --> HI["http-proxy/index.js"]
  HI --> WI["web-incoming.js"]
  HI --> WO["web-outgoing.js"]
  HI --> WS["ws-incoming.js"]
  WI --> CM["common.js"]
```

## Essayer
```bash
npm install http-proxy --save
```

## Coût et pièges
Node. Les erreurs sont à écouter et traiter soi-même. Plus de 600 issues ouvertes.

## Ce que ce n'est pas
Pas un serveur proxy prêt à configurer.
Pas de gestion d'erreur automatique des messages relayés.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : brique Node, à laquelle tu préféreras l'outillage Python ou un proxy déjà fait.

