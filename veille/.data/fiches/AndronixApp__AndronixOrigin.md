---
schema: 1
depot: AndronixApp/AndronixOrigin
source_readme_sha: b58e0baf094de0ef
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [télémétrie]
verdict: ignorer
---

# AndronixApp/AndronixOrigin

> **Installateur de distributions Linux** avec bureau sur Android, sans root, via Termux et PRoot.

## Le problème
Avoir un environnement Linux complet sur téléphone sans le rooter est laborieux à monter.

## Ce que ça fait vraiment
Un binaire Go vérifie l'appareil, applique les correctifs et contrôle chaque téléchargement par sha256.
Neuf distributions gratuites, bureaux XFCE, LXQt, MATE ou KDE via Termux:X11 ou VNC.
Reprend une installation interrompue ; packs Python, Node, Java ou Go.

## Comment c'est branché
```mermaid
flowchart TD
  A["Application Andronix"] --> B["Termux"]
  B --> C["get.sh"]
  C --> D["andronix install"]
  D --> E["dl.andronix.app"]
  D --> F["distro sous proot"]
  F --> G["Termux:X11"]
```

## Essayer
```bash
curl -fsSL https://dl.andronix.app/get.sh -o $PREFIX/tmp/get.sh && sh $PREFIX/tmp/get.sh install debian --de xfce
andronix desktop debian
```

## Coût et pièges
Android 7 ou plus, 2 à 4 Go de RAM. Les éditions Modded sont payantes.
Télémétrie anonyme active par défaut : `andronix telemetry off` la coupe.

## Ce que ce n'est pas
Pas une machine virtuelle : ni Docker, ni Snap, ni accélération GPU.
Les images Modded ne sont pas dans le dépôt.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer pour la data : sans GPU ni Docker, un téléphone ne remplace pas une machine de travail.

