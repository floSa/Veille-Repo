---
schema: 1
depot: H-M-H/Weylus
source_readme_sha: 94dd11c45fbe8a3a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# H-M-H/Weylus

> **Transforme une tablette** ou un téléphone en tablette graphique et écran tactile via navigateur.

## Le problème
Une tablette graphique dédiée coûte cher alors qu'une tablette dort souvent dans un tiroir.

## Ce que ça fait vraiment
Démarre un serveur web ; la tablette l'ouvre dans un navigateur, sans application.
Diffuse l'écran en H.264 et renvoie stylet, tactile et clavier par websocket.
Sous Linux, uinput apporte pression, inclinaison et multitouch.
Peut servir de second écran, avec écran virtuel ou prise factice.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.rs"] --> W["src/web.rs"]
  W --> TS["ts/lib.ts (navigateur)"]
  TS --> WS["src/websocket.rs"]
  WS --> IN["src/input : uinput"]
  CAP["src/capturable"] --> V["src/video.rs"]
  V --> ENC["lib/encode_video.c"]
  V --> WS
```

## Essayer
```bash
sudo ufw allow 1701/tcp
sudo ufw allow 9001/tcp
weylus --help
```

## Coût et pièges
Aucun chiffrement par défaut : réseau de confiance ou proxy TLS.
Le groupe uinput permet d'injecter des saisies dans tout le système ; Wayland reste expérimental.

## Ce que ce n'est pas
Pas un bureau distant sûr sur Internet. Plusieurs fonctions manquent sous Windows et macOS.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : périphérique de dessin malin, sans usage pour la data ou le MLOps.

