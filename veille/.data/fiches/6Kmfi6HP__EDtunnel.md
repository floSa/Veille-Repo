---
schema: 1
depot: 6Kmfi6HP/EDtunnel
source_readme_sha: 06373a4141afddee
ecrite_le: 2026-12-22
nature: service
deploiement: SaaS
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS, mainteneur unique]
verdict: ignorer
---

# 6Kmfi6HP/EDtunnel

> **Proxy VLESS et Trojan** déployé sur Cloudflare Workers ou Pages, pour particuliers.

## Le problème
Obtenir un relais réseau personnel sans louer ni administrer un serveur.

## Ce que ça fait vraiment
Construit la configuration de chaque requête depuis l'environnement et l'URL.
Sert les pages de configuration et d'abonnement, ou traite les connexions WebSocket VLESS et Trojan.
Relaie via SOCKS5, HTTP ou un VLESS sortant, avec rotation et bascule automatique.
Une variante VLESS allégée en snippet est fournie.

## Comment c'est branché
```mermaid
flowchart TD
  W["index.js"] --> R["main.js"]
  R --> H["http.js"]
  R --> S["subscription.js"]
  R --> WS["websocket.js"]
  WS --> V["vless.js"]
  WS --> TR["trojan.js"]
  WS --> TCP["tcp.js"]
  TCP --> SK["socks5.js"]
```

## Essayer
```bash
# Aucune commande : cloner le dépôt et le déployer sur Cloudflare Pages,
# ou copier _worker.js dans un Worker, puis définir UUID.
```

## Coût et pièges
Compte Cloudflare requis, soumis à ses quotas et conditions d'usage.
Le lien d'abonnement automatique pointe vers un domaine tiers ; les proxies passés en URL exposent leurs identifiants.

## Ce que ce n'est pas
Pas un VPN complet ni une garantie d'anonymat.
La légalité d'un tel relais dépend du pays et du réseau d'où tu l'utilises.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : sans lien avec la data, et exposer un compte Cloudflare à ce type d'usage est un risque inutile.

