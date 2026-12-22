---
schema: 1
depot: pmmp/PocketMine-MP
source_readme_sha: d11ee29276955ee5
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft, archivé]
verdict: ignorer
---

# pmmp/PocketMine-MP

> Serveur Minecraft Bedrock écrit en PHP, extensible par plugins pour des jeux personnalisés.

## Le problème
Le serveur officiel se prête mal aux règles de jeu sur mesure.
Il faut une base avec une API de plugins pour les écrire.

## Ce que ça fait vraiment
Démarre depuis `src/PocketMine.php` et coordonne le tout dans `src/Server.php`.
Découvre et charge des plugins qui écoutent les événements du jeu.
Gère les sessions Bedrock, plusieurs mondes, les packs de ressources et un répondeur de requêtes UDP.

## Comment c'est branché
```mermaid
flowchart TD
  BOOT["PocketMine.php"] --> SRV["Server.php"]
  SESS["NetworkSessionManager.php"] --> PROTO["network/mcpe"]
  QRY["QueryHandler.php"] --> SRV
  PM["PluginManager.php"] --> SRV
  PM --> EVT["HandlerListManager.php"]
  WORLD["ChunkManager.php"] --> BLK["src/block"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à la documentation et à une image Docker.

## Coût et pièges
Gratuit, hébergement à ta charge. Le besoin réel est un environnement PHP.
Le catalogue indique le dépôt comme archivé, malgré un README qui annonce des mises à jour continues.

## Ce que ce n'est pas
Pas un serveur de survie vanilla : génération du monde, redstone et IA des monstres manquent.
Le projet n'est ni approuvé par Mojang ni affilié à lui.

## Alternatives
Aucun dépôt nommé ; le README conseille le serveur officiel Bedrock pour la survie vanilla.

## Pour toi
À ignorer : serveur de jeu en PHP et archivé, sans apport pour un travail data ou IA.

