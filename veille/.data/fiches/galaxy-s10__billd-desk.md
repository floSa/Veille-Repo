---
schema: 1
depot: galaxy-s10/billd-desk
source_readme_sha: c3962a71c59ebc19
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# galaxy-s10/billd-desk

> **Bureau à distance WebRTC pour Windows, macOS, Android et navigateur, en chinois.**

## Le problème
Les outils de prise en main à distance limitent durée, images par seconde ou nombre de canaux hors abonnement.
Piloter plusieurs machines coûte vite cher.

## Ce que ça fait vraiment
Contrôle un ordinateur ou un Android depuis le web, le bureau ou un téléphone, avec encodage matériel H264/H265/AV1.
Transfert de fichiers, presse-papiers, réveil réseau et serveur relais personnalisé.
Ce dépôt est le client ouvert, en Vue et Electron ; la version Pro est fermée.

## Comment c'est branché
```mermaid
flowchart TD
  EM["electron-main/index.ts"] --> RM["views/remote/index.vue"]
  RM --> RD["webrtc/remoteDesk.ts"]
  RD --> WRT["network/webRTC.ts"]
  RD --> WS["use-websocket.ts"]
  RM --> API["api/deskUser.ts"]
  API --> REQ["utils/request.ts"]
```

## Essayer
Aucune commande documentée dans le README : télécharger un client sur desk.hsslive.cn ou tester la version web.

## Coût et pièges
Écran privé, écran virtuel, mur d'écrans et haute qualité sont payants ; le code Pro s'achète.
Le service par défaut est celui de l'auteur : vérifie qui relaie tes sessions.

## Ce que ce n'est pas
La liste de fonctions du README décrit surtout la version Pro, non ouverte.
La comparaison montre que la version ouverte n'a ni accès sans surveillance ni Android contrôlé ; Linux et iOS non pris en charge.

## Alternatives
Aucun dépôt cité avec nom complet ; RustDesk est mentionné parmi les outils essayés par l'auteur.

## Pour toi
À surveiller sans plus : pour atteindre une machine GPU Linux, il ne convient pas.

