---
schema: 1
depot: flowdriveai/flowpilot
source_readme_sha: 69d6809cb2282f02
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence copyleft, dernier commit ancien, télémétrie, dépend d'un SaaS]
verdict: ignorer
---

# flowdriveai/flowpilot

> **Système** d'aide à la conduite dérivé d'openpilot, tournant sur PC ou téléphone Android.

## Le problème
openpilot vise un matériel précis ; certains veulent ces fonctions sur une machine qu'ils possèdent déjà.

## Ce que ça fait vraiment
Assure régulateur adaptatif, centrage de voie, alertes de collision et de sortie de voie, surveillance du conducteur.
Des modules de vision et de localisation alimentent le contrôle, qui commande la voiture.
Se teste en simulation avec CARLA.

## Comment c'est branché
```mermaid
flowchart TD
  MD["selfdrive/modeld"] --> CO["selfdrive/controls"]
  LD["selfdrive/locationd"] --> CO
  CO --> CA["selfdrive/car"]
  CO --> LG["selfdrive/loggerd"]
  AN["android"] --> CO
```

## Essayer
Aucune commande documentée. L'installation est décrite sur le wiki du projet.

## Coût et pièges
Matériel à acheter (panda, câbles, voiture compatible) et compte flowdrive.
Caméras, CAN et GPS sont journalisés, avec un droit perpétuel accordé à flowdrive sur les données.

## Ce que ce n'est pas
Ni un produit ni une conduite autonome : logiciel alpha pour la recherche.
La conformité légale reste à ta charge. Sans push depuis septembre 2024.

## Alternatives
- openpilot : le projet dont il dérive.

## Pour toi
À ignorer : risque physique réel, projet à l'arrêt et collecte de données large.

