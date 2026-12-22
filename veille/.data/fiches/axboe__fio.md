---
schema: 1
depot: axboe/fio
source_readme_sha: d6c841781e175a77
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# axboe/fio

> **Testeur d'entrées-sorties** flexible qui simule une charge disque décrite dans un fichier.

## Le problème
Mesurer un disque sous une charge précise oblige sinon à écrire un programme de test sur mesure à chaque fois.

## Ce que ça fait vraiment
Lance des fils ou processus qui exécutent le type d'entrées-sorties demandé, selon un fichier de job ou des options en ligne. Plusieurs moteurs (dont libaio, HTTP), mode client-serveur, statistiques et outils de tracé. Tourne sur Linux, BSD, Windows, macOS et autres.

## Comment c'est branché
```mermaid
flowchart TD
  EXA["examples/*.fio"] --> BAK["backend.c"]
  CLI["client.c"] --> BAK
  BAK --> ENG["engines/"]
  ENG --> OSD["os/ et oslib/"]
  BAK --> ETA["eta.c statistiques"]
  ETA --> TOO["tools/"]
```

## Essayer
```bash
./configure
make
make install
fio [options] [jobfile] ...
```

## Coût et pièges
Gratuit, aussi en paquet dans la plupart des distributions. GNU make requis. `libaio-dev` nécessaire pour ce moteur. Root seulement si les fichiers ou périphériques visés l'exigent.

## Ce que ce n'est pas
Ce n'est pas un bilan de santé du disque. Écrire directement sur un périphérique détruit ses données. Le canal officiel est git.kernel.org, GitHub est un miroir.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile pour vérifier qu'un stockage suit le chargement d'un jeu de données d'entraînement avant d'accuser le GPU.

