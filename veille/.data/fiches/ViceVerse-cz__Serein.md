---
schema: 1
depot: ViceVerse-cz/Serein
source_readme_sha: d5acfd424d98ab3c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: ignorer
---

# ViceVerse-cz/Serein

> **Un client Discord natif écrit en Rust, non officiel, pour bureau.**

## Le problème
Le client Discord officiel repose sur une pile web, lourde en mémoire.
Certains veulent un client natif et sans télémétrie.

## Ce que ça fait vraiment
Interface egui et wgpu parlant directement à la passerelle et à l'API REST de Discord.
Messagerie, voix, partage d'écran, fils, administration de serveur et extensions.
Jetons dans le coffre du système, cache SQLite local non chiffré.
Connexion par la page officielle dans une webview éphémère.

## Comment c'est branché
```mermaid
flowchart TD
  D["apps/desktop"] --> UI["crates/ui"]
  UI --> CC["crates/client-core"]
  CC --> DP["crates/discord-protocol"]
  CC --> DV["crates/discord-voice"]
  UI --> PL["crates/platform"]
  PK["packaging"] --> D
```

## Essayer
```bash
brew tap ViceVerse-cz/serein
brew install --cask serein
cargo run --locked --features demo -- --demo
```

## Coût et pièges
Automatiser un compte hors API officielle viole les conditions de Discord : risque de suspension du compte.
Compiler depuis les sources demande Rust, CMake et libclang.

## Ce que ce n'est pas
Ce n'est ni un bot ni un client approuvé par Discord.
La capture d'écran native Linux et l'IME complet restent non vérifiés.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour un usage professionnel, car le risque de perdre le compte Discord dépasse le gain de ressources.

