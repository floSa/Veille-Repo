---
schema: 1
depot: uzelezz123/Z-City
source_readme_sha: 72ce7961d7afda57
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# uzelezz123/Z-City

> **Addon Garry's Mod** qui revoit dégâts et contrôles, avec base d'armes et mode de jeu.

## Le problème
Le modèle de dégâts de base de Garry's Mod est trop simple pour ses créateurs.

## Ce que ça fait vraiment
Le mode `zcity` s'appuie sur `lua/homigrad` et `lua/weapons`.
Les armes déclenchent entités et effets visuels.
Un sous-système Glide gère les véhicules.

## Comment c'est branché
```mermaid
flowchart TD
  GM["gamemodes/zcity"] --> HG["lua/homigrad"]
  GM --> WEAP["lua/weapons"]
  HG --> WEAP
  WEAP --> ENT["lua/entities"]
  WEAP --> EFF["lua/effects"]
  WEAP --> GL["lua/glide"]
```

## Essayer
Aucune commande documentée ; version stable sur le Steam Workshop.

## Coût et pièges
Il faut Garry's Mod. AGPL-3.0, et un module compilé est embarqué dans `lua/bin`.

## Ce que ce n'est pas
Ce n'est pas un jeu autonome.
Le dépôt peut différer de la version stable du Workshop.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : mod de jeu, rien pour la data ou l'IA.

