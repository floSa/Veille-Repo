---
schema: 1
depot: ss14Starlight/space-station-14
source_readme_sha: 1391d96f8a7e487c
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# ss14Starlight/space-station-14

> **Variante de Space Station 14**, jeu multijoueur de survie sur station spatiale avec antagonistes.

## Le problème
La communauté veut ses propres mécaniques et ambiance au-dessus du jeu de base.

## Ce que ça fait vraiment
Une logique partagée et des prototypes de ressources sont exécutés par le moteur RobustToolbox.
Le serveur fait autorité et enregistre en base ; le client affiche.
Des tests d'intégration et des scripts outillent le développement.

## Comment c'est branché
```mermaid
flowchart TD
  engine["RobustToolbox"] --> shared["Content.Shared"]
  proto["Resources/Prototypes"] --> shared
  shared --> server["Content.Server"]
  shared --> client["Content.Client"]
  server --> db["Content.Server.Database"]
  it["Content.IntegrationTests"] --> server
```

## Essayer
Aucune commande documentée dans le README ; il renvoie à la documentation développeur de Starlight.

## Coût et pièges
Gratuit. Code Space Wizards sous MIT, assets Starlight sous CC BY-SA 3.0 sauf mention contraire.
Les contributions générées en bloc par IA sont refusées.

## Ce que ce n'est pas
Ce n'est pas le jeu officiel Space Station 14.
La licence n'est pas uniforme : vérifier fichier par fichier avant réutilisation.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : un jeu en C#, intéressant comme architecture client-serveur mais hors de ton périmètre.

