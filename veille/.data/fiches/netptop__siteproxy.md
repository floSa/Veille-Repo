---
schema: 1
depot: netptop/siteproxy
source_readme_sha: e761b9d75903dcc8
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# netptop/siteproxy

> Proxy web auto-hébergé qui relaie des sites via une URL protégée, pour usage personnel.

## Le problème
Certains sites sont inaccessibles depuis un réseau donné, et configurer un client VPN n'est pas toujours possible.

## Ce que ça fait vraiment
Le navigateur appelle l'URL du proxy, dont le préfixe sert de mot de passe, et le serveur relaie la requête.
Il se déploie sur un VPS avec Node, avec Docker ou sur Cloudflare.
Il intègre aussi un accès à des modèles via Duck.ai.

## Comment c'est branché
```mermaid
flowchart TD
  user["Navigateur"] --> bun["bundle.mjs"]
  user --> cfw["cf_www.netptop.com_worker.js"]
  cfg["config.json"] --> bun
  wr["wrangler.jsonc"] --> cfw
  dock["Dockerfile"] --> bun
  bun --> home["index_www.netptop.com.html"]
```

## Essayer
```bash
git clone https://github.com/netptop/siteproxy.git
cd siteproxy
node bundle.mjs
```

## Coût et pièges
Il faut un domaine en HTTPS et un VPS ou Cloudflare ; certains sites bloquent les adresses de Cloudflare.
Le README indique un code obfusqué : des identifiants y transitent sans audit possible simple.

## Ce que ce n'est pas
Pas un VPN ni une garantie d'anonymat.
Pas un code source lisible et auditable.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : code obfusqué traitant des connexions, un risque sans apport pour un travail data ou IA.

