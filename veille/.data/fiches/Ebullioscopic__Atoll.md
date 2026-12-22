---
schema: 1
depot: Ebullioscopic/Atoll
source_readme_sha: bd33fdbb92c9cd69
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

# Ebullioscopic/Atoll

> **Application macOS** qui transforme l'encoche du MacBook en surface d'informations et de contrôles.

## Le problème
L'encoche occupe de l'espace d'écran sans rien apporter.

## Ce que ça fait vraiment
Affiche média, activités en direct, minuteurs et indicateurs système autour de l'encoche.
Des extensions peuvent y publier via Swift, JSON-RPC ou JavaScript.
Construite à partir de boring.notch.

## Comment c'est branché
```mermaid
flowchart TD
  entry["DynamicIslandApp.swift"] --> view["ContentView.swift"]
  view --> comp["components"]
  comp --> man["managers"]
  man --> media["mediaremote-adapter"]
  media --> fw["MediaRemoteAdapter"]
  upd["Updates appcast"] --> entry
```

## Essayer
```bash
git clone https://github.com/Ebullioscopic/Atoll.git && cd Atoll
open DynamicIsland.xcodeproj
```

## Coût et pièges
macOS 14.6 ou plus, permissions système à accorder. Compiler demande Xcode 16.

## Ce que ce n'est pas
Ce n'est pas un outil de développement.
Pensé pour les MacBook à encoche, même si les écrans externes sont pris en charge.

## Alternatives
boring.notch : projet de base, cité dans les crédits.

## Pour toi
À ignorer : confort d'interface sur Mac, sans apport data ou IA.

