---
schema: 1
depot: Jackett/Jackett
source_readme_sha: 16de60fcbcfbae5b
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Jackett/Jackett

> **Proxy de recherche** traduisant les requêtes d'applications multimédias vers des trackers torrent.

## Le problème
Chaque application devrait écrire et maintenir son propre analyseur pour chaque tracker.

## Ce que ça fait vraiment
Il reçoit des requêtes Torznab ou TorrentPotato, interroge les trackers et analyse HTML ou JSON.
Les indexeurs sont codés ou définis en YAML (Cardigann), avec un cache interne.
FlareSolverr et OMDb peuvent être branchés en option.

## Comment c'est branché
```mermaid
flowchart TD
  CL["Sonarr / Radarr"] --> RC["ResultsController.cs"]
  RC --> IMS["IndexerManagerService.cs"]
  IMS --> BI["BaseIndexer.cs"]
  IMS --> CS["CacheService.cs"]
  BI --> CI["CardigannIndexer.cs"]
  CI --> TR["Trackers"]
```

## Essayer
```bash
git clone https://github.com/Jackett/Jackett.git
cd Jackett/src
dotnet publish Jackett.Server -f net9.0 --self-contained -r linux-x64 -c Debug
./Jackett.Server/bin/Debug/net9.0/linux-x64/jackett
```

## Coût et pièges
Gratuit, interface sur le port 9117 ; .NET à prévoir. Trop de requêtes peuvent faire bannir par les trackers.

## Ce que ce n'est pas
Pas un client torrent ni un catalogue de contenus.
La légalité des recherches dépend des contenus et du pays.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : l'usage est lié au téléchargement torrent, sans valeur pour la data ou le MLOps.

