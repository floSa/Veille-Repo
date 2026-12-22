---
schema: 1
depot: ForzaMods/Forza-Mods-AIO
source_readme_sha: 736f99d5754556b0
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, dernier commit ancien]
verdict: ignorer
---

# ForzaMods/Forza-Mods-AIO

> **Outil de mods** en mémoire pour les jeux Forza Horizon 4 et 5 sous Windows.

## Le problème
Certaines tâches répétitives du jeu prennent du temps. Cet outil ajoute des raccourcis et des fonctions que le jeu ne propose pas.

## Ce que ça fait vraiment
Application WPF en .NET qui utilise la bibliothèque memory.dll pour chercher des signatures dans la mémoire du jeu, puis installe des détours activant ses fonctions. Se télécharge en exécutable ou se compile depuis la solution.

## Comment c'est branché
```mermaid
flowchart TD
  SLN["Forza-Mods-AIO.sln"] --> APP["App.xaml et App.config"]
  VAL["AIO_FH5-ver-validation.json"] --> APP
  APP --> SRC["Code source du projet"]
  KEY["AIO.snk"] --> SRC
  SRC --> JEU["Processus FH4 ou FH5"]
```

## Essayer
Aucune commande documentée : télécharger l'exécutable marqué « latest » dans les releases, ou ouvrir le projet dans un IDE .NET et le lancer.

## Coût et pièges
Gratuit, dons acceptés. Requiert .NET 8 et la dernière version du jeu. Modifier la mémoire d'un jeu en ligne peut enfreindre ses conditions d'utilisation et exposer le compte.

## Ce que ce n'est pas
Ce n'est pas un produit officiel des éditeurs. Une mise à jour du jeu peut casser les signatures, et le dernier push date de plus d'un an.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : c'est un outil de triche ou de confort pour un jeu précis, sans rien à réutiliser pour la data, et risqué pour le compte joueur.

