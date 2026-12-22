---
schema: 1
depot: CollegesChat/university-information
source_readme_sha: 1bc12e7993f8c981
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# CollegesChat/university-information

> **Réponses d'un questionnaire** sur la vie réelle dans les universités, surtout chinoises, pour candidats.

## Le problème
Les établissements ne publient pas les détails qui comptent au quotidien pour les étudiants.

## Ce que ça fait vraiment
Stocke les réponses en CSV, avec un fichier de corrections en YAML appliqué par dessus.
Fournit des pages d'aide au choix dans `docs/`.
Un générateur externe publie le site consultable.
Les contributions passent par un questionnaire et les discussions.

## Comment c'est branché
```mermaid
flowchart TD
  V1["data/v1.csv"] --> V2["data/v2.csv"]
  PATCH["data/v2.patches.yaml"] --> V2
  README["data/README.md"] --> V2
  V2 --> DOC["docs/README.md"]
  GUIDE["docs/choose-a-college"] --> DOC
```

## Essayer
Aucune commande documentée : consulter le site du projet.

## Coût et pièges
Gratuit. Les données sont auto-déclarées et non vérifiées, avec des noms d'écoles parfois mal saisis. La licence n'est pas identifiée par GitHub, à lire avant toute réutilisation.

## Ce que ce n'est pas
Ce n'est pas une source officielle ni une liste d'écoles accréditées. Il peut contenir des établissements sans habilitation.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Sans intérêt, sauf si tu cherches un corpus de questionnaire en chinois à nettoyer, et après vérification de la licence.

