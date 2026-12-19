---
schema: 1
depot: openspout/openspout
source_readme_sha: de60d8d1d2b8b995
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# openspout/openspout

> Bibliothèque PHP pour lire et écrire des tableurs CSV, XLSX et ODS en flux, à faible mémoire.

## Le problème
Charger un gros XLSX en mémoire avec une bibliothèque classique fait exploser la RAM côté PHP.

## Ce que ça fait vraiment
Fork communautaire de `box/spout`. Lecture et écriture en flux de CSV, XLSX et ODS, avec moins de 3 Mo de mémoire annoncés. Les lecteurs produisent des objets Row composés de Cell, que les écrivains sérialisent avec des gestionnaires de styles et de feuilles par format.

## Comment c'est branché
```mermaid
flowchart TD
  A["src/Reader/XLSX/Reader.php"] --> B["src/Common/Entity/Row.php"]
  C["src/Reader/CSV/Reader.php"] --> B
  B --> D["src/Common/Entity/Cell.php"]
  B --> E["src/Common/Entity/Style/Style.php"]
  B --> F["src/Writer/XLSX/Writer.php"]
  F --> G["src/Writer/XLSX/Manager/WorksheetManager.php"]
```

## Essayer
Migration depuis `box/spout:v3` : remplacer `box/spout` par `openspout/openspout` dans `composer.json`, puis `Box\Spout` par `OpenSpout` dans le code.

## Coût et pièges
Gratuit. Il faut PHP et Composer (absents de la liste de prérequis). La v4 a introduit des changements cassants : lire le guide de mise à jour.

## Ce que ce n'est pas
Pas un outil de calcul ni un moteur de formules : seulement lecture et écriture de fichiers. Pas de commande de démarrage dans le README.

## Alternatives
`box/spout` (l'original, dont ce dépôt est le fork).

## Pour toi
À ignorer : utile seulement si tu as du PHP à traiter ; côté Python, pandas lit déjà ces formats.

