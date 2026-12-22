---
schema: 1
depot: openshift/release
source_readme_sha: a7cf2e09376d3d87
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# openshift/release

> **Configuration de la CI et des clusters d'OpenShift, pour les mainteneurs de ses composants.**

## Le problème
Des centaines de composants ont besoin de builds, de tests et de déclencheurs cohérents, sans configuration dispersée dans chaque dépôt.

## Ce que ça fait vraiment
Contient les manifestes de clusters, les builds de composants et les workflows CI d'OKD et OCP. `ci-operator/config` décrit builds et tests, les jobs Prow définissent les déclencheurs, souvent générés, et un registre fournit des étapes réutilisables. Des parties sont marquées héritées.

## Comment c'est branché
```mermaid
flowchart TD
  CONF["ci-operator/config"] --> OP["ci-operator"]
  JOBS["ci-operator/jobs"] --> PROW["Prow"]
  PROW --> OP
  STEPS["step-registry"] --> OP
  CORE["core-services"] --> CI["cluster CI"]
  SERV["services"] --> CI
```

## Essayer
```bash
make new-repo
```

## Coût et pièges
Pensé pour l'infrastructure OpenShift CI : hors de ce cadre, les configurations ne s'exécutent pas. Plusieurs répertoires sont hérités, à ne pas copier.

## Ce que ce n'est pas
Ce n'est pas OpenShift ni un produit de CI autonome. Les templates sont dépréciés au profit des tests multi-étapes.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, sauf contribution à OpenShift, car c'est la configuration interne d'un éditeur et non un outil réutilisable.

