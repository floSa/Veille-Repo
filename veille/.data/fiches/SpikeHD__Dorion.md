---
schema: 1
depot: SpikeHD/Dorion
source_readme_sha: 4d7390bfc357e8c0
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# SpikeHD/Dorion

> **Client Discord alternatif** plus léger, avec thèmes et greffons, pour machines modestes.

## Le problème
Le client officiel pèse lourd sur les PC peu puissants ou à faible stockage.

## Ce que ça fait vraiment
Application Tauri qui ouvre Discord web et y injecte des scripts.
Thèmes, greffons shelter et au choix Vencord ou Equicord, appuyer pour parler, présence de jeu.
Versions ARM pour toutes les plateformes.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.rs"] --> W["window/mod.rs"]
  M --> F["tray, hotkeys, rpc"]
  W --> IR["injection_runner.rs"]
  IR --> PL["plugin.rs et theme.rs"]
  PL --> PR["processors CSS et JS"]
  IR --> TS["preinject.ts et postinject.ts"]
```

## Essayer
```bash
winget install --id SpikeHD.Dorion
pnpm install
pnpm tauri build
```

## Coût et pièges
Gratuit, compte Discord requis. Windows Defender peut le signaler. Compiler demande Node, PNPM et Rust.

## Ce que ce n'est pas
Ce n'est pas un client officiel : les modifications de client peuvent poser question au regard des règles de Discord.
Hors Windows, images et polices externes ne se chargent pas.

## Alternatives
Aucune nommée dans le README comme remplacement.

## Pour toi
À ignorer, car c'est un confort de messagerie sans rapport avec ton métier.

