---
schema: 1
depot: root-project/root
source_readme_sha: 6b0bb100ca227c73
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: surveiller
---

# root-project/root

> **Cadre C++ et Python de stockage et d'analyse de données scientifiques, né au CERN.**

## Le problème
Des volumes massifs d'événements physiques ne tiennent pas dans les outils d'analyse classiques.

## Ce que ça fait vraiment
Il stocke les données en colonnes et les traite en parallèle avec RDataFrame.
Il fournit histogrammes, ajustements, modélisation statistique (RooFit) et TMVA.
L'interpréteur Cling permet du C++ interactif et alimente les liaisons Python.
Des modules graphiques produisent des figures de publication.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["core"] --> INT["interpreter/cling"]
  INT --> BIND["bindings/pyroot"]
  CORE --> TREE["tree"]
  TREE --> HIST["hist"]
  HIST --> MATH["math"]
  MATH --> RF["roofit"]
  TREE --> TMVA["tmva"]
```

## Essayer
Aucune commande documentée. Le README renvoie à https://root.cern/install.

## Coût et pièges
Gratuit, mais l'ensemble est volumineux et la compilation depuis les sources est longue.
L'API a sa propre courbe d'apprentissage.

## Ce que ce n'est pas
Pas un substitut léger à la pile Python data. Il est surtout pensé pour la physique des particules.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si tu touches à des données scientifiques au format ROOT, sinon ta pile Python habituelle suffit.

