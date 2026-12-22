---
schema: 1
depot: konstructio/gitops-template
source_readme_sha: 60b73298f9fb0ee1
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [service tiers, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# konstructio/gitops-template

> **Gabarit GitOps** de Kubefirst : Terraform et registre ArgoCD par cloud et hébergeur git.

## Le problème
Monter une plateforme Kubernetes avec CD, secrets et IaC cohérents prend du temps.

## Ce que ça fait vraiment
Une arborescence par couple cloud et git (aws-github, civo-gitlab, k3d-github…).
Terraform est lancé par Atlantis sur les pull requests.
Argo CD applique le registre, avec l'application exemple metaphor en développement, staging et production.

## Comment c'est branché
```mermaid
flowchart TD
  ROOT["Makefile"] --> AWSGH["aws-github"]
  ROOT --> K3D["k3d-github"]
  AWSGH --> TF["terraform"]
  AWSGH --> REG["registry argocd"]
  ATL["atlantis.yaml"] --> TF
  REG --> META["metaphor"]
  META --> CHARTS["metaphor/charts"]
```

## Essayer
Aucune commande documentée : le dépôt est consommé par la CLI kubefirst.

## Coût et pièges
Le gabarit est gratuit (MIT), les ressources cloud sont facturées. Toute modification d'un `.tf`, même un espace, déclenche Atlantis.

## Ce que ce n'est pas
Ce n'est pas la CLI kubefirst.
Ce n'est pas utilisable tel quel sans ses variables remplacées.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : un bon modèle d'organisation Argo CD, Atlantis et Vault pour une plateforme MLOps.

