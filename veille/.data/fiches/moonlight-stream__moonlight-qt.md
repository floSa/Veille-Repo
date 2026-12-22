---
schema: 1
depot: moonlight-stream/moonlight-qt
source_readme_sha: 9c30989a619661de
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# moonlight-stream/moonlight-qt

> **Client de streaming** PC pour NVIDIA GameStream et Sunshine, sur bureau et appareils embarqués.

## Le problème
Utiliser à distance une machine à GPU puissant avec fluidité est difficile avec un bureau à distance classique.

## Ce que ça fait vraiment
Reçoit et décode en matériel les flux H.264, HEVC et AV1, gère HDR, son 7.1, manettes, multitouch, capture de souris et raccourcis système. Disponible sur Windows, macOS, Linux, Raspberry Pi et Steam Link.

## Comment c'est branché
```mermaid
flowchart TD
  UI["app/gui"] --> CM["computermanager.cpp"]
  CM --> AU["nvpairingmanager.cpp"]
  UI --> S["session.cpp"]
  S --> V["streaming/video"]
  S --> A["streaming/audio"]
  S --> I["streaming/input"]
  V --> R["ffmpeg-renderers"]
```

## Essayer
```bash
git submodule update --init --recursive
qmake6 moonlight-qt.pro
make release
```
Des binaires prêts à l'emploi sont aussi proposés.

## Coût et pièges
Gratuit. Il faut un hôte Sunshine ou GameStream ; AV1 demande Sunshine et un GPU compatible. Compiler exige Qt et FFmpeg.

## Ce que ce n'est pas
Ce n'est pas le serveur : sans hôte, rien à afficher. Certaines fonctions (YUV 4:4:4, multitouch) n'existent qu'avec Sunshine.

## Alternatives
Non documenté.

## Pour toi
À surveiller si tu pilotes à distance une station GPU avec interface graphique ; pour de l'entraînement en SSH, inutile.

