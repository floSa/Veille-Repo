---
schema: 1
depot: GameTec-live/ChameleonUltraGUI
source_readme_sha: 9e828df89e745797
ecrite_le: 2026-12-23
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# GameTec-live/ChameleonUltraGUI

> **Interface graphique** multiplateforme pour piloter les boîtiers Chameleon Ultra et Lite.

## Le problème
Le Chameleon Ultra est un lecteur et émulateur de cartes sans contact.
Sans interface, le piloter depuis un ordinateur ou un téléphone est peu pratique.

## Ce que ça fait vraiment
Application Flutter pour Windows, Linux, macOS, iOS et Android, qui communique avec le boîtier.
Une partie du traitement est écrite en C natif (`src/`).
Un service de synchronisation, décrit par `PROTOCOL.md`, existe avec un serveur Rust, un worker TypeScript et une interface web.
Les traductions passent par Crowdin.

## Comment c'est branché
```mermaid
flowchart TD
  LIB["lib/ main.dart"] --> SRC["src/ bucketsort.c"]
  LIB --> PROTO["sync/PROTOCOL.md"]
  PROTO --> SERV["sync/server/"]
  PROTO --> WORK["sync/worker/"]
  WEB["sync/web/"] --> SERV
  TEST["test/"] --> LIB
```

## Essayer
```bash
sudo systemctl disable --now modemmanager
```
C'est la seule commande du README (recommandation Linux, pour éviter les interférences). L'application s'installe depuis les Releases ou les magasins.

## Coût et pièges
L'application est gratuite, mais le boîtier Chameleon Ultra ou Lite s'achète.
Sous Linux, ajouter l'utilisateur au groupe `dialout` (ou `uucp` sur Arch) ; `zenity` peut être nécessaire sous KDE.

## Ce que ce n'est pas
Pas utile sans le matériel.
Copier ou émuler des badges qui ne vous appartiennent pas est illégal dans la plupart des cadres.
L'APK du GitHub n'est pas compatible avec la version Google Play.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : compagnon d'un matériel RFID, sans lien avec la data, l'IA ou le MLOps.

