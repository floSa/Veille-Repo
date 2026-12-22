---
schema: 1
depot: apache/fesod
source_readme_sha: 9cf84c82c59655aa
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: []
verdict: ignorer
---

# apache/fesod

> **Bibliothèque Java** de lecture et écriture de tableurs en flux, en incubation Apache.

## Le problème
Charger un grand fichier Excel entier en mémoire avec les outils classiques peut faire tomber l'application.

## Ce que ça fait vraiment
Lit les lignes une à une par un écouteur et écrit des feuilles à partir de classes annotées. S'appuie sur Apache POI. Le module `fesod-sheet` porte la logique, avec modules communs et dépendances réemballées.

## Comment c'est branché
```mermaid
flowchart TD
  APP["Application Java"] --> SHT["fesod-sheet"]
  SHT --> COM["fesod-common"]
  SHT --> SHD["fesod-shaded"]
  BOM["fesod-bom"] --> SHT
  BEN["fesod-benchmark"] --> SHT
```

## Essayer
Aucune commande shell. Dépendance Maven `org.apache.fesod:fesod-sheet:2.1.0-incubating` :
```gradle
implementation 'org.apache.fesod:fesod-sheet:2.1.0-incubating'
```

## Coût et pièges
Gratuit, Java 1.8 ou plus. Si le projet embarque déjà POI, il faut exclure les jars concernés.

## Ce que ce n'est pas
Ce n'est pas utilisable depuis Python. Le statut « incubating » signifie que le projet n'est pas encore pleinement entériné par Apache.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Hors de ta pile Python ; utile seulement si tu dois ingérer de gros Excel dans un service Java.

