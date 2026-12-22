---
schema: 1
depot: qbittorrent/search-plugins
source_readme_sha: 436b7be4760796d7
ecrite_le: 2026-12-22
nature: extension
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# qbittorrent/search-plugins

> **Les plugins Python de recherche de torrents** utilisés par le client qBittorrent.

## Le problème
Chercher un torrent oblige à parcourir chaque site séparément.
Chaque site a son format de résultats.

## Ce que ça fait vraiment
Fournit un fichier Python par site dans `nova3/engines` (piratebay, eztv, torrents-csv, jackett).
`versions.txt` suit la version de chaque plugin, et des tests les vérifient.
Le wiki explique comment écrire ou installer un plugin.
La maintenance est communautaire, sans gestion directe par l'équipe qBittorrent.

## Comment c'est branché
```mermaid
flowchart TD
  wiki["wiki/How-to-write-a-search-plugin.md"] --> pb["engines/piratebay.py"]
  pb --> ver["engines/versions.txt"]
  jk["engines/jackett.py"] --> ver
  ez["engines/eztv.py"] --> ver
  tests["tests/test_piratebay.py"] --> pb
  just["nova3/justfile"] --> tests
```

## Essayer
Aucune commande dans le README ; il renvoie au wiki d'installation.

## Coût et pièges
Gratuit. Le respect du droit d'auteur est à ta charge, et les sites interrogés peuvent disparaître ou être risqués.
Les mainteneurs n'acceptent plus de nouveaux plugins officiels.

## Ce que ce n'est pas
Ce n'est pas le client qBittorrent.
Ce n'est pas un moteur de recherche autonome.

## Alternatives
Aucune alternative nommée ; le wiki liste des plugins non officiels.

## Pour toi
À ignorer : recherche de torrents, hors du champ data et IA, avec un risque juridique selon l'usage.

