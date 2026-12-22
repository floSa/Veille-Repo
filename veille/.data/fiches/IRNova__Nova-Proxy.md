---
schema: 1
depot: IRNova/Nova-Proxy
source_readme_sha: e4acccebc98d6ca6
ecrite_le: 2026-12-22
nature: service
deploiement: npm
prerequis: [compte à créer, service tiers, Node]
cout: freemium
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier, dépend d'un SaaS]
verdict: ignorer
---

# IRNova/Nova-Proxy

> Proxy anti-censure avec panneau d'administration, déployé sur ton compte Cloudflare Workers.

## Le problème
Dans les pays filtrants, les accès au web ouvert sont bloqués et les serveurs partagés peu fiables.

## Ce que ça fait vraiment
Un Worker unique sert le panneau et le proxy (VLESS, Trojan, Shadowsocks).
Crée des utilisateurs avec quota, expiration et lien d'abonnement personnel.
Se pilote aussi par bot Telegram et recherche dans le navigateur les adresses Cloudflare rapides.

## Comment c'est branché
```mermaid
flowchart TD
  W["_worker.js"] --> PAN["panneau admin"]
  W --> PRX["proxy"]
  TOML["wrangler.toml"] --> W
  TOML --> KV["KV et D1"]
  W --> BOT["bot Telegram"]
```

## Essayer
```bash
npm install -g wrangler
wrangler login
npm ci
npm run deploy
```

## Coût et pièges
Les limites du plan gratuit Cloudflare s'appliquent ; les appels UDP exigent WARP ou un serveur dédié.
Les liens d'abonnement valent des mots de passe, et l'usage doit respecter la loi.

## Ce que ce n'est pas
Pas un service géré : chacun exploite son instance.
Le diagramme fourni ne montre qu'un fichier de code, difficile à auditer.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil anti-censure hors de ton métier, qui expose ton compte Cloudflare.

