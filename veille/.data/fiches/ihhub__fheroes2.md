---
schema: 1
depot: ihhub/fheroes2
source_readme_sha: 2c6cd0ee0cf48002
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# ihhub/fheroes2

> **Recréation libre du moteur de Heroes of Might and Magic II**, pour les joueurs.

## Le problème
Le jeu d'origine vieillit : résolution, interface et intelligence artificielle datées.

## Ce que ça fait vraiment
Moteur écrit de zéro, multiplateforme, avec haute résolution, IA améliorée et correctifs.
Utilise les ressources du jeu original ou de sa démo.
Traductions, cartes et site de documentation sont maintenus dans le dépôt.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> GM["src/fheroes2/"]
  GM --> EN["src/engine/"]
  EN --> TP["src/thirdparty/"]
  GM --> DATA["files/data/"]
  GM --> MAP["maps/"]
  AND["android/app/"] --> CM
```

## Essayer
Aucune commande dans le README ; il renvoie au guide d'installation.

## Coût et pièges
Gratuit, mais les ressources du jeu (propriété d'Ubisoft) s'achètent sur GOG ou Ubisoft Store, sinon la démo.

## Ce que ce n'est pas
Pas le jeu complet ni une plateforme d'entraînement d'IA : aucune interface de ce type n'est documentée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer professionnellement : c'est un loisir ; le code C++ de l'IA de jeu reste une lecture possible, sans plus.

