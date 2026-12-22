---
schema: 1
depot: samwhosung/benilla
source_readme_sha: 1018349917f5f506
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# samwhosung/benilla

> **Client World of Warcraft 1.12.1** réécrit en Rust avec Bevy, pour les serveurs compatibles.

## Le problème
Le client d'origine est fermé, donc impossible à étudier ou à modifier.

## Ce que ça fait vraiment
Lit les données de votre installation 1.12.1 et parle le protocole d'origine à un serveur. Les formats, le réseau et le moteur d'interface Lua sont réécrits. Les addons courants fonctionnent. Aucune ressource du jeu n'est fournie.

## Comment c'est branché
```mermaid
flowchart TD
  APP["benilla-app"] --> UI["benilla-ui"]
  APP --> PROTO["benilla-protocol"]
  APP --> WORLD["benilla-world"]
  WORLD --> FMT["benilla-formats"]
  UI --> FMT
  APP --> KIRA["third_party/kira"]
```

## Essayer
```bash
WOW_DATA=/path/to/WoW/Data cargo run --release -p benilla
```

## Coût et pièges
Il faut Rust, un compilateur C, un client 1.12.1 à soi et un serveur 1.12.1. Un serveur imposant Warden déconnecte la session. Pas de binaire précompilé.

## Ce que ce n'est pas
Ni un serveur, ni un client pour d'autres versions du jeu. La licence Apache couvre ce code, pas les données de Blizzard.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour votre métier ; seul l'intérêt pour l'architecture Rust et Bevy justifierait une lecture.

