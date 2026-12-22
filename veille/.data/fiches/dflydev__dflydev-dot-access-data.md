---
schema: 1
depot: dflydev/dflydev-dot-access-data
source_readme_sha: d84150f9a08e77e3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: ignorer
---

# dflydev/dflydev-dot-access-data

> **Bibliothèque PHP** pour lire et modifier des structures imbriquées avec une notation à points.

## Le problème
Parcourir des tableaux imbriqués en PHP oblige à enchaîner les clés et les tests d'existence.
Une clé absente provoque vite des erreurs ou du code défensif répétitif.

## Ce que ça fait vraiment
La classe `Data` offre `get`, `set`, `has`, `append` et `remove` sur un chemin comme `a.b.c` ou `a/b/c`.
`get` accepte une valeur par défaut, sinon lève `MissingPathException`.
`getData` renvoie un sous-ensemble, et l'objet s'utilise comme un tableau grâce à `ArrayAccess`.

## Comment c'est branché
```mermaid
flowchart TD
  D["src/Data.php"] --> DI["src/DataInterface.php"]
  D --> U["src/Util.php"]
  D --> MP["MissingPathException.php"]
  D --> IP["InvalidPathException.php"]
  MP --> DE["DataException.php"]
  IP --> DE
```

## Essayer
Aucune commande d'installation n'est documentée dans le README.

## Coût et pièges
Gratuit, licence MIT. Il faut PHP 7.1 ou plus ; la version `1.0` couvre PHP 5.3.
Dernier push en juillet 2024.

## Ce que ce n'est pas
Ni un validateur de schéma ni un langage de requête sur JSON.
C'est uniquement un accès par chemin sur des tableaux.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf si tu maintiens du PHP : pour un pipeline data en Python, elle n'apporte rien.

