---
schema: 1
depot: Genymobile/scrcpy
source_readme_sha: 1a2f2677b4b86c08
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# Genymobile/scrcpy

> **Affichage et contrôle** d'un appareil Android depuis un ordinateur, en USB ou TCP/IP.

## Le problème
Tester ou démontrer une application sur un téléphone oblige à manipuler l'appareil et à capturer l'écran avec des moyens détournés.

## Ce que ça fait vraiment
Il pousse un serveur sur l'appareil, encode écran et audio, puis les décode et les affiche sur le poste.
Clavier, souris et manette sont renvoyés vers Android ; enregistrement, écran virtuel, caméra et webcam V4L2 (Linux) sont possibles.
Aucun root ni application installée.

## Comment c'est branché
```mermaid
flowchart TD
  cli["cli.c"] --> client["scrcpy.c"]
  client --> adb["adb.c"]
  client --> launch["server.c"]
  launch --> server["Server.java"]
  server --> decoder["decoder.c"]
  decoder --> screen["screen.c"]
  input["input_manager.c"] --> server
```

## Essayer
```bash
scrcpy --video-codec=h265 --max-size=1920 --max-fps=60 --no-audio --keyboard=uhid
scrcpy --video-source=camera --video-codec=h265 --camera-size=1920x1080 --record=file.mp4
scrcpy --otg
```

## Coût et pièges
Gratuit, sans compte. Android 5.0 minimum, débogage USB activé (sauf mode OTG), audio à partir d'Android 11 ; les Xiaomi demandent une option de sécurité en plus.

## Ce que ce n'est pas
Pas de miroir iOS, pas d'outil de test automatisé. Le dépôt prévient de ne télécharger que depuis la source officielle.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Pratique pour filmer une démo de modèle embarqué sur Android ; hors de ce cas, il n'intervient pas dans un travail data.

