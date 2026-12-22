---
schema: 1
depot: dabeaz-course/python-mastery
source_readme_sha: ec0e9c0f06b6721d
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, archivé, mainteneur unique]
verdict: adopter
---

# dabeaz-course/python-mastery

> **Cours avancé de Python par exercices, de David Beazley, pour programmeurs déjà initiés.**

## Le problème
Savoir écrire des scripts ne suffit pas à comprendre comment fonctionnent les bibliothèques et frameworks.

## Ce que ça fait vraiment
Fournit des diapositives PDF, des exercices, leurs solutions et des données. Les solutions aboutissent à un paquet `structly`. Compter 30 à 50 heures.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> EX["Exercises/ex1_1.md"]
  EX --> S["Solutions/3_8/stock.py"]
  S --> ST["Solutions/6_4/structure.py"]
  ST --> P["Solutions/9_4/structly"]
  S --> D["Data/portfolio.csv"]
```

## Essayer
Aucune commande documentée : cloner le dépôt et ouvrir `PythonMastery.pdf`.

## Coût et pièges
Gratuit, sous CC BY-SA 4.0 avec attribution. Le cours vise surtout Python 3.6 ; les notebooks sont déconseillés.

## Ce que ce n'est pas
Pas un cours débutant. Il ne couvre ni le typage, ni l'asynchrone, ni le filtrage par motif, ni les bibliothèques tierces.

## Alternatives
- Practical Python Programming : cours d'introduction cité, à suivre avant si les bases manquent.

## Pour toi
À suivre pour consolider le modèle objet et la métaprogrammation : solide et gratuit, malgré une base ancienne.

