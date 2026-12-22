---
schema: 1
depot: facebook/idb
source_readme_sha: f38476c6669d11eb
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# facebook/idb

> **Ligne de commande** pour automatiser simulateurs et appareils iOS, y compris à distance.

## Le problème
Les outils d'Xcode s'automatisent mal sans interface graphique, surtout sur un parc de machines.

## Ce que ça fait vraiment
Un « companion » sur macOS pilote la cible ; un client Python l'appelle depuis n'importe où.
Commandes unitaires : lister cibles et applications, lancer, tester.
S'appuie sur des frameworks privés utilisés par Xcode.

## Comment c'est branché
```mermaid
flowchart TD
  cli["idb/cli"] --> grpc["idb/grpc"]
  grpc --> comp["CompanionLib"]
  comp --> sim["FBSimulatorControl"]
  comp --> dev["FBDeviceControl"]
  sim --> core["FBControlCore"]
  dev --> core
  sim --> priv["PrivateHeaders"]
```

## Essayer
```bash
brew install facebook/fb/idb
pip3 install fb-idb
idb list-targets
idb launch com.apple.mobilesafari
```

## Coût et pièges
macOS obligatoire pour le companion ; Python 3.10 ou plus pour le client ; compiler demande macOS 15 et Xcode 26.

## Ce que ce n'est pas
Ne fonctionne pas sans Mac côté cible.
Les API privées d'Apple peuvent casser à chaque version ; la migration vers Swift est en cours.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : automatisation de tests iOS, hors périmètre data et IA.

