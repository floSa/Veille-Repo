---
schema: 1
depot: TencentBlueKing/bk-iam-saas
source_readme_sha: a7ee0dc9b8f368eb
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# TencentBlueKing/bk-iam-saas

> **Interface SaaS du centre de permissions** BlueKing, pour les administrateurs de cette plateforme.

## Le problème
Gérer les droits de nombreux systèmes métier à la main mène à des permissions incohérentes.
Les accorder au niveau de chaque instance demande un modèle central.

## Ce que ça fait vraiment
Propose un contrôle d'accès ABAC avec permissions au niveau de l'instance.
Les droits s'obtiennent par demande, adhésion à un groupe d'utilisateurs ou attribution par un administrateur.
Trois niveaux d'administration, et gestion des droits par organisation. S'appuie sur le backend bk-iam.

## Comment c'est branché
```mermaid
flowchart TD
  SRC["frontend/src Vue"] --> BE["saas/backend"]
  CONF["saas/config celery_app.py"] --> BE
  BIN["saas/bin start.sh"] --> CONF
  DOCKER["Dockerfile et build.sh"] --> BIN
  RES["saas/resources app.yml"] --> BE
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à un guide de développement local.

## Coût et pièges
Nécessite le backend bk-iam et s'inscrit dans l'écosystème BlueKing. Documentation principalement en chinois, anglais disponible.

## Ce que ce n'est pas
Ce n'est pas un fournisseur d'identité générique prêt à l'emploi.
Ce n'est pas le moteur d'autorisation seul, qui est dans bk-iam.

## Alternatives
- TencentBlueKing/bk-iam : le backend de permissions, sans cette interface.

## Pour toi
À ignorer hors BlueKing : l'outil est lié à cette plateforme et n'apporte rien à une chaîne data ou ML autre.

