---
schema: 1
depot: sepinf-inc/IPED
source_readme_sha: 0112649eb85a26ec
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# sepinf-inc/IPED

> Logiciel d'analyse de preuves numériques, pour enquêteurs et experts en investigation.

## Le problème
Trier de grands volumes saisis à la main est impraticable.
Il faut indexer, dédoublonner et chercher de façon reproductible.

## Ce que ça fait vraiment
Il traite des images disque en ligne de commande, indexe contenus et métadonnées et récupère des fichiers effacés.
Il ajoute OCR, transcription audio, reconnaissance de visages, entités nommées et graphes de communications.
L'interface permet de chercher, marquer et produire des rapports.

## Comment c'est branché
```mermaid
flowchart TD
  ev["Image disque"] --> eng["iped-engine"]
  eng --> par["iped-parsers"]
  eng --> car["iped-carvers"]
  eng --> app["iped-app"]
  eng --> geo["iped-geo"]
  app --> view["iped-viewers"]
```

## Essayer
```bash
git clone https://github.com/sepinf-inc/IPED.git
cd IPED
mvn clean install
```

## Coût et pièges
Java JDK 11 avec JavaFX et Maven ; Linux impose de compiler Sleuthkit. La branche principale est instable, et la transcription distante passe par Azure ou Google.

## Ce que ce n'est pas
Pas un outil d'acquisition de supports ni une bibliothèque Python.
PhotoDNA est réservé aux forces de l'ordre.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf mission d'investigation ; la chaîne d'indexation multiformat reste un exemple à lire.

