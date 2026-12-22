---
schema: 1
depot: huilang-me/CF-Server-Monitor
source_readme_sha: deb54d5f55f74267
ecrite_le: 2026-12-22
nature: service
deploiement: SaaS
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS, mainteneur unique]
verdict: surveiller
---

# huilang-me/CF-Server-Monitor

> **Tableau de bord de supervision de serveurs hébergé sur Cloudflare Workers et D1.**

## Le problème
Superviser quelques machines ne justifie pas un serveur de métriques à maintenir.
Les sondes avec commande à distance élargissent l'attaque possible.

## Ce que ça fait vraiment
Des agents envoient CPU, GPU, mémoire, disque et réseau à un Worker.
Les données vont dans D1 et sont diffusées en direct par WebSocket.
Alertes hors ligne et de charge (Telegram, SMTP, webhook) ; aucune commande à distance.

## Comment c'est branché
```mermaid
flowchart TD
  ag["Agent"] --> idx["src/index.js"]
  idx --> upd["handlers/update.js"]
  upd --> db["D1"]
  upd --> do["MetricsBroadcaster.js"]
  upd --> notif["notification.js"]
  do --> front["Dashboard.vue"]
```

## Essayer
```bash
npm install
npx wrangler d1 create server-monitor-db
npm run dev
npm run deploy
```

## Coût et pièges
Comptes Cloudflare et GitHub ; environ 60 serveurs à 60 secondes dans l'offre gratuite, selon l'auteur.
Changer le mot de passe par défaut, qui est `API_SECRET`.

## Ce que ce n'est pas
Ce n'est pas un outil d'administration à distance.
L'historique graphique est limité à 7 jours.

## Alternatives
- CF-Server-Monitor-Pro : cité dans les remerciements, sans comparaison.

## Pour toi
À surveiller : solution légère pour garder un œil sur la charge GPU de quelques machines, mais jeune et portée par une personne.

