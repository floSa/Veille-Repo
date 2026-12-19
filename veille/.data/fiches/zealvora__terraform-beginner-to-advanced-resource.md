---
schema: 1
depot: zealvora/terraform-beginner-to-advanced-resource
source_readme_sha: ae6319ab13a21352
ecrite_le: 2026-12-19
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, matière insuffisante]
verdict: ignorer
---

# zealvora/terraform-beginner-to-advanced-resource

> Fichiers d'exemple Terraform accompagnant un cours de préparation à la certification Terraform Associate.

## Le problème
Suivre un cours Terraform sans les fichiers de la vidéo oblige à tout retaper.

## Ce que ça fait vraiment
Sept sections de notes Markdown et d'exemples `.tf` : premier EC2, variables, provisioners, modules et espaces de travail, état distant, sécurité (Vault), Terraform Cloud. Le README est très court : il pointe vers la communauté Discord du cours.

## Comment c'est branché
```mermaid
flowchart TD
  A["Readme.md"] --> B["Section 1 first-ec2.md"]
  B --> C["Section 2 variables.tf"]
  C --> D["Section 3 local-exec.tf"]
  D --> E["Section 4 modules/ec2/ec2.tf"]
  E --> F["Section 5 remote-backend/backend.tf"]
  F --> G["Section 6 vault.tf"]
  G --> H["Section 7 terraform-cloud.md"]
```

## Essayer
Aucune commande documentée dans le README. Le dépôt s'utilise avec la vidéo du cours.

## Coût et pièges
Le dépôt est gratuit ; le cours en vidéo est externe, et déployer les exemples crée des ressources cloud (EC2) à ta charge, sans commande donnée.

## Ce que ce n'est pas
Pas une documentation autonome ni un module réutilisable : sans la vidéo, il y a peu d'explications. Pas de licence.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utile seulement si tu suis ce cours précis ; pour l'infrastructure ML, la documentation officielle de Terraform fait mieux.

