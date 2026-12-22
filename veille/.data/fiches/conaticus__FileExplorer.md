---
schema: 1
depot: conaticus/FileExplorer
source_readme_sha: 9f267e5d8e0e596d
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft, dernier commit ancien]
verdict: ignorer
---

# conaticus/FileExplorer

> **Explorateur de fichiers de bureau** en Rust et Tauri, avec recherche indexée et accès SFTP.

## Le problème
La recherche de fichiers des explorateurs natifs est lente sur de gros volumes.
Gérer des fichiers distants demande un second outil.

## Ce que ça fait vraiment
Interface React et backend Rust : recherche floue avec arbre ART et cache LRU, copie, déplacement, suppression, SFTP, permissions, empreintes MD5, SHA2 et CRC32, aperçu et modèles de fichiers.

## Comment c'est branché
```mermaid
flowchart TD
  app["src/App.jsx"] --> prov["src/providers"]
  prov --> hooks["src/hooks"]
  hooks --> util["fileOperations.js"]
  util --> main["src-tauri/src/main.rs"]
  main --> err["error_handling.rs"]
```

## Essayer
```bash
cargo install tauri-cli
cargo tauri build
cargo tauri dev
cargo test --features full
```

## Coût et pièges
Compilation depuis les sources avec Node et Rust ; les installateurs posent problème d'après le README.
Les chiffres de vitesse sont ceux des auteurs, sur 170 000 chemins.

## Ce que ce n'est pas
Ce n'est pas un remplaçant prêt à l'emploi : la surveillance en temps réel et la progression d'indexation sont annoncées, pas livrées.
Le dernier push date de plus d'un an.

## Alternatives
Non documenté : le README ne compare qu'à l'explorateur Windows.

## Pour toi
À ignorer, parce que le projet stagne et se compile à la main ; l'indexation ART avec cache reste un exemple lisible si tu écris une recherche locale.

