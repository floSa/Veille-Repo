---
schema: 1
depot: ubuntu/ubuntu-project-docs
source_readme_sha: 248281d7a8443396
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# ubuntu/ubuntu-project-docs

> **Documentation des processus** de création, publication et maintenance d'Ubuntu, pour ses contributeurs.

## Le problème
Les règles de gouvernance, de développement et de gestion des archives d'une distribution sont nombreuses.
Sans référence commune, chaque contributeur les reconstitue par ouï-dire.

## Ce que ça fait vraiment
Rassemble la documentation en trois piliers : gouvernance et communauté, développement, gestion des archives.
Elle est construite avec Sphinx et hébergée sur Read the Docs.
D'après le code, tools/auto-mir automatise des contrôles sur les demandes d'inclusion dans main.

## Comment c'est branché
```mermaid
flowchart TD
  RTD[".readthedocs.yaml"] --> CONF["docs/conf.py"]
  MK["Makefile"] --> CONF
  CONF --> CON["docs/contributors"]
  CONF --> SRU["docs/SRU"]
  CONF --> MIR["docs/MIR"]
  MIR --> AUTO["tools/auto-mir/auto_mir.py"]
  AUTO --> CHK["tools/auto-mir/checks"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Lecture gratuite en ligne. La licence est présente mais non identifiée : la lire avant toute réutilisation.

## Ce que ce n'est pas
Ce n'est pas le manuel utilisateur d'Ubuntu.
Ce n'est pas un logiciel à installer.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf si tu empaquettes pour Ubuntu : le contenu porte sur la fabrication de la distribution, pas sur son usage en MLOps.

