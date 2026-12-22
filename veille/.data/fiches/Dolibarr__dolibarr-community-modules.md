---
schema: 1
depot: Dolibarr/dolibarr-community-modules
source_readme_sha: 189dccd5a12d4df5
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# Dolibarr/dolibarr-community-modules

> **Modules communautaires** pour l'ERP Dolibarr, dont la facturation électronique.

## Le problème
Des besoins comme la facturation électronique ou les paiements ne sont pas tous dans le cœur de Dolibarr.

## Ce que ça fait vraiment
Un dossier par module (einvoicing, stancer, helloasso, dolisecure), chacun avec son `index.yaml`, regroupé dans un catalogue que Dolibarr télécharge. einvoicing délègue formats et plateformes à des gestionnaires dédiés.

## Comment c'est branché
```mermaid
flowchart TD
  MOD["modEInvoicing.class.php"] --> PROT["ProtocolManager.class.php"]
  MOD --> PDP["PDPProviderManager.class.php"]
  EI["einvoicing/index.yaml"] --> IDX["index.yaml"]
  ST["stancer"] --> IDX
  HA["helloasso"] --> IDX
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, mais il faut une instance Dolibarr ; certains modules s'appuient sur des plateformes externes aux conditions non documentées.

## Ce que ce n'est pas
Ce n'est pas Dolibarr lui-même, et le README est vide : qualité et maturité par module à vérifier.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer hors exploitation d'un Dolibarr : aucun lien avec data, IA ou MLOps.

