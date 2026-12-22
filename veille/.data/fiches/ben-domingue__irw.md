---
schema: 1
depot: ben-domingue/irw
source_readme_sha: 2ad0aa7673fedd97
ecrite_le: 2026-12-22
nature: dataset
deploiement: pip
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée, dépend d'un SaaS]
verdict: surveiller
---

# ben-domingue/irw

> **Entrepôt de réponses à des items** standardisées, pour la recherche en psychométrie.

## Le problème
Les jeux de réponses à des questionnaires ont des formats hétérogènes, ce qui freine les comparaisons.

## Ce que ça fait vraiment
Le dépôt contient un script de conversion par jeu, la chaîne de métadonnées, l'extraction du texte des items, l'étiquetage et la découverte automatisée. Le format est long (`id`, `item`, `resp`), validé par `irw-validate`. Les données sont sur Redivis, publiées après relecture humaine.

## Comment c'est branché
```mermaid
flowchart TD
  STD["datastandard.md"] --> DATA["data/"]
  AF["automated_finding"] --> DATA
  DATA --> VAL["irw_validate"]
  VAL --> RED["red_up"]
  DATA --> META["metadata"]
  META --> TAGS["tags"]
  META --> IT["itemtext"]
```

## Essayer
```bash
python -m pip install irw
```
Puis `irw.fetch("agn_kay_2025")` en Python.

## Coût et pièges
Le paquet Python demande une connexion Redivis au premier usage ; le R lit les tables sans compte. Les licences varient par jeu : vérifier le dictionnaire de données.

## Ce que ce n'est pas
Ce n'est pas les données elles-mêmes, qui sont sur Redivis. Le dépôt de code ne déclare aucune licence.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si tu travailles sur l'évaluation, l'IRT ou des benchmarks d'items : données harmonisées et validateur réutilisables, licence à contrôler jeu par jeu.

