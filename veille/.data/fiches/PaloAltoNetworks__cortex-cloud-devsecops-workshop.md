---
schema: 1
depot: PaloAltoNetworks/cortex-cloud-devsecops-workshop
source_readme_sha: 4b6a4afe995c1d35
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: entreprise
alertes: [licence non déclarée, dernier commit ancien, matière insuffisante, dépend d'un SaaS]
verdict: ignorer
---

# PaloAltoNetworks/cortex-cloud-devsecops-workshop

> **Atelier DevSecOps** autour de Cortex Cloud : analyse de sécurité du code, conteneur et Terraform.

## Le problème
Les équipes découvrent les failles après déploiement faute de contrôles dans la chaîne.

## Ce que ça fait vraiment
Un petit programme `hello.py` est conteneurisé par un Dockerfile puis déployé par Terraform (`deployment_gce.tf`, `vertex.tf`).
Le guide `DevSecOps-lab.md` déroule les exercices de scan sur ces trois couches.

## Comment c'est branché
```mermaid
flowchart TD
A1["README.md"] --> A2["guide/DevSecOps-lab.md"]
A2 --> B3["code/Dockerfile"]
A2 --> C1["code/deployment_gce.tf"]
B1["code/hello.py"] --> B3
B3 --> C1
C1 --> C2["code/vertex.tf"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Accès à Cortex Cloud (produit commercial) et à un projet Google Cloud probables, facturés à ta charge.
Aucune licence, dernier push en septembre 2025.

## Ce que ce n'est pas
Pas un outil réutilisable : un support d'atelier.
Le README tient en deux lignes.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, sauf client de Cortex Cloud, car l'exercice est lié à un produit commercial et peu documenté.

