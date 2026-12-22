---
schema: 1
depot: jaakkopasanen/AutoEq
source_readme_sha: 17ed4c2a632964a6
ecrite_le: 2026-12-22
nature: outil
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# jaakkopasanen/AutoEq

> **Calcul d'égalisation** de casques à partir de mesures, pour auditeurs et développeurs audio.

## Le problème
Corriger la réponse d'un casque demande des mesures, une courbe cible et un calcul de filtres.

## Ce que ça fait vraiment
La bibliothèque optimise des égaliseurs paramétriques et de convolution à partir de mesures et de cibles.
Elle embarque des mesures issues de plusieurs sources et des résultats précalculés.
Une application web autoeq.app exporte les réglages pour divers égaliseurs.

## Comment c'est branché
```mermaid
flowchart TD
  CR["dbtools/crawler.py"] --> ME["measurements"]
  ME --> MN["autoeq/__main__.py"]
  TG["targets"] --> MN
  MN --> BA["autoeq/batch_processing.py"]
  BA --> RE["results"]
  ME --> CD["dbtools/create_webapp_data.py"]
  CD --> API["webapp/main.py"]
```

## Essayer
```bash
git clone https://github.com/jaakkopasanen/AutoEq.git
cd AutoEq
python -m venv venv
. venv/bin/activate
python -m pip install -U -e .
python -m autoeq --help
```

## Coût et pièges
Gratuit. `libsndfile` peut être nécessaire et l'égalisation s'applique avec une application tierce.

## Ce que ce n'est pas
Il ne traite pas le son en temps réel.
Un casque non mesuré par les sources reste absent.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer côté métier : bon exemple d'optimisation de filtres, mais le domaine audio reste hors de ton périmètre.

