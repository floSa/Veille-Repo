---
schema: 1
depot: nefarius/ViGEmBus
source_readme_sha: c27eecc6066f0560
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# nefarius/ViGEmBus

> Pilote noyau Windows émulant des manettes Xbox 360 et DualShock 4, pour développeurs de périphériques.

## Le problème
Un jeu n'accepte pas votre périphérique, ou vous voulez rejouer des entrées manette. Sans pilote virtuel, il faut des DLL proxy ou du hooking.

## Ce que ça fait vraiment
Le pilote crée des périphériques USB virtuels que Windows et les jeux voient comme de vraies manettes.
`busenum.cpp` crée les périphériques, `XusbPdo.cpp` et `Ds4Pdo.cpp` portent leurs comportements, `Queue.cpp` traite les requêtes.
La bibliothèque ViGEmClient complète le pilote. Le projet est annoncé comme retiré par son auteur.

## Comment c'est branché
```mermaid
flowchart TD
  drv["sys/Driver.cpp"] --> bus["sys/busenum.cpp"]
  bus --> pdo["sys/buspdo.cpp"]
  pdo --> xusb["sys/XusbPdo.cpp"]
  pdo --> ds4["sys/Ds4Pdo.cpp"]
  xusb --> q["sys/Queue.cpp"]
  ds4 --> q
```

## Essayer
Aucune commande documentée. Le README renvoie à un installeur Windows signé, ou à une compilation dans Visual Studio 2019 avec le WDK.

## Coût et pièges
Gratuit, BSD-3-Clause. Compiler demande Visual Studio, WDK, DMF, et une signature du pilote (sinon mode test). Versions 1.17 et plus : Windows 10/11 seulement.

## Ce que ce n'est pas
Pas un projet maintenu : il est retiré et archivé.
Pas un outil multiplateforme, uniquement Windows.

## Alternatives
Aucune alternative maintenue nommée dans le README.

## Pour toi
À ignorer : pilote Windows abandonné, sans rapport avec la data ou le MLOps.

