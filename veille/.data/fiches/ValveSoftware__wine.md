---
schema: 1
depot: ValveSoftware/wine
source_readme_sha: dfa580f97437666d
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, licence copyleft]
verdict: ignorer
---

# ValveSoftware/wine

> **Couche** de compatibilité qui exécute des programmes Windows sous Unix, ici dans le dépôt de Valve.

## Le problème
Des logiciels n'existent que pour Windows.
Sans compatibilité, il faut une machine virtuelle ou un double démarrage.

## Ce que ça fait vraiment
Charge les exécutables Windows et implémente l'API Windows par-dessus Unix, X11 ou Mac.
La bibliothèque Winelib permet aussi de porter du code Windows en natif.
Fournit des programmes de base comme le bloc-notes.

## Comment c'est branché
```mermaid
flowchart TD
  LO["loader"] --> NT["dlls/ntdll"]
  NT --> SE["server"]
  U["dlls/user32"] --> NT
  SH["dlls/shell32"] --> U
  PR["programs"] --> U
  WI["tools/widl"] --> IN["include"]
```

## Essayer
```bash
./configure
make
./wine notepad
```

## Coût et pièges
Gratuit. Compilation avec les en-têtes X11, make, flex et bison, et les bibliothèques 32 bits sur 64 bits.
Désinstaller un Wine existant avant `make install`.

## Ce que ce n'est pas
Pas une machine virtuelle. Certains programmes plantent.
Le README est celui de Wine et ne dit pas ce que Valve modifie.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : pour un usage courant, Wine vient de la distribution ; compiler ce fork n'apporte rien à un travail data.

