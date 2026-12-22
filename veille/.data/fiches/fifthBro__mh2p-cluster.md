---
schema: 1
depot: fifthBro/mh2p-cluster
source_readme_sha: 35a3b53e87efb632
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# fifthBro/mh2p-cluster

> **Mod d'autoradio Porsche** affichant la navigation Android Auto et CarPlay sur le combiné d'instruments.

## Le problème
Sur ces véhicules, le guidage du téléphone reste sur l'écran central et pas devant le conducteur.

## Ce que ça fait vraiment
Traduit les événements de guidage en manœuvres BAP envoyées au combiné.
Décode un second flux vidéo pour la carte.
Maintient l'affichage par un battement périodique et rend la main à la navigation d'origine à la déconnexion.
Se règle par un JSON.

## Comment c'est branché
```mermaid
flowchart TD
  AS["AndroidAuto2Subsystem.java"] --> AI["AndroidAutoClusterIntegration.java"]
  CI["CarPlayClusterIntegration.java"] --> MM["CarPlayManeuverMapper.java"]
  AI --> MR["ClusterAAMirror.java"]
  MR --> GC["gal_cluster.c"]
  GC --> CL["cluster.c"]
  CF["cluster_config.json"] --> AI
```

## Essayer
Aucune commande documentée : extraire la version sur une carte SD FAT32 et suivre la procédure du MH2P Mod Kit.

## Coût et pièges
Modifie des fichiers Java de l'unité PCM5 : risque réel pour le véhicule et la garantie.
Désinstallation possible à partir de la sauvegarde.

## Ce que ce n'est pas
Pas un produit Porsche, Volkswagen ni Google.
Pas destiné à un usage commercial.

## Alternatives
Aucune présentée comme alternative dans le README.

## Pour toi
Ignorer : modification automobile de niche, sans lien avec ton métier.

