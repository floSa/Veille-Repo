---
schema: 1
depot: DFE-Digital/apply-for-teacher-training
source_readme_sha: c6e2f59cf46e4897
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

# DFE-Digital/apply-for-teacher-training

> **Service public britannique** de candidature aux formations d'enseignant, en Rails.

## Le problème
Candidats, organismes de formation et support doivent traiter les dossiers au même endroit.

## Ce que ça fait vraiment
Interfaces candidat, prestataire, support et référent, plus des API.
Synchronisé avec le service Find pour les cours. Déployé sur Azure Kubernetes via Terraform.

## Comment c'est branché
```mermaid
flowchart TD
  R["config/routes"] --> C["app/controllers"]
  C --> F["app/forms"]
  C --> S["app/services"]
  F --> S
  S --> D["db/schema.rb"]
  T["terraform/aks"] --> C
```

## Essayer
```bash
bundle exec rake erd
```
L'installation est décrite dans les guides de développement, non reproduits dans le README.

## Coût et pièges
Ruby 4.0.9, Node 24 et PostgreSQL 17 ; l'infrastructure Azure est propre au ministère.

## Ce que ce n'est pas
Pas un logiciel de candidature générique à réinstaller ailleurs.

## Alternatives
Non documenté.

## Pour toi
À ignorer comme outil : tout au plus un exemple de service public Rails documenté par ADR.

