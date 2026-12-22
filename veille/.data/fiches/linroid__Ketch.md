---
schema: 1
depot: linroid/Ketch
source_readme_sha: 6e7c496a0d0e9c88
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# linroid/Ketch

> **Gestionnaire de téléchargements multiplateforme, pilotable à distance et embarquable en Kotlin.**

## Le problème
Les gros téléchargements se coupent, saturent le réseau et restent liés à la machine qui les lance.

## Ce que ça fait vraiment
Découpe en connexions parallèles, reprend après redémarrage, gère HTTP, FTP, WebDAV, torrents, HLS et DASH.
Un serveur avec API REST se pilote depuis les autres appareils, et vérifie les sommes de contrôle.
Offre un serveur MCP et une recherche de liens par agent IA en aperçu.

## Comment c'est branché
```mermaid
flowchart TD
  API["library/api"] --> CORE["library/core"]
  KT["library/ktor"] --> CORE
  TOR["library/torrent"] --> CORE
  CORE --> SRV["library/server"]
  CORE --> SH["app/shared"]
  SRV --> CLI["cli"]
  EXT["browser-extension"] --> SRV
```

## Essayer
```bash
curl -fsSL https://raw.githubusercontent.com/linroid/Ketch/main/install.sh | bash
ketch server
ketch https://example.com/file.zip
```

## Coût et pièges
Gratuit ; la recherche IA utilise ta propre clé ou un modèle local Ollama.
Pas encore en 1.0 ; lire le script avant de le passer à `bash`, et protéger le jeton du port 8642.

## Ce que ce n'est pas
Pas un service en ligne.
Pas un outil de transfert de données pour pipelines.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : pratique pour rapatrier de gros jeux de données ou modèles sur un serveur, mais encore jeune.

