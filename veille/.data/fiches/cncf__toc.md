---
schema: 1
depot: cncf/toc
source_readme_sha: 18f356eb2cf09a98
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence non déclarée]
verdict: surveiller
---

# cncf/toc

> **Dépôt** de gouvernance du comité technique de la CNCF, pour projets cloud native.

## Le problème
Sans règles publiques, on ignore comment un projet entre à la CNCF, mûrit ou est archivé.

## Ce que ça fait vraiment
Documente les membres du comité, les principes, les critères de graduation et les dossiers de revue des projets. Les README des groupes techniques sont générés à partir de `tags.yaml` et de modèles.

## Comment c'est branché
```mermaid
flowchart TD
  P["PRINCIPLES.md"] --> G["process/graduation_criteria.md"]
  G --> O["operations/project-reviews"]
  O --> PR["projects/"]
  TP["generator/tag_readme.tmpl"] --> GN["generator/readme_app.go"]
  GN --> TG["tags/"]
```

## Essayer
Aucune commande documentée : tout se lit sur GitHub.

## Coût et pièges
Gratuit. Les README de groupes ne se modifient pas à la main mais via `tags.yaml`.

## Ce que ce n'est pas
Ni un logiciel ni la liste du code des projets CNCF. Licence non déclarée, donc réutilisation des textes incertaine.

## Alternatives
non documenté

## Pour toi
À surveiller si tu choisis des briques MLOps sur Kubernetes : les critères de maturité aident à juger un projet avant adoption.

