---
schema: 1
depot: GlassHaven/Haven
source_readme_sha: e722d0710b0ab34e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# GlassHaven/Haven

> **Espace de travail Android** réunissant SSH, bureaux distants, fichiers, Linux local et agents IA.

## Le problème
Administrer des serveurs depuis un téléphone oblige à jongler entre plusieurs applications.

## Ce que ça fait vraiment
Terminal SSH et Mosh, bureaux VNC, RDP et SPICE, fichiers SFTP, SMB et clouds, courriel et transcodage FFmpeg.
Un Linux local via PRoot ou un noyau UML, sans root.
Un serveur MCP optionnel expose environ 230 outils à un agent, avec consentement et audit ; un chat accepte des modèles auto-hébergés ou par API.

## Comment c'est branché
```mermaid
flowchart TD
  app["app/src"] --> term["feature/terminal"]
  app --> conn["feature/connections"]
  app --> sftp["feature/sftp"]
  term --> ssh["core/ssh"]
  conn --> tunnel["core/tunnel"]
  conn --> rdp["rdp-kotlin/rust"]
  sftp --> rclone["rclone-android"]
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/GlassHaven/Haven.git
cd Haven
./gradlew assembleDebug
```
Les chaînes Rust, cargo-ndk, Go et gomobile sont requises.

## Coût et pièges
Gratuit ; les modèles par API sont à ta charge. GitHub et F-Droid signent avec des clés différentes : changer de canal efface les données.
Le code est écrit en majorité par un modèle local, selon le README.

## Ce que ce n'est pas
Ce n'est pas un outil léger : le périmètre est très large.
Donner à un agent le contrôle d'accès distants demande de la prudence, même avec consentement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À suivre pour son serveur MCP sur appareil, mais évalue la sécurité avant d'y mettre des clés de production.

