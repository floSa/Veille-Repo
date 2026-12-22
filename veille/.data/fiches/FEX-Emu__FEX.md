---
schema: 1
depot: FEX-Emu/FEX
source_readme_sha: 53d982507eae49e9
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# FEX-Emu/FEX

> **Émulateur qui exécute des programmes Linux x86 32 et 64 bits sur des machines ARM64.**

## Le problème
Sur ARM64, les binaires x86 ne tournent pas. Recompiler est impossible quand le code source n'est pas disponible.

## Ce que ça fait vraiment
Traduit le code x86 en une représentation intermédiaire puis en code ARM64 à la volée. Il peut relayer les appels OpenGL ou Vulkan vers les bibliothèques de l'hôte, s'utilise avec Wine ou Proton pour les jeux Windows, propose un cache de code expérimental et des réglages par application via FEXConfig.

## Comment c'est branché
```mermaid
flowchart TD
  fi["FEXInterpreter"] --> loader["Chargeur ELF"]
  loader --> ir["IREmitter et PassManager"]
  ir --> jit["JIT"]
  jit --> emit["CodeEmitter"]
  emit --> cache["CodeCache"]
  cache --> linux["LinuxEmulation"]
  cache --> thunks["ThunkLibs"]
```

## Essayer
```bash
curl --silent https://raw.githubusercontent.com/FEX-Emu/FEX/main/Scripts/InstallFEX.py | python3
```

## Coût et pièges
Matériel ARMv8.0-a minimum avec FEAT_FP et FEAT_CRC32, plus un RootFS x86-64 à télécharger. Le script d'installation vise Ubuntu et s'exécute directement depuis le réseau : le lire avant.

## Ce que ce n'est pas
Pas une machine virtuelle complète, et pas natif en performance : l'émulation a un coût, surtout sur le modèle mémoire.

## Alternatives
- qemu-user : solution comparable citée par le README.
- box64 : autre émulateur x86 sur ARM64 cité.

## Pour toi
À surveiller si tu déploies sur des serveurs ou des cartes ARM et qu'une dépendance n'existe qu'en x86 ; sinon sans objet.

