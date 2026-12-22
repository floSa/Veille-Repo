---
schema: 1
depot: lamw/vmware-scripts
source_readme_sha: 95d06daacc363663
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, matière insuffisante]
verdict: ignorer
---

# lamw/vmware-scripts

> **Collection** de scripts d'exemple pour administrer des environnements VMware.

## Le problème
Automatiser le déploiement et l'audit VMware oblige souvent à partir de zéro.

## Ce que ça fait vraiment
Scripts classés par langage : Perl et shell pour l'ancien, PowerShell, Python et Terraform pour VCF et vSAN.
Des fichiers JSON et YAML d'exemple et des appels d'API les accompagnent.

## Comment c'est branché
```mermaid
flowchart TD
  PS["powershell/"] --> JS["json/"]
  PS --> REST["rest/"]
  PY["python/"] --> REST
  TF["terraform/"] --> YA["yaml/"]
  PE["perl/"] --> JS
  SH["shell/"] --> JS
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Scripts gratuits, mais une infrastructure VMware sous licence est nécessaire. Ce sont des exemples : à relire avant d'exécuter.

## Ce que ce n'est pas
Pas un outil unique ni un produit supporté.

## Alternatives
Non documenté.

## Pour toi
À ignorer sauf si ton MLOps tourne sur VMware ; il sert alors de réserve d'exemples.

