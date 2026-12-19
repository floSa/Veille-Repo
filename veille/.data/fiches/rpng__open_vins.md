---
schema: 1
depot: rpng/open_vins
source_readme_sha: 2553e1d5d570a391
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft, dernier commit ancien]
verdict: ignorer
---

# rpng/open_vins

> Plateforme de recherche d'estimation visuelle-inertielle par filtre de Kalman, pour la robotique et la vision.

## Le problème
Un robot ou un drone doit estimer sa position en fusionnant caméras et centrale inertielle, de façon précise et fiable.

## Ce que ça fait vraiment
Un filtre de Kalman étendu de type MSCKF à fenêtre glissante fusionne les mesures inertielles et les suivis de points. Supporte caméras mono, stéréo et multiples, calibration, initialisation statique ou dynamique, simulateur et suite d'évaluation (ATE, RPE, NEES). Se construit en ROS1, ROS2 ou sans ROS.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["ov_core"] --> TRK["Tracking"]
  TRK --> VIO["VIO manager"]
  INIT["ov_init"] --> MSCKF["ov_msckf"]
  VIO --> PROP["Propagator"]
  VIO --> UPD["Updates"]
  MSCKF --> EVAL["ov_eval"]
  CFG["config"] --> MSCKF
```

## Essayer
```bash
# Aucune commande dans le README : voir https://docs.openvins.com/getting-started.html
```

## Coût et pièges
Gratuit. C++ avec ROS (non listés dans les prérequis) ; GPL-3.0 : les œuvres dérivées doivent rester ouvertes. Les derniers commits datent de plus d'un an.

## Ce que ce n'est pas
Pas un outil d'apprentissage profond : l'estimation repose sur un filtre, sans réseau de neurones. Domaine robotique, sans lien avec les pipelines data classiques.

## Alternatives
VINS-Fusion : l'extension `ov_secondary` reprend une partie de son code pour la fermeture de boucle.

## Pour toi
À ignorer : robotique et navigation, hors de ton périmètre data / IA / MLOps.

