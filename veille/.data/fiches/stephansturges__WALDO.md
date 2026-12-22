---
schema: 1
depot: stephansturges/WALDO
source_readme_sha: 03b4086d5b6f547c
ecrite_le: 2026-12-22
nature: modèle
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dernier commit ancien]
verdict: surveiller
---

# stephansturges/WALDO

> **Détecteur d'objets YOLOv8** sur imagerie aérienne, du drone bas au satellite.

## Le problème
Les modèles généralistes détectent mal véhicules, personnes ou bâtiments vus d'en haut.

## Ce que ça fait vraiment
Des poids entraînés sur données synthétiques détectent douze classes (véhicules légers, personnes, bâtiments, poteaux, bateaux, etc.).
Du code d'exemple annote avec Supervision. Les poids sont sur Hugging Face, des variantes plus précises se vendent sur Gumroad.

## Comment c'est branché
Schéma simplifié d'après la fiche ; le diagramme fourni décrit d'anciennes variantes V7.
```mermaid
flowchart TD
  HF["Hugging Face : poids"] --> M["modèle YOLOv8"]
  I["images et vidéos"] --> M
  M --> S["Supervision"]
  S --> O["sorties annotées"]
  P["scripts playground"] --> M
```

## Essayer
Aucune commande documentée ; le code d'exemple est dans le dépôt.

## Coût et pièges
Le README dit MIT, mais le catalogue ne voit pas de licence, et YOLOv8 a ses propres conditions : à vérifier.
Les images aériennes se traitent souvent par fenêtres glissantes, coûteuses en calcul.

## Ce que ce n'est pas
Le jeu de données n'est pas publié, et les classes élevées sont moins bien entraînées.
Aucune métrique n'est donnée.

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À surveiller comme point de départ de pré-annotation ou de fine-tuning aérien, mais à évaluer sur tes images faute de métriques.

