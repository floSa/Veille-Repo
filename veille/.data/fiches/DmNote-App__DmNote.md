---
schema: 1
depot: DmNote-App/DmNote
source_readme_sha: 841509eb07f57cf4
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# DmNote-App/DmNote

> Afficheur de touches personnalisable à superposer au jeu, pour streamers.

## Le problème
Montrer en direct les touches pressées pendant un jeu de rythme.

## Ce que ça fait vraiment
Affiche les appuis en temps réel avec compteurs, statistiques KPS et effets de notes.
Disposition des touches éditable, CSS, plugins et préréglages.
Fenêtre superposée ou source navigateur OBS. Frontend React, backend Tauri.

## Comment c'est branché
```mermaid
flowchart TD
  VT["vite.config.ts"] --> RN["src/renderer"]
  RN --> TY["src/types"]
  RN --> PG["plugin"]
  RN --> RS["src-tauri/src"]
  CP["capabilities"] --> RS
  RS --> CR["src-tauri/crates"]
```

## Essayer
```bash
git clone https://github.com/DmNote-App/DmNote.git
cd DmNote
npm install
npm run tauri:dev
```

## Coût et pièges
Gratuit, GPL-3.0. Windows et macOS (permissions à accorder) ; un plugin non fiable est dangereux, et la compilation ASIO demande LLVM.

## Ce que ce n'est pas
Pas de version Linux officielle, seulement un fork communautaire.
Documentation principalement en coréen.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : accessoire de streaming, sans apport pour un profil data ou IA.

