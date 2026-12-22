---
schema: 1
depot: actions/runner-images
source_readme_sha: 49a421dc7368312c
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# actions/runner-images

> **Sources et inventaire des images de VM des runners GitHub Actions et Azure Pipelines.**

## Le problème
Sans inventaire, on ignore quels outils et versions tournent sur un runner hébergé, et quand ils changent.

## Ce que ça fait vraiment
Contient les scripts qui construisent les images Ubuntu, Windows et macOS, liste les logiciels de chacune et annonce dépréciations et migrations de `-latest`. Les images sont mises à jour chaque semaine.

## Comment c'est branché
```mermaid
flowchart TD
  GEN["GenerateResourcesAndImage.ps1"] --> AZ["CreateAzureVMFromPackerTemplate.ps1"]
  AZ --> B["build-image.ps1"]
  B --> SR["SoftwareReport.psm1"]
  SR --> D["DifferenceCalculator.psm1"]
  D --> R["create-release.ps1"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie aux instructions de construction.

## Coût et pièges
Lire est gratuit ; construire une image se fait sur Azure, à votre charge. `-latest` change d'OS progressivement : épingler la version si besoin.

## Ce que ce n'est pas
Pas le moteur des Actions ni le logiciel du runner. Les constructions ne sont pas reproductibles à partir d'un tag.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Référence à consulter quand une CI de projet ML casse sans changement de code : la cause est souvent une mise à jour d'image.

