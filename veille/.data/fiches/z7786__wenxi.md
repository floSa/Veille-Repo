---
schema: 1
depot: z7786/wenxi
source_readme_sha: 55d7e414f22b95bf
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# z7786/wenxi

> **Gestionnaire multiplateforme** de disques en ligne chinois, avec recherche et téléchargement.

## Le problème
Chaque service de stockage chinois impose sa propre application pour parcourir, partager et télécharger.

## Ce que ça fait vraiment
Application Flutter avec moteur Go (Gopeed) gérant 17 disques : analyse de liens de partage, recherche publique, transferts HTTP et BitTorrent, lecteur vidéo, DLNA et échange sur réseau local.

## Comment c'est branché
```mermaid
flowchart TD
  A["main.dart"] --> B["lib/ui"]
  B --> C["lib/data"]
  C --> D["lib/domain"]
  B --> E["lib/playback"]
  C --> F["native/gopeed"]
  C --> G["lib/platform"]
  E --> H["media_kit"]
```

## Essayer
Aucune commande documentée : paquets dans les releases, avec `SHA256SUMS.txt`.

## Coût et pièges
Comptes requis par service ; les sauvegardes sont en clair et contiennent les identifiants. La visionneuse en ligne envoie fichiers et liens à un tiers. iOS et macOS sont des versions de test non signées.

## Ce que ce n'est pas
Pas un client officiel de ces services ; les interfaces peuvent casser. Un partage public peut pointer vers du contenu illicite.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : confier les identifiants de nombreux services à une application récente est un risque, sans usage data.

