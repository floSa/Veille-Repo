---
schema: 1
depot: nisargjhaveri/WirelessAndroidAutoDongle
source_readme_sha: 10694328c785199f
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# nisargjhaveri/WirelessAndroidAutoDongle

> **Image Raspberry Pi** qui ajoute Android Auto sans fil à une voiture limitée au câble.

## Le problème
Certains autoradios n'acceptent Android Auto que par câble USB.
Les adaptateurs du commerce coûtent et restent des boîtes fermées.

## Ce que ça fait vraiment
Un arbre externe Buildroot produit une image de carte SD pour plusieurs Raspberry Pi.
Le dongle s'appaire en Bluetooth, ouvre un Wi-Fi, puis relaie le trafic Android Auto en USB sans le modifier.
Le README annonce une connexion en moins de 30 secondes.
Les réglages se font dans `aawgd.conf`, sur la carte SD.

## Comment c'est branché
```mermaid
flowchart TD
  DK["Dockerfile + docker-compose.yml"] --> BR["buildroot"]
  BR --> CF["configs defconfig"]
  CF --> PK["package"]
  CF --> BD["board"]
  PK --> IMG["Image SD Raspberry Pi"]
  BD --> IMG
```

## Essayer
Aucune commande documentée dans le README : télécharger l'image pré-construite, la graver sur une carte SD, ou suivre BUILDING.md.

## Coût et pièges
Il faut un Raspberry Pi compatible, une carte SD et un câble USB de données, pas seulement d'alimentation.
Le port USB OTG est obligatoire ; un mauvais port bloque la connexion.

## Ce que ce n'est pas
Ce n'est pas un moyen d'ajouter Android Auto à une voiture qui ne l'a pas.
L'auteur dit n'avoir testé que très peu d'autoradios et de voitures.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour ton travail data : c'est un bricolage embarqué automobile, sans lien avec l'IA ni le MLOps.

