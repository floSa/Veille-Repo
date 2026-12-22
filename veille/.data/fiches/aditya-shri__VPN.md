---
schema: 1
depot: aditya-shri/VPN
source_readme_sha: fc399f424a810c74
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, compte à créer]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# aditya-shri/VPN

> Conteneur déployant un serveur Shadowsocks avec plugin V2Ray pour un usage personnel.

## Le problème
Monter un proxy chiffré à soi demande de configurer serveur, TLS et clients.
Ce dépôt l'emballe dans un Dockerfile.

## Ce que ça fait vraiment
Génère la configuration à partir des variables Domain, Password et PORT, derrière nginx.
Expose des pages /qr et /ss pour configurer les clients.
Prévoit un déploiement sur Heroku ou tout serveur Docker.

## Comment c'est branché
```mermaid
flowchart TD
  HY["heroku.yml"] --> DF["Dockerfile"]
  DF --> EP["entrypoint.sh"]
  EP --> NG["conf/nginx_ss.conf"]
  EP --> SS["shadowsocks-libev_config.json"]
  V2["v2"] --> SS
  NG --> SS
```

## Essayer
```bash
ss-local -c "config file location on your system"
```

## Coût et pièges
Compte Heroku ou serveur à ta charge. Le README prévient que l'application peut être bannie sur Heroku.
Les pages /qr et /ss donnent les identifiants à qui connaît le domaine, sauf protection non documentée.

## Ce que ce n'est pas
Pas un VPN complet : un proxy, et les clients doivent router eux-mêmes le trafic.

## Alternatives
Aucune nommée dans le README hors les composants utilisés.

## Pour toi
À ignorer : ancien, exposant potentiellement ses secrets, et sans rapport avec la data.

