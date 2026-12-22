---
schema: 1
depot: ZainCheung/netease-cloud-api
source_readme_sha: 3553ea2e3072bdca
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [service tiers, compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# ZainCheung/netease-cloud-api

> **API en PHP** qui automatise connexion, pointage et écoutes sur NetEase Cloud Music.

## Le problème
Monter en niveau sur NetEase Cloud Music demande d'écouter des centaines de titres par jour. Le faire à la main est fastidieux.

## Ce que ça fait vraiment
Appelle les interfaces officielles du service pour se connecter, pointer, lire le profil, déclarer jusqu'à 300 écoutes quotidiennes et gonfler le compteur d'un titre. Tout tient dans `index.php`.

## Comment c'est branché
Schéma simplifié d'après le diagramme fourni.
```mermaid
flowchart TD
  G["glitch.json"] --> I["index.php"]
  H["help.html"] --> I
  R["README.md"] --> I
  I --> N["NetEase Cloud Music"]
  L["LICENSE"] --> I
```

## Essayer
Aucune commande documentée. Le README renvoie vers des pages de déploiement et de documentation d'API externes.

## Coût et pièges
Il faut confier ses identifiants NetEase au serveur qui héberge le script. Il faut PHP. Les écoutes artificielles peuvent contrevenir aux conditions du service.

## Ce que ce n'est pas
Pas un client de musique ni un projet maintenu : dernier push en février 2023. L'auteur le réserve à l'apprentissage et exclut l'usage commercial.

## Alternatives
- Binaryify/NeteaseCloudMusicApi : source d'inspiration citée.
- ZainCheung/netease-cloud : script Python automatisé du même auteur, recommandé en complément.

## Pour toi
Ignorer : script de gonflage de compteurs, ancien et sans intérêt pour un travail data ou MLOps.

