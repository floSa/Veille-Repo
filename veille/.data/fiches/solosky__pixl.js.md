---
schema: 1
depot: solosky/pixl.js
source_readme_sha: 7da60565508b86b3
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# solosky/pixl.js

> **Firmware et matériel** reproduisant le Pixl.js, pour émuler des figurines Amiibo en NFC.

## Le problème
Utiliser des Amiibo demande d'acheter et de manipuler chaque figurine physique.

## Ce que ça fait vraiment
Le firmware pour carte nRF, dans `fw/`, émule des tags Amiibo et s'affiche sur un écran OLED.
Les schémas de `hw/` décrivent plusieurs révisions de cartes.
Des scripts génèrent la base Amiibo, et un outil web permet de piloter l'appareil et de publier le site.
Les clés Nintendo ne sont pas fournies.

## Comment c'est branché
```mermaid
flowchart TD
  db["fw/scripts/amiibo_db_gen.py"] --> app["fw/application"]
  comp["fw/components"] --> app
  boot["fw/bootloader"] --> app
  hw["hw/RevA RevB RevC"] --> app
  web["web/src"] --> app
  web --> pages["gh-pages"]
```

## Essayer
Aucune commande documentée dans le README ; la documentation est disponible en chinois, anglais et italien.

## Coût et pièges
Il faut fabriquer ou acheter le matériel. La fonction de scans illimités demande un fichier `key_retail.bin` que le projet ne fournit pas.
Le README réserve le projet à l'étude et exclut l'usage commercial ; Amiibo est une marque de Nintendo.

## Ce que ce n'est pas
Ce n'est pas le Pixl.js d'origine mais une reproduction.
Ce n'est pas non plus l'interpréteur JavaScript Espruino du même nom : le README ne parle que d'Amiibo.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : matériel de loisir autour d'Amiibo, sans rapport avec la data ou l'IA, avec un cadre juridique incertain.

