---
schema: 1
depot: Azure/azure-powershell
source_readme_sha: f0f77f017502851c
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [compte à créer]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, dépend d'un SaaS, télémétrie]
verdict: surveiller
---

# Azure/azure-powershell

> **Cmdlets PowerShell** pour développer, déployer et administrer les ressources Microsoft Azure.

## Le problème
Gérer Azure par le portail ne se répète pas ni ne s'automatise.

## Ce que ça fait vraiment
Module Az : connexion par navigateur ou principal de service, contexte et abonnements, cmdlets par service (calcul, réseau, stockage, Key Vault, Service Bus), aide intégrée.

## Comment c'est branché
```mermaid
flowchart TD
  U["administrateur"] --> A["src/Accounts"]
  U --> C["src/Compute"]
  U --> S["src/Storage"]
  U --> R["src/Resources"]
  A --> AZ["Azure"]
  C --> AZ
  S --> AZ
  R --> AZ
```

## Essayer
```powershell
Install-Module -Name Az -Scope CurrentUser -Repository PSGallery -Force
Connect-AzAccount
Get-AzContext
```

## Coût et pièges
Les ressources Azure sont facturées. PowerShell 7 recommandé. Télémétrie activée par défaut, désactivable avec `Disable-AzDataCollection`.

## Ce que ce n'est pas
Pas compatible en parallèle avec l'ancien module AzureRM. Pas un outil d'infrastructure déclarative.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : utile si ton MLOps tourne sur Azure et PowerShell ; sinon sans objet.

