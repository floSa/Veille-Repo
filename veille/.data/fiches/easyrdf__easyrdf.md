---
schema: 1
depot: easyrdf/easyrdf
source_readme_sha: b23ee7373334ab7b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# easyrdf/easyrdf

> **Bibliothèque PHP** pour lire, produire et interroger des données RDF.

## Le problème
Manipuler RDF et SPARQL en PHP sans bibliothèque oblige à écrire parseurs et requêtes.

## Ce que ça fait vraiment
Charge des documents RDF par HTTP dans un graphe d'objets.
Parse et sérialise RDF/JSON, N-Triples, RDF/XML et Turtle.
Interroge des triplestores en SPARQL et gère un Graph Store SPARQL 1.1, avec rendu GraphViz.

## Comment c'est branché
```mermaid
flowchart TD
  HC["Http/Client.php"] --> GR["Graph.php"]
  FM["Format.php"] --> PA["Parser"]
  GR --> PA
  GR --> SE["Serialiser"]
  GR --> RS["Resource.php"]
  SQ["Sparql/Client.php"] --> HC
```

## Essayer
```bash
php -S localhost:8080 -t examples
```

## Coût et pièges
Besoin réel : PHP 7.1 ou plus. Le README annonce BSD-3-Clause mais GitHub ne l'identifie pas. Dernier push de plus d'un an.

## Ce que ce n'est pas
Pas un triplestore : il faut un serveur SPARQL externe. Pas un moteur de raisonnement.

## Alternatives
- semsol/arc2 : analyseur RDF utilisable en complément.

## Pour toi
Ignorer : PHP peu actif ; pour des graphes de connaissances, reste sur une pile Python.

