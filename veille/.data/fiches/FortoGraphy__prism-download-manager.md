---
schema: 1
depot: FortoGraphy/prism-download-manager
source_readme_sha: fac4b9b64b882d10
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# FortoGraphy/prism-download-manager

> Gestionnaire de téléchargements libre à connexions parallèles, avec vidéo, torrents et modèles Hugging Face.

## Le problème
Télécharger de gros fichiers (modèles, vidéos) est lent sur des serveurs qui limitent chaque connexion, et repart de zéro après une coupure.

## Ce que ça fait vraiment
Découpe chaque téléchargement en jusqu'à 32 connexions et reprend après un plantage. Gère HTTP(S), FTP, HLS, DASH et BitTorrent, la vidéo via yt-dlp et ffmpeg, et les modèles Hugging Face avec vérification SHA-256. Un serveur MCP et une ligne de commande permettent à des agents de lancer des téléchargements, désactivés par défaut.

## Comment c'est branché
```mermaid
flowchart TD
  A["Interface React / Tauri"] --> B["commands.rs"]
  B --> C["prism-core (manager)"]
  C --> D["prism-engine (segmenté)"]
  C --> E["prism-video (ffmpeg)"]
  C --> F["prism-torrent"]
  G["Extension navigateur"] --> H["prism-native-host"]
  H --> C
```

## Essayer
```bash
git clone https://github.com/FortoGraphy/prism-download-manager
cd prism-download-manager
npm ci --prefix app && npm ci --prefix extension
npm run build --prefix extension
cd app && npm run tauri:build
```

## Coût et pièges
Gratuit, sans compte ni télémétrie selon le README. Les installeurs ne sont pas signés : Windows et macOS affichent un avertissement. Le téléchargement de vidéos relève du droit d'auteur : ne prendre que du contenu autorisé.

## Ce que ce n'est pas
Pas un client de synchronisation ni un outil de scraping. Les performances annoncées viennent de benchmarks de l'auteur. Les navigateurs Flatpak ou Snap ne s'intègrent pas.

## Alternatives
aria2c : cité dans les benchmarks, à vitesse comparable sur serveur bridé, mais il abandonne sur un serveur qui coupe les connexions.

## Pour toi
Surveiller : pratique pour récupérer de gros poids de modèles avec reprise et vérification, mais le projet est jeune (octobre 2026) et tenu par une seule personne.

