---
schema: 1
depot: GaloisInc/elf-edit
source_readme_sha: d0cd431a447fa923
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# GaloisInc/elf-edit

> **Bibliothèque Haskell** pour lire, modifier et réécrire des fichiers ELF.

## Le problème
Le paquet `elf` d'origine lit les fichiers ELF mais ne permet pas de les réécrire.

## Ce que ça fait vraiment
Fork qui ajoute modification et sérialisation, au prix d'une incompatibilité avec l'original.
Un type de haut niveau repose sur des structures `Prim`, avec des relocations par architecture.

## Comment c'est branché
```mermaid
flowchart TD
  E["Data/ElfEdit.hs"] --> H["HighLevel/Types.hs"]
  H --> G["HighLevel/Get.hs"]
  H --> L["HighLevel/Layout.hs"]
  G --> F["Prim/File.hs"]
  L --> F
  E --> R["Relocations/X86_64.hs"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Demande un environnement Haskell ; documentation d'usage absente du README.

## Ce que ce n'est pas
Pas un remplaçant direct du paquet `elf` : l'API diffère.
Pas un outil en ligne de commande.

## Alternatives
Non documenté.

## Pour toi
À ignorer : manipulation de binaires en Haskell, hors du champ data et IA.

