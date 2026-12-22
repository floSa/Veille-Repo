---
schema: 1
depot: ZYY817/YuqiEngine
source_readme_sha: fc757ab7ee20d8e7
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, licence à clauses commerciales, mainteneur unique]
verdict: ignorer
---

# ZYY817/YuqiEngine

> **Outil Windows** d'optimisation, de diagnostic et de restauration système, avec documentation en chinois.

## Le problème
Les réglages d'optimisation sont dispersés dans Windows et mal réversibles.
On applique souvent des changements sans vérifier l'état réel.

## Ce que ça fait vraiment
Il lit l'état du système, explique chaque réglage, applique sur choix et propose la restauration.
Le code public est une version reconstituée et incomplète : la source complète a été perdue en août 2026.
Les binaires publiés correspondent à des versions antérieures.

## Comment c'est branché
```mermaid
flowchart TD
  SH["GameOptimizer.Shell"] --> CO["GameOptimizer.Core"]
  SH --> IN["Infrastructure.Windows"]
  CO --> CT["ModuleContracts"]
  IN --> CT
  T["GameOptimizer.Tests"] --> CO
  T --> SH
```

## Essayer
```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\下载的文件名.exe'
```

## Coût et pièges
Modifie registre et services, parfois en administrateur ; binaire non signé.
Faire une sauvegarde et un point de restauration. Usage commercial interdit par le README.

## Ce que ce n'est pas
Ce n'est pas un gain de performance garanti.
Le code publié n'est pas celui des binaires, et la maintenance n'est pas assurée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : risque système élevé, code incomplet et aucun apport data.

