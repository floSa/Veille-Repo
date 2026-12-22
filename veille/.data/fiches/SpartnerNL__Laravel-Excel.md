---
schema: 1
depot: SpartnerNL/Laravel-Excel
source_readme_sha: dfed0d6645684073
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# SpartnerNL/Laravel-Excel

> **Enveloppe Laravel** autour de PhpSpreadsheet pour exporter et importer des classeurs.

## Le problème
Manipuler PhpSpreadsheet à la main sur de gros volumes épuise la mémoire et allonge les requêtes web.

## Ce que ça fait vraiment
Exporte collections, requêtes ou vues Blade vers Excel ou CSV.
Découpe les requêtes en blocs et peut mettre les exports en file d'attente.
Importe vers des modèles Eloquent par lecture en blocs et insertions groupées.
Le comportement se choisit par les interfaces de `src/Concerns`.

## Comment c'est branché
```mermaid
flowchart TD
  FAC["Facades/Excel.php"] --> EXC["Excel.php"]
  EXC --> WRI["Writer.php"]
  EXC --> RDR["Reader.php"]
  WRI --> QW["QueuedWriter.php"]
  RDR --> CR["ChunkReader.php"]
  RDR --> MI["ModelImporter.php"]
  CON["Concerns"] --> WRI
```

## Essayer
Aucune commande documentée dans le README : la documentation complète est sur le site du projet.

## Coût et pièges
Gratuit. Il faut une application PHP Laravel, et un système de files pour les traitements en arrière-plan.

## Ce que ce n'est pas
Pas un outil d'analyse de données ni une bibliothèque hors Laravel.
Le moteur de lecture et d'écriture reste PhpSpreadsheet.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car c'est lié à PHP et Laravel alors que pandas couvre ces besoins dans une pile data.

