---
schema: 1
depot: wine-mirror/wine
source_readme_sha: 794d12d0a6c70e13
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, licence copyleft]
verdict: surveiller
---

# wine-mirror/wine

> **Exécute des programmes Windows** sous Linux, FreeBSD, macOS et autres Unix.

## Le problème
Certains logiciels n'existent que pour Windows.

## Ce que ça fait vraiment
Un chargeur exécute les binaires DOS, Windows 3.x, Win32 et Win64.
Winelib réimplémente les API Windows avec des équivalents Unix, X11 ou Mac.
Winelib permet aussi de porter du code Windows en natif.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["configure"] --> LDR["loader/main.c"]
  LDR --> NT["dlls/ntdll"]
  NT --> SRV["server/"]
  DLL["dlls/"] --> NT
  PRG["programs/"] --> DLL
  WIDL["tools/widl"] --> INC["include/"]
```

## Essayer
```bash
./configure
make
make install
./wine notepad
```

## Coût et pièges
Compilation avec en-têtes X11, flex et bison ; bibliothèques 32 bits à installer sur système 64 bits.
LGPL selon le README. Ce dépôt est un miroir, le développement a lieu sur gitlab.winehq.org.

## Ce que ce n'est pas
Pas une machine virtuelle ni une garantie de compatibilité : des programmes peuvent planter.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : dépannage utile si un outil métier n'existe que sous Windows ; préfère un paquet de ta distribution à la compilation.

