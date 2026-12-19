---
schema: 1
depot: terrakube-io/terrakube
source_readme_sha: ff62de04270c4e03
ecrite_le: 2026-12-19
nature: service
deploiement: docker
prerequis: [Docker, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# terrakube-io/terrakube

> Plateforme open source pour exécuter Terraform et OpenTofu en équipe, avec registre privé et politiques.

## Le problème
Sans plateforme partagée, l'état Terraform, les exécutions, les droits et les contrôles de conformité restent dispersés d'un poste à l'autre.

## Ce que ça fait vraiment
Organisations et espaces de travail, registre privé de modules et providers, intégrations GitHub, GitLab, Bitbucket et Azure DevOps. Les exécutions passent par un exécuteur interne, des agents ou des jobs Kubernetes éphémères. Politiques OPA, détection de dérive, identifiants dynamiques AWS, Azure, GCP et Vault, authentification via Dex. Compatible avec le bloc `cloud` du CLI.

## Comment c'est branché
```mermaid
flowchart TB
  A[Navigateur / CLI] --> B[UI + API]
  B -->|exécute| C[Executor]
  B --> D[(Base SQL)]
  C --> E[(Redis)]
  C --> F[(Stockage objet)]
  B --> G[Dex + fournisseur d'identité]
```

## Essayer
```bash
terraform login terrakube-api.example.com
terraform plan
```
Ouvrir un Codespace GitHub permet de tester sans installation. Installation par Helm ou Docker Compose, détaillée dans la documentation.

## Coût et pièges
Il faut déployer API, exécuteur, PostgreSQL ou Azure SQL, Redis, stockage objet (S3, Azure Blob, GCS) et Dex. Charge d'exploitation réelle. 121 issues ouvertes.

## Ce que ce n'est pas
Pas un outil Terraform simple en local. Ne gère pas ton code infra à ta place : il l'exécute.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pertinent si tu industrialises l'infrastructure de plateformes ML avec Terraform ; trop lourd pour un usage individuel.

