---
schema: 1
depot: PandaTestGrid/panda-web-scrcpy
source_readme_sha: 23de6c1d018dae31
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# PandaTestGrid/panda-web-scrcpy

> **Miroir et contrôle d'un téléphone Android dans Chrome ou Edge, par WebUSB.**

## Le problème
Piloter un téléphone depuis un PC demande d'installer adb et un client natif.

## Ce que ça fait vraiment
Envoie le serveur scrcpy au téléphone par WebUSB et décode le flux avec WebCodecs.
Gère tactile, clavier, souris, enregistrement et captures.
Partage l'écran à un autre navigateur via PeerJS.
Offre gestion d'apps, Logcat et terminal ADB.

## Comment c'est branché
```mermaid
flowchart TD
  dv["DeviceView.vue"] --> ix["Scrcpy/index.ts"]
  ix --> ad["adb-client.ts"]
  ad --> srv["scrcpy-server-v3.3.3"]
  ix --> inp["input.ts"]
  ix --> rec["recorder.ts"]
  dv --> ss["use-screen-share.ts"]
```

## Essayer
```bash
npm install
npm run dev
```

## Coût et pièges
Débogage USB activé et navigateur Chrome ou Edge obligatoires.
Le README annonce MIT alors que le catalogue indique Apache-2.0.

## Ce que ce n'est pas
Les fonctions IA, multi-appareils et performance appartiennent à la version PANDAPERF, hors de ce dépôt.
Cette dernière est dite gratuite, sans code ouvert documenté.

## Alternatives
- scrcpy : client natif sur lequel le projet s'appuie, cité en remerciements.

## Pour toi
À surveiller : pratique pour tester une appli mobile embarquant un modèle, mais marginal pour du MLOps.

