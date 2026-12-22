---
schema: 1
depot: thebookisclosed/ViVe
source_readme_sha: dc1ae5b895c3a798
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dernier commit ancien]
verdict: ignorer
---

# thebookisclosed/ViVe

> **Bibliothèque C# et outil pour activer les expérimentations de fonctionnalités de Windows.**

## Le problème
Windows active certaines nouveautés par tests A/B : on ne peut pas choisir de les voir avec les réglages ordinaires.

## Ce que ça fait vraiment
La classe `FeatureManager` lit et modifie ces fonctionnalités via les exports NTDLL, avec persistance au démarrage. ViVeTool est la ligne de commande pour utilisateurs avancés et traduit les identifiants avec un dictionnaire.

## Comment c'est branché
```mermaid
flowchart TD
  prog["ViVeTool/Program.cs"] --> args["ArgumentBlock.cs"]
  prog --> fm["FeatureManager.cs"]
  prog --> names["FeatureNaming.cs"]
  names --> dict["FeatureDictionary.pfs"]
  fm --> nt["NativeMethods.Ntdll.cs"]
  nt --> types["NativeStructs.cs"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Windows 10 build 18963 au minimum. Modifier des fonctionnalités non publiées peut déstabiliser le système. GPL-3.0, dernier push en mars 2025.

## Ce que ce n'est pas
Pas un outil officiel ni un réglage pris en charge par Microsoft.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : bricolage Windows sans utilité pour la data ou le MLOps.

