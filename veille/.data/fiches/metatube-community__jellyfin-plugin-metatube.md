---
schema: 1
depot: metatube-community/jellyfin-plugin-metatube
source_readme_sha: 71548894457ccba2
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: ignorer
---

# metatube-community/jellyfin-plugin-metatube

> **Extension Jellyfin et Emby** qui complète les fiches de films et d'acteurs.

## Le problème
Les médiathèques personnelles manquent de titres, résumés, distributions et affiches.

## Ce que ça fait vraiment
Des fournisseurs interrogent un serveur MetaTube via un client d'API.
Recherche, bandes-annonces, recadrage centré sur le visage, traduction automatique et tâches planifiées.

## Comment c'est branché
```mermaid
flowchart TD
  PL["Plugin.cs"] --> MP["MovieProvider.cs"]
  PL --> AP["ActorProvider.cs"]
  MP --> BP["BaseProvider.cs"]
  AP --> BP
  BP --> API["ApiClient.cs"]
  MP --> TR["TranslationEngine.cs"]
```

## Essayer
Aucune commande documentée ; l'installation est décrite dans le wiki.

## Coût et pièges
Il faut déployer un serveur MetaTube séparé. Seules les versions stables sont prises en charge.

## Ce que ce n'est pas
Pas un serveur multimédia ni une source de vidéos.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Outil de médiathèque personnelle, sans intérêt professionnel.

