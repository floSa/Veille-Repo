---
schema: 1
depot: jellyfin/jellyfin-vue
source_readme_sha: 6472f329ac8bbf7e
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# jellyfin/jellyfin-vue

> **Client web alternatif** en Vue.js pour les serveurs multimédias Jellyfin.

## Le problème
Certains utilisateurs veulent une autre interface que le client web officiel de Jellyfin.

## Ce que ça fait vraiment
Des pages Vue passent par des stores puis par un plugin qui parle à l'API du serveur.
Il existe des images Docker, un paquet deb et une version Tauri. Le client ne se connecte qu'au serveur indiqué.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.ts"] --> A["App.vue"]
  A --> P["pages"]
  P --> C["components"]
  C --> S["store"]
  S --> R["plugins/remote"]
  C --> U["ui-toolkit"]
```

## Essayer
Aucune commande documentée dans le README ; une instance hébergée et le wiki sont proposés.

## Coût et pièges
Il faut un serveur Jellyfin ; l'instance hébergée exige un serveur en HTTPS derrière un proxy.

## Ce que ce n'est pas
Ce n'est pas le remplaçant prévu de Jellyfin Web et il n'est pas complet.
Il n'existe pas de version stable.

## Alternatives
- Jellyfin Web : client principal cité, à préférer pour l'usage quotidien.

## Pour toi
À ignorer, parce que c'est un client expérimental de lecteur multimédia sans lien avec la data.

